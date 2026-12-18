# 04 · 最后一张票，为什么能卖给两个人？

[← 令牌桶](03-Token-Bucket.md) · [目录](README.md) · [下一篇 → 分片与延迟](05-Scale.md)

同一家博物馆有两个窗口，电脑上都显示只剩一张票。两位售票员同时看了一眼，各自收钱、递票，最后都把电脑改成“0”。

闭馆时主管看余额，零张，完全正常。数一数顾客手里的票，竟然多了一张。**账上的最终数字可能看起来正确，两次放行却已经发生。**

## 先让所有网关共用一本账

Redis 是适合快速读写小块数据的内存存储。为每个“主体 × 规则”建一个键（Key），把同一桶的字段存在一个 Hash 里。

```text
键     rl:user:42:search
字段   tokens = 1
字段   last_ms = 12000
```

`HMGET key tokens last_ms` 一次取出同一个 Hash 下的两个字段。`HSET` 写回字段。`EXPIRE` 给空闲的桶设置生存时间（Time to Live，TTL），到期可以回收。比给所有注册用户预先建桶更省空间。

共享状态解决了“东门不知道西门做了什么”。但两台机器仍然可能同时读到旧余额。

## 第一次尝试 · 只把写入包进事务

```mermaid
sequenceDiagram
    participant A as 网关 A
    participant R as Redis 还剩一张
    participant B as 网关 B
    A->>R: HMGET 读取余额
    R-->>A: 1
    B->>R: HMGET 读取余额
    R-->>B: 1
    Note over A,B: 双方都认为自己能扣走这一张
    A->>R: MULTI 后写 0，EXEC
    R-->>A: 写入完成
    B->>R: MULTI 后也写 0，EXEC
    R-->>B: 写入完成
    Note over A,B: 两人都获准，实际只该通过一人
```

`MULTI/EXEC` 可以让事务中排队的命令连续执行，中间不会穿插其他客户端命令。图里的两组写入确实没有被打断。**漏洞发生得更早，两个客户端在事务外各自读了同一份旧余额。**

这叫竞态条件（Race Condition）。当判断依赖共享状态时，要保护整段“读取、判断、修改”（Read–Modify–Write）。只保护最后一笔写入还不够。

## 第二次尝试 · 把整道判断交给 Redis

```mermaid
sequenceDiagram
    participant A as 网关 A
    participant R as 同一 Redis 主节点
    participant B as 网关 B
    A->>R: 执行脚本，申请一张
    B->>R: 也提交脚本，等待执行
    Note over R: 脚本 A 读到 1，扣到 0，保存
    R-->>A: 允许
    Note over R: 脚本 B 现在才读到 0
    R-->>B: 拒绝并给出等待时间
```

假设两个请求之间没补够一张。Redis 顺序执行短 Lua 脚本，完整处理一个桶的检查和扣减。这里的原子性（Atomicity）强调执行过程中没有其他请求插进来。它不保证主节点故障后每一笔结果都已经复制，也不代表脚本运行报错时能撤销先前写入。

### 如果面试官要看实现

先把这六步说出来。**读余额 → 按时间补充 → 封顶 → 判断并扣减 → 保存和过期 → 返回结果。** 下面是单键教学脚本。时间和等待都用毫秒，补充速率用每秒多少张。前面先校验参数，正常路径最后才写入。

```lua
-- KEYS[1] 是桶。ARGV 依次为容量、每秒速率、本次成本、当前毫秒、TTL 秒数
local key = KEYS[1]
local cap, rate, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local now, ttl = tonumber(ARGV[4]), tonumber(ARGV[5])
assert(cap and rate and cost and now and ttl)
assert(rate > 0 and cost > 0 and cost <= cap)
assert(ttl == math.floor(ttl) and ttl >= math.ceil(cap / rate))

local row = redis.call("HMGET", key, "tokens", "last_ms")
local balance = tonumber(row[1]) or cap
local last = tonumber(row[2]) or now
now = math.max(now, last)
balance = math.min(cap, balance + (now - last) * rate / 1000)

local allowed, wait_ms = 0, 0
if balance >= cost then
    balance = balance - cost
    allowed = 1
else
    wait_ms = math.ceil((cost - balance) * 1000 / rate)
end

redis.call("HSET", key, "tokens", tostring(balance), "last_ms", tostring(now))
redis.call("EXPIRE", key, ttl)
return {allowed, math.floor(balance / cost), wait_ms}
```

用容量 5、每秒补 0.5 张、每次花 1 张试一遍。刚耗空后等 1 秒，返回 `[0, 0, 1000]`。意思是“这次不行，还能完整使用 0 次，再等 1,000 毫秒”。Redis 中仍保留 0.5 张。给 HTTP 客户端回秒数时要向上取整。

这里假定 Redis 字段完整、输入可信、时间来自统一口径。生产环境还要考虑精度、时钟偏差和非法数据。不同网关的时钟一快一慢，慢时钟可以通过取较大值避免倒退，快时钟仍可能提前补票。优先采用统一可信时间源，并测试边界条件。脚本内不要做长循环，一次占用太久会拖慢同节点其他请求。

### 不写 Lua 还有什么办法？

可以先 `WATCH` 目标键，再读值计算，用 `MULTI/EXEC` 尝试提交。如果期间别人修改了键，本次提交就会失败，需要重新读、重新算。这叫乐观并发控制（Optimistic Concurrency Control）。竞争少时好理解。热门键上大家频繁重试，延迟会抖动。单键且逻辑短时，Lua 可以把多次往返压成一次。

## 三个很容易漏掉的边界

### 1．桶什么时候能自动清理？

删除一个桶，等于下次来时从满桶开始。只有原本就应该恢复满额，删除才不会多送票。容量 100、每分钟补 10 张，空桶要 10 分钟才能满。若一分钟就过期，用户第二分钟回来就可能白得 90 张。

在速率固定、每次结算刷新 TTL、初始满桶的假设下，保守做法是让空闲 TTL 至少覆盖从空到满的时间 `B / r`。设置一小时只是某种配置，不能拿去套所有规则。若内存紧张提前淘汰键，同样会导致额度被重置。

### 2．一次请求同时命中三个规则

用户桶有票，IP 桶没票，全站桶还有票。最终必须拒绝，但用户桶里的票要不要扣？

| 业务约定 | 做法 | 代价 |
|---|---|---|
| 每道检查都可以统计收到的尝试 | 按约定顺序逐项检查，前面通过并扣量，后面仍可拒绝 | 简单，用户可能为最终没完成的请求消耗额度。短路后的规则未被检查，统计口径要明确 |
| 只有最后真正放行才消费所有额度 | 要让所有相关桶的判断和扣量一起完成 | 同一 Redis Cluster 哈希槽可设计多键脚本。跨槽时要重设边界、预分配额度或引入更复杂的协调 |

先把所有桶读一遍，确认够了再分别扣，仍有并发窗口。用户、共享 IP、全站三个维度也很难天然放在同一个分片。把所有键强塞进一个槽，又会失去分片的意义。

### 3．脚本已经扣了票，网络响应却丢了

网关只知道“我没收到结果”，不能断定脚本没执行。如果直接重试，可能再扣一次。对普通请求级限流，可以明确重试是否算新尝试。对必须按同一请求只计一次的场景，需要稳定请求编号，短期保存已判定结果，并把去重和扣费放进同一原子边界。注意额外的内存成本。

> “The race starts at the read. I’d run the entire read–refill–check–consume sequence atomically on the primary that owns the bucket. That guarantee is local to the keys I can update together.”
