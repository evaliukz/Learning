# 06｜白板实战，怎样主动带着面试官往下走？

[目录](README.md) · [上一章](05-search.md) · [下一章 · 五分钟速记](07-review.md)

当你卡住时，回到一个具体的人。她搜到一场演出，进入详情，选两张相邻的票，花几分钟付款。**讲到每个动词，就在图上补一个能完成它的组件。** 第一遍走通正常流程，第二遍挑最值得担心的两三件事。

## 1｜45 分钟的一个练习安排

| 时间 | 你主动做什么 | 什么时候该换话题 |
|---|---|---|
| 0 到 5 分钟 | 问清选座、多人抢一场、可否看旧数据、搜索目标 | 双方同意不超卖是第一优先级 |
| 5 到 10 分钟 | 用刷新频率估峰值，画六个实体和核心接口 | 能说清一场一座一张库存、一单多票 |
| 10 到 17 分钟 | 画搜索、详情、预留和付款 | 能用一个请求走完正常流程 |
| 17 到 29 分钟 | 深挖并发、整单原子性、过期和支付回调 | 能回答付款比预留晚怎么办 |
| 29 到 37 分钟 | 讨论缓存、单场热点、推送和排队 | 解释如何防止绕过队列 |
| 37 到 43 分钟 | 讨论搜索索引、同步和缓存失效 | 明确在哪测 500 ms |
| 最后 2 分钟 | 指着图说一次最坏故障与取舍 | 面试官能听出哪部分决定正确性 |

如果只剩十分钟，先讲防超卖和延迟支付，再讲热门开售的流量控制。不要为了把组件名字说全而放弃把一件事讲透。

## 2｜完整架构，沿三条路径读

下面是面向热门开售的扩展版。普通场次可以绕过等待室。Redis 过滤可以按需增加，本图让主库持久记录预留归属。虚线表示后台变更或通知。

```mermaid
flowchart TD
    C["浏览器或 App"] --> X["CDN 仅缓存公开内容"]
    X -->|"回源或透传"| G["负载均衡与 API Gateway"]
    G -->|"搜索"| S["Search Service"]
    G -->|"看详情"| E["Event Service"]
    G -->|"热门场次选座"| Q["虚拟等待室"]
    G -->|"预留与确认"| B["Booking Service"]
    Q -.->|"SSE 队位通知"| C
    Q --> A[("Redis 队位与入场资格")]
    B -->|"校验放行"| A
    B --> H[("Redis 临时锁与预留名单")]
    E -->|"读暂留提示"| H
    E --> R[("Redis 活动缓存")]
    E -->|"回源与座位快照"| D[("PostgreSQL 票和订单")]
    B -->|"短事务判定归属"| D
    B -->|"建立支付"| P["Stripe"]
    P -.->|"Webhook"| B
    D -.->|"CDC 场次变化"| F[("Elasticsearch 索引和缓存")]
    S --> F
    style D fill:#dcfce7,stroke:#15803d,color:#14532d
    style Q fill:#fef3c7,stroke:#b45309,color:#78350f
    style F fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
```

- **搜索线**。CDN 能答公开的热门查询就直接答。剩下经网关进入 Search Service，查 Elasticsearch。场次、场馆、艺人的变化从主库异步同步到索引。可选的应用层结果缓存见 [05](05-search.md)。
- **详情线**。Event Service 取活动资料缓存，缺失才查数据库。底图和动态状态分开传。普通场次可加 [座位 SSE 方案](04-traffic.md)，极热门场次先限制进入选座的人数。
- **交易线**。热门活动先拿放行资格。客户端仍要向 Booking Service 提交预留请求，后端不能相信客户端自报的资格。主库原子写入预留，提交后才进入外部付款。回调重新检查这批票，最后确认或补偿。

白板上的几个 Redis 方框代表不同职责。活动缓存丢了能重建，排队记录丢了会影响公平，锁丢了会增加冲突。规划资源时要考虑隔离和淘汰策略，避免大量活动缓存挤掉重要状态。图中的主库也包含场次、艺人和场馆等业务表。副本和分片可以等面试官追问容量时再展开。

## 3｜一次能直接跟读的英文模拟面试

### 第一步，主动缩小范围

**Interviewer** — Design a ticket booking site like Ticketmaster.

**You** — Let me start with the customer journey. People search for an event, open the seat map, and book specific seats. Can we leave resale, dynamic pricing, and organizer tools out of scope?

**Interviewer** — Yes. What else would you like to clarify?

**You** — If a customer selects two seats, should we reserve both or neither? How long should we hold them? And how many users might be trying to book the same event at peak time?

**Interviewer** — Hold both for ten minutes. One event can attract ten million people.

**You** — I’ll assume the seat map can lag slightly, but we must never sell one seat twice. For search, would a p95 under half a second work?

这个开头的关键是先给建议，再邀请对方调整。对方没给人数时可以说，**If we don’t have traffic numbers, I’ll make a rough estimate and explain what it changes.**

### 第二步，从数字走到架构

**You** — If ten million viewers refresh every five seconds, that’s roughly two million reads per second on average. I’d split the static seating chart from live availability and cache public content at the edge.

**Interviewer** — What does the data model look like?

**You** — A venue owns the seating layout. Each event gets one ticket record per sellable seat. A booking groups the customer’s tickets under one payment. I’d keep tickets and bookings in the same database so I can update them atomically.

**You** — I’ll sketch the three services first. Then I’d like to spend most of our time on concurrent reservations, hot events, and search latency.

最后一句是你从画大图转入深挖的信号。说完就开始讲，不用等面试官替你想下一题。

### 第三步，主动指出第一版的缺陷

**You** — There’s a problem with checking availability only after the user fills out the payment form. They could spend five minutes checking out and lose the seat. I’d add a reservation step before payment.

**Interviewer** — Would you keep a row lock for ten minutes?

**You** — No. I’d lock the requested rows in a consistent order, check every seat, and store the booking ID and expiration time in a short transaction. Once it commits, the database locks are released. The reservation remains valid until its deadline.

**Interviewer** — What if cleanup stops running?

**You** — A new reservation can reclaim an expired hold during the write itself. Cleanup just removes stale records.

**Interviewer** — Would Redis help?

**You** — It can reject competing requests early with an expiring key. If we promise a guaranteed hold, I’d also persist ownership in the database. That way, losing a Redis key won’t let another customer take a valid reservation.

### 第四步，讲出钱和票之间的空隙

**Interviewer** — Payment succeeds, but the webhook arrives after the seat has been reassigned. What happens?

**You** — I’d verify the payment and check the current booking ID, version, and deadline. I won’t overwrite the new reservation. If the first payment was captured, I’ll record a refund task and retry it safely until we have a final result.

**Interviewer** — What if the callback comes twice?

**You** — I’ll deduplicate deliveries by event ID and make the booking transition idempotent. If the same payment already confirmed the order, the second delivery has no additional effect.

### 第五步，主动讲极端情况

**You** — Even with instant seat updates, millions of people would still compete for a small number of seats. For high-demand events, I’d introduce a waiting room and adjust the admission rate based on database latency and available capacity.

**Interviewer** — Can I skip the waiting page and call the booking API directly?

**You** — The booking service checks a short-lived admission record tied to your session and the event. The waiting page only shows your progress.

**Interviewer** — How would you speed up search?

**You** — I’d measure the slow queries first. Structured filters can use SQL indexes. For typo tolerance and ranking at scale, I’d maintain an Elasticsearch index through change data capture. Public results can be cached, but booking always rechecks the authoritative inventory.

**You** — To wrap up, I’d monitor reservation conflicts, lock wait times, payment mismatches, queue delays, and search latency. The first failure scenario I’d test is a late payment racing with a new reservation.

## 4｜怎样把同一道题讲出不同深度

以下比例用于规划练习时间，各家面试标准会有差异。

| 练习层级 | 广度与深度参考 | 自己检查 |
|---|---|---|
| Mid-level | 约 80% 与 20% | 能独立走通查看和购票，解释网关、事务、到期释放 |
| Senior | 约 60% 与 40% | 能主动挑出热点与竞态，解释预留方案、分片副本、搜索和故障取舍 |
| Staff+ | 约 40% 与 60% | 能选两三个高风险场景深入，定义用户承诺，解释排队规则、故障边界和验证方法 |

### 白板练习，关掉答案重画一次

<details>
<summary>展开练习底图。它本身就是模糊背景，只用来提示布局，清晰的系统图在本章开头。</summary>

![白板练习的模糊背景，用来练习从空白位置补全组件](assets/whiteboard.png)

</details>

写下「搜、看、买」。每条路径旁边标一句允许多旧、失败后怎么办。最后让朋友随机删掉图上一个组件，你解释剩余系统能做什么。

- 删掉搜索引擎，能否继续从收藏链接打开场次？可以，详情走独立路径。
- 删掉活动缓存，所有请求应直接冲向主库吗？要合并回源、限速，优先保住订票写入。
- 删掉等待室的状态，能否让一千万人立即进入？热门场次暂停新放行，已成立的预留仍可按订单继续支付。
- 删掉主库的写入能力，能否用 Redis 的锁直接出票？不能。保留可用的公开信息，恢复后核对未完成的支付。

**最通用的英文句型**，I’m choosing … because … . The trade-off is … . If … happens, I’ll … . 把最后一句也讲出来，你就从解释组件走到了处理故障。
