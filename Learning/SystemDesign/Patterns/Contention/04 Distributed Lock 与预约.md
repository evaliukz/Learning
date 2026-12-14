# 04 — Distributed Lock、Lease 与 Ticket Reservation

## 1. 为什么不能把数据库锁住十分钟？

电影院给你十分钟选票付款。你可能在找信用卡、接电话或者关闭页面。数据库的 FOR UPDATE 适合几毫秒的读改写，不适合持有十分钟的事务：连接被占用，其他事务等锁，服务故障还可能使事务回滚。

商场的做法不是让收银员一直抓着商品，而是在商品上贴一张预约单：「Alice 保留至 10:10」。任何收银员都可以看见这张单。到时间没买，其他人可以认领。

**长时间的独占应表达成持久化业务状态，而不是一直保持数据库事务。**

| 概念 | 含义 |
|---|---|
| Lock | 排除冲突访问的机制 |
| Lease | 有有效期限的使用权 |
| TTL (Time To Live) | 到期时间/存活时长 |
| Reservation | 业务层面的临时保留状态 |
| Fencing Token | 单调增加的持有者代号，防止旧持有者修改受保护资源 |

Distributed Lock 可以由所有服务实例共同访问的存储提供，不意味着必须增加一个独立 Redis 集群。数据库中的预约记录通常更适合本来就在数据库里的座位。

## 2. 方法 A：Database Reservation（推荐先学这个）

假设所有座位操作以同一个权威 DB 为准。定义字段：

| 字段 | 示例 | 作用 |
|---|---|---|
| concert_id + seat_number | C1, A15 | 唯一资源 |
| status | AVAILABLE / HELD / SOLD | 业务状态 |
| hold_id | h-fb9 | 每次预约新生成的唯一 ID |
| reserved_by | Alice | 当前预约拥有者 |
| reserved_until | 10:10 | 过期时间 |
| version | 42 | 可选：每次状态变更递增 |

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> HELD: Conditional claim
    HELD --> AVAILABLE: Expire or owner cancels
    HELD --> SOLD: Valid hold and payment confirmed
    SOLD --> [*]
```

图中状态是逻辑业务状态。过期 HELD 行即使没有被清理，也能在认领条件中视为可重新预约。若支持退票，另建退款与重新上架状态流，不要随意把 SOLD 当成过期 HELD。

### 第一步：短事务预约

```sql
UPDATE seats
SET status = 'HELD', hold_id = :new_hold_id,
    reserved_by = :user_id,
    reserved_until = statement_timestamp() + INTERVAL '10 minutes',
    version = version + 1
WHERE concert_id = :concert_id AND seat_number = :seat_number
  AND (
    status = 'AVAILABLE'
    OR (status = 'HELD' AND reserved_until <= statement_timestamp())
  )
RETURNING hold_id, reserved_until, version;
```

SQL 采用 PostgreSQL 风格，字段须先存在。锁等待很长时还要注意时间函数的语义：statement_timestamp() 表示语句开始时间，不是任意时刻的墙上时间；线上应限制 lock wait、用权威时钟，并在需要严格截止的路径中定义并验证裁决时间。不要依赖客户端时钟。教学重点是把状态、所有者和过期条件放进原子修改。

如果返回一行，预约成功；如果没有返回，提示座位已被预约或卖出。每次生成新的 hold_id，即使同一个用户过期后重新预约也不是旧预约。

### 第二步：付款在事务之外完成

用户填写信用卡、银行执行付款、Webhook 等操作都可能耗时。数据库不需要一直保持行锁。付款状态应该有独立记录，使用固定 Payment Idempotency Key（例如 order_id + payment_attempt_id）来识别同一笔支付的重复请求。

### 第三步：短事务确认售票

```sql
UPDATE seats
SET status = 'SOLD', owner_id = :user_id,
    version = version + 1
WHERE concert_id = :concert_id AND seat_number = :seat_number
  AND status = 'HELD' AND hold_id = :hold_id
  AND reserved_by = :user_id
  AND reserved_until > statement_timestamp();
```

应用必须先核实付款状态、绑定金额与订单、检查受影响行数，并在同一数据库事务写入售票记录（可用唯一约束），不能把客户端的「我已付款」当成事实。根据需求也可以设计 PAYMENT_PENDING 的受控状态或先授权后捕获，但要明确最长等待期限和失败补偿。

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Booking API
    participant D as Booking DB
    participant P as Payment Provider
    C->>A: Hold seat A15
    A->>D: Conditional claim, hold H1
    D-->>A: Success, deadline
    A-->>C: Hold ID and expiry
    C->>A: Checkout H1
    A->>P: Idempotent payment request
    P-->>A: Payment confirmed
    A->>D: Finalize only if H1 is current and valid
    alt Finalization succeeds
        D-->>A: Seat sold, ticket committed
        A-->>C: Booking confirmed
    else Hold expired or lost
        D-->>A: Conflict
        A->>P: Compensate or reconcile payment
        A-->>C: Booking not confirmed
    end
```

### 面试追问：到期时要不要跑 Cron Job？

正确性不必依赖清理 Job：每次认领都检查 reserved_until，过期即符合认领条件。后台任务可以清理过期状态、释放派生缓存或发送通知，但必须用条件更新保证不会清掉新的 hold_id。

### 面试追问：旧页面还能取消新预约吗？

不可以。取消操作必须检查当前 hold_id、owner 和 HELD 状态。只用 user_id 不够：同一个用户可能先后预约同一个座位。

**预约不是一个 bool，而是一张有主人、有编号、有期限的单子。**

## 3. 方法 B：Redis SET NX EX

如果要建立一个快速、共享的临时锁，可以在 Redis 中这样写：

```redis
SET lock:seat:C1:A15 unique_random_token NX EX 600
```

- `NX`：only if not exists，存在则不能覆盖。
- `EX 600`：600 秒后过期。
- `unique_random_token`：锁持有者独有的标识，不是固定字符串。

必须一次原子执行。先 SETNX 再 EXPIRE 存在宕机窗口：锁创建成功但未设置 TTL，可能永久占用。

### 为什么不能直接 DEL？

假设 A 拿到锁，执行太慢，锁过期。B 拿到新锁。A 醒来直接 `DEL lock`，把 B 的锁删掉了。

释放时应该原子判断 token 是否属于自己，再删除。例如 Redis Lua 教学示例：

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
end
return 0
```

单独 GET 再 DEL 仍有竞争窗口。续期也必须验证 ownership 后原子延长 TTL，并限制续期次数/总时间。

## 4. Redis TTL Lock 的核心漏洞：旧持有者不会自动停止

想象酒店给你一张有效期十分钟的房卡，但房卡只能控制门锁，不能让你在十分钟时自动从房间消失。

```mermaid
sequenceDiagram
    participant A as Worker A
    participant R as Redis lock
    participant B as Worker B
    participant D as Resource DB
    A->>R: Acquire token A, TTL 10s
    Note over A: Process paused for 15s
    Note over R: Token A expires
    B->>R: Acquire token B
    B->>D: Write new state
    Note over A: A resumes, believes it owns resource
    A->>D: Attempt stale write
    Note over D: Without authoritative guard, corruption is possible
```

原因可能是 GC Pause、网络中断、机器卡顿。Redis 锁过期只是允许另一个持有者进入，不保证之前的人已经停止。异步复制的 Redis 主从切换也可能丢失尚未复制的锁并允许重复获取。

Redis 的随机 token 可以保护释放动作，却不能仅凭 token 让外部 DB 拒绝所有过期写入。

### Fencing Token（工程拓展）

给每位新持有者一个严格递增的编号。A 是 41，B 是 42。权威资源记录自己已接受的最高编号，B 的写入生效后，A 的旧写入必须被拒绝。

```mermaid
flowchart TD
    A[Worker A - fence 41] --> D{Authority compares fence}
    B[Worker B - fence 42] --> D
    D -->|42 accepted first| E[Persist highest fence 42]
    D -->|41 arrives later| F[Reject stale write]
```

Token 必须由可靠的、不会在故障切换时回退的协调机制分配，资源端要原子执行检查与修改；如果第三方服务不支持 fencing，单靠这个编号也不能保证外部副作用安全。Fencing 主要防止旧持有者在更新持有者之后写入；如果必须严格检查租约到期瞬间，还需要权威资源验证当前 lease/epoch 与时间。对于座位，本地 DB 的 hold_id + status + expiry 条件检查更直观。

**TTL 负责回收使用权，Fencing 负责阻止旧使用者；业务 DB 负责最后裁决。**

## 5. 方法 C：ZooKeeper / etcd

这类 Coordination Service 专门维护共享协调状态。ZooKeeper 可以利用 ephemeral nodes（会话结束后由服务移除），etcd 可以使用 lease + transaction。它们通过共识维护一致状态，例如 etcd 使用 Raft，ZooKeeper 使用 ZAB。

| 方案 | 优点 | 代价和风险 |
|---|---|---|
| DB reservation | 无额外组件；保留和最终认领在同一权威存储 | 热行写入压力；需明确状态机 |
| Redis TTL | 快速；自动过期 | 过期/暂停/故障切换可能造成双持有者；需最终 DB guard |
| etcd/ZooKeeper | 共识支持协调、会话/租约管理 | 多一个集群；多数派不可达时可能拒绝写入；资源端仍需保护 |

不要把这些方案说成网络分区时既绝对可用又绝对一致。正确的协调服务遇到缺少 quorum 时可以牺牲可用性。也不要为每个普通库存更新默认引入它们。

## 6. 两种重要的失败窗口

### A. 支付结果超时

支付请求发出后连接断开。你不知道钱有没有扣掉。先用同一个支付幂等键查询/重试，或通过 webhook 与 reconciliation 核实。不能用新支付 ID 盲目再扣一次。

### B. 支付成功但座位过期

设定业务政策：付款请求开始时是否允许一次受控延长、什么时候冻结保留、授权与 capture 怎么配合。如果旧预约已经被另一个用户认领，绝不能再把它卖给旧持有者；应按流程补偿、退款或提供其他选择。Saga 管理补偿，Outbox 可靠发布已提交的业务事件。

```mermaid
flowchart TD
    P[Payment result] --> V{Verified payment succeeded?}
    V -->|Unknown| R[Reconcile with provider]
    V -->|No| C[Cancel current owned hold if appropriate]
    V -->|Yes| H{Current valid hold can finalize?}
    H -->|Yes| S[Commit ticket and outbox event]
    H -->|No| F[Durable compensation workflow]
```

注意支付系统和售票 DB 是两个 source of truth。单个 DB transaction 或 Redis lock 无法替代跨系统的失败恢复。支付完成通知同样可能重复、延迟、乱序，处理应幂等。

## 7. 面试直接说

> I wouldn't hold a database transaction open during checkout. Instead, I'd persist a short-lived reservation with a unique hold ID and expiration time. At checkout, I'll conditionally finalize the seat only if the reservation is still valid and belongs to the buyer.

追问 Redis：

> A Redis TTL lock can reduce contention, but it is not the final correctness boundary. A paused worker may resume after its lease expires. I'd enforce ownership and version checks at the authoritative store.

口诀：**短事务拿资源，长等待存状态，最终提交验主人。**
