# Distributed Rate Limiter · 20 分钟考前复习与记忆

[学习目录](README.md) · [上一章 · 上线与排障](07-Operations.md)

**题目**　为社交平台设计一个分布式限流器。峰值每秒 100 万请求，1 亿日活。限流额外耗时希望低于 10 ms。允许短时、小幅误差，不能让突发流量拖垮后端。

拿一张白纸。前 15 分钟画图和手算，后 5 分钟开口讲。每段做完再看答案，时间不够时先看加粗的句子。

| 时间 | 练什么 | 做到就往下走 |
|---|---|---|
| 00–02 | 问清需求 | 说出限谁、限什么、限多严 |
| 02–05 | 画完整架构 | 一次请求和一次改规则各走一遍 |
| 05–08 | 选算法 | 说清“每分钟”的三种含义 |
| 08–11 | 并发与手算 | 解释最后一张票和半张票 |
| 11–15 | 分片与故障 | 会算数量，会选降级策略 |
| 15–18 | Senior 追问 | 不看答案说出代价 |
| 18–20 | 英文模拟 | 连续讲完主线，补一个故障例子 |

## 00–02 分钟 · 先把模糊需求说清楚

**谁，在什么操作上，多久能做多少次？超过以后怎么办？**

你可以这样问。

> “Are we limiting HTTP requests or completed business actions? Is the quota per user, IP, API key, or endpoint? Do we allow bursts, or is this a strict rolling limit?”

补问峰值流量、额外延迟、是否跨地域，以及限流器不可用时，更怕误拒绝还是更怕后端过载。

白板角落写下 `request → identity → rules → decision`。身份要可信，登录用户用验证过的 User ID，匿名用户参考可信 IP，开发者用 Key ID 或租户。公司 NAT 会让很多人共用一个出口。多条适用规则要全部通过。

**记忆画面**　五扇门共用一张家庭卡。如果每扇门各发 100 次，最多可能放过 500 次。所以网关可以有很多台，同一份额度必须有明确的记账位置。

## 02–05 分钟 · 默画最终架构

先在纸上画四个框，客户端、网关、Redis、后端。再补规则源、分片副本和拒绝路径。最后对照下图。

```mermaid
flowchart TD
    U["Client"] -->|请求| G["API Gateway 池 · 验证身份和匹配本地规则"]
    C["配置中心 · ZooKeeper 或 etcd"] -.->|Watch 与定期核对| G
    G -->|按限流键路由| P[("Redis 主分片 · Lua 原子扣量")]
    P -.->|异步复制| R[("各分片副本")]
    P -->|返回余额与等待时间| D{"网关判断"}
    D -->|允许| B["后端 API"]
    D -->|超额| X["429 和 Retry-After"]
    D -->|检查超时| F["按接口降级，例如 503"]
    classDef good fill:#d9f5e7,stroke:#25835a,color:#114732
    classDef stop fill:#fee2e2,stroke:#b94c4c,color:#752020
    classDef config fill:#e4ebff,stroke:#5b70bb,color:#213577
    class B good
    class X,F stop
    class C config
```

**实线跑请求，虚线管配置和复制。** 读图时能说清三句话就够。

1. 网关早拦截，后端少干活。只有进程内计数会分裂额度。独立限流服务能利用更多业务上下文，但多一跳网络调用。
2. 网关本地放规则，Redis 放共享余额。不同网关拿到同一张卡，都去同一份账上扣。
3. 确定没额度，返回 429。检查本身不可用，按接口降级。不要把依赖故障也统计成用户超额。

## 05–08 分钟 · 四种算法用一个问题选

```mermaid
flowchart TD
    A{"用户真正要哪种保证？"} -->|每到整点重新计算| B["固定窗口 · 看钟表"]
    A -->|任意连续时间都不能超| C["滑动日志 · 留每张小票"]
    A -->|滚动估计即可| D["滑动计数 · 看两张汇总单"]
    A -->|可攒额度，限制长期速度| E["令牌桶 · 看游戏卡余额"]
    classDef pick fill:#d9f5e7,stroke:#25835a,color:#114732
    class E pick
```

**拿 12:00:59 和 12:01:00 考自己。** 前一秒刚用了 100 次，后一秒能不能再来 100 次？

- 固定窗口（Fixed Window Counter）可以。每个窗口独立，代价是边界突刺。
- 滑动日志（Sliding Window Log）不可以。最近 60 秒已满，要逐条存时间戳。
- 滑动计数（Sliding Window Counter）刚跨界时，上分钟权重接近或等于 100%。只存两份计数，但可能估错。
- 令牌桶（Token Bucket）要看余额。容量 100、每秒补 1，刚刚花光，过一秒只能再用 1 次。

<details>
<summary>手算 1 · 上分钟 80 次，本分钟已过 18 秒，用了 20 次。滑动估计是多少？</summary>

过去 60 秒覆盖上分钟最后 42 秒，所以是 `80 × 42/60 + 20 = 76`。当前 20 次一定都落在最近一分钟，无需打折。若上分钟的 80 次全在最后一秒，真实值为 100，估计少了 24。

</details>

**记忆句**　固定看钟，滑动看过去，令牌看余额。桶有多大决定一次能放多少，补得多快决定能跑多久。

## 08–11 分钟 · 令牌桶和原子性

```mermaid
flowchart LR
    A["读余额和时间"] --> B["补票并封顶"]
    B --> C{"够用吗？"}
    C -->|够| D["扣票"]
    C -->|不够| E["算等待时间"]
    D --> F["保存并返回"]
    E --> F
```

整张图都在同一主分片的短脚本内完成。用秒做时间单位，r 为每秒补票数量。

```text
可用 = min(容量, 旧余额 + 过去秒数 × r)
允许时剩余 = 可用 − 本次成本
不足时等待秒数 = 向上取整((本次成本 − 可用) / r)
```

<details>
<summary>手算 2 · 容量 100，每分钟补 10，花光后 3 秒再来，能过吗？何时恢复满额？</summary>

3 秒只补 0.5 张，不能过。保存半张，再等 3 秒可用一张。若一直不用，从空到满总共 10 分钟。TTL 太短会让空桶提前变满。

</details>

<details>
<summary>并发题 · 已经用了 MULTI/EXEC，为什么还会放过两人？</summary>

A 和 B 在事务外都读到最后 1 张，都判断允许，再各自原子地写回 0。写入没互相打断，决策依据却早就过期。用 Lua 覆盖从读到写的全过程，或 WATCH 后在冲突时重读重试。单桶原子不会自动延伸到跨槽的多个桶。

</details>

**记忆句**　先补再扣，补到桶口。半张也存，整个判断一起做。

429 提示客户额度已用尽。用 `Retry-After` 告诉客户至少等多久，`X-RateLimit-Remaining` 表示剩余额度，`X-RateLimit-Reset` 按接口约定解释。客户端遵守最短等待，额外加 Jitter，避免整群人同时回来。

## 11–15 分钟 · 算规模，推演一次故障

**先写单位，再除。** 平均每请求查 2 个桶，单主分片实测每秒 10 万次完整检查，按七成负载规划。

```text
1,000,000 请求/秒 × 2 次检查/请求 = 2,000,000 次检查/秒
100,000 次检查/秒 × 70% = 70,000 次检查/秒/主分片
2,000,000 ÷ 70,000 向上取整 = 29 个主分片
每主一副本 → 58 个实例，仍是 29 个负责写入的主分片
```

这笔估算假设流量均匀。只查一个桶且不留余量才是 10 个主分片。**别把简单命令吞吐量当作完整的限流检查吞吐量。**

```mermaid
flowchart TD
    A{"哪里慢或不准？"} -->|大多数分片都忙| B["查规则数量、分片容量与负载"]
    A -->|只有一个分片特别忙| C["查 Hot Key 和数据倾斜"]
    A -->|Redis 快，网关慢| D["查连接池、网络与跨区访问"]
    A -->|主节点刚切换就多放| E["查异步复制落后了多少"]
    A -->|只有部分网关误拒绝| F["对比本地规则版本"]
```

**四组词不能混。**

| 关键词 | 记忆画面 |
|---|---|
| Sharding / Replication | 不同账簿分工，副本随时接班。副本可能少抄最后一页 |
| Hot Key / High Traffic | 所有人查同一张卡，和很多人各查自己的卡，扩容方式不同 |
| Fail-open / Fail-closed | 查不到时让过，风险给后端。查不到时拦，风险给可用性 |
| Poll / Push | 定时去问，简单但晚一点。主动通知，快但要补漏 |

限流额外延迟目标低于 10 ms。主动说会复用连接、同区部署、用一次脚本往返、按真实流量测 P99，也就是第 99 百分位耗时。对于热点事件中的昂贵写入，本题倾向保护后端，短暂拒绝无法核实的请求。对下游仍有余量的低成本读取，可以在独立保护下限量放行。

## 15–18 分钟 · Senior 追问，先说再展开

<details>
<summary>1．所有网关都访问同一个全局桶，Redis 增加十个分片有帮助吗？</summary>

单个键仍然落在一个主分片。考虑按网关预分配小份预算，减少每请求争抢。代价是局部用完、别处闲置，还得处理失联后的额度回收。

</details>

<details>
<summary>2．用户桶和 IP 桶不在同一槽，怎么保证只给放行的请求扣量？</summary>

先确认是否必须全部一起扣。如果接受按尝试计量，就明确规则顺序和拒绝时的计量方式。要求全有或全无时，单键脚本不够，需要调整数据归属或采用额外协调，再讨论延迟与热点成本。

</details>

<details>
<summary>3．两个地域分别放 100 次，为什么全球 100 次的限制失效？</summary>

完整额度被复制了两份。可按用户归属区统一决策，或把 100 拆成 60 和 40。若使用令牌桶，持续补充速率也要拆。前者付跨区延迟，后者可能有闲置额度。

</details>

<details>
<summary>4．刚上线新规则，429 翻了五倍，先做什么？</summary>

比较 429 占比、总流量和受影响的路由、地域、规则版本。对照旧版本和预期策略，区分真实超额与检查失败。若确认误伤，暂停灰度并回退。断线的网关重连后拉取最新快照。

</details>

<details>
<summary>5．我能不能把令牌余额缓存到所有网关，让 Redis 完全退出请求路径？</summary>

把同一份余额复制多份会重复花。缓存不常变化的规则更安全。要让网关就地花额度，可以先从统一预算领到互不重叠的份额，并处理过期和回收。

</details>

<details>
<summary>6．同一个用户疯狂点击，跟同时有太多慢请求是一回事吗？</summary>

每秒进入 10 个请求，每个持续 30 秒，稳态下平均约有 300 个在途请求。Rate Limit 控制进入的速度，Concurrency Limit 控制同时在办的数量。昂贵任务可以同时需要两道保护。

</details>

## 18–20 分钟 · 说一遍英文，最后默画一次

**第一分钟**　遮住下面的答案，顺着“需求、架构、算法、原子性、扩容、故障”讲一遍。卡住再看。

> “I’d first clarify whether the client needs a strict rolling limit or an average rate with short bursts. For a social API, I’d allow bursts and use a token bucket at the API gateway.
>
> The gateway identifies the caller and matches locally cached rules. Gateways share bucket state in Redis, so changing gateways doesn’t give a user a fresh quota. A short Lua script refills and consumes tokens atomically for one bucket.
>
> If the caller runs out of tokens, I return HTTP 429 with a retry hint. To scale, I shard by the bucket key, benchmark complete checks per second, and track the busiest shard’s tail latency.
>
> If Redis times out during a spike, I’d protect expensive writes from unchecked traffic. I’d monitor that failure separately from genuine rate-limit rejections.”

**第二分钟**　重新画架构，给每个箭头写一句话。然后问自己，如果把 Redis、配置中心或一台网关分别关掉，哪些请求还能继续？能答出来，就可以收笔。

| 面试层级 | 练习时优先补哪一层 |
|---|---|
| Mid-level | 跑通一次请求，解释算法、网关、共享状态和拒绝响应 |
| Senior | 主动发现并发错误，估算容量，讲清故障取舍、热点和延迟 |
| Staff+ | 给出跨地域误差预算、灰度发布、观测、故障演练和恢复办法 |

**最后只记这五句。**

1. 先问清是哪一分钟，再选算法。
2. 规则可以多处存，同一份余额不能多处花。
3. 判断和扣减要一起做，半张票也要留下。
4. 分片分担负载，副本接管故障，热门单键要单独处理。
5. 确认超额给 429，查不出来就按业务风险降级。
