# 03 Queue、Backpressure 与 Load Shedding：高峰来了怎么办？

## 1. 先理解短期高峰与持续超载

你开咖啡店，一分钟能做 10 杯。平时一分钟来 5 个订单，上午 9 点突然一分钟来 20 个。如果只是持续几分钟，订单排队，之后慢慢追上。如果以后每分钟都来 20 个，队伍只会越来越长。

系统中：

- Arrival Rate（到达速率）λ：每秒进来多少个任务。
- Service Rate（处理速率）μ：每秒实际完成多少个任务。
- Backlog（积压）：进来了但还没有完成的任务。

```text
Backlog growth/sec = arrival rate - processing rate
```

如果队列非空且到达速率小于处理速率，积压会下降；队列为零时不能继续变成负数。

## 2. Queue 到底做了什么？

没有 Queue：客户端直接等待数据库完成。

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    C->>A: Write request
    A->>D: Commit write
    D-->>A: Committed
    A-->>C: Success
```

加 Queue 后：API 只需把任务可靠地存入队列，后台 Worker 根据能力慢慢处理。

```mermaid
flowchart LR
    C[Client] --> A[API Server]
    A --> Q[(Durable Queue)]
    Q --> W[Worker]
    W --> D[(Database)]
    C -->|Check operation status| A
    A -->|Read status| D
```

这里 Kafka、SQS 等都可以作为异步缓冲工具。Kafka 是可保留和重放的分区日志，SQS 是托管消息队列，消费与保留机制不同。选择取决于回放、顺序、吞吐和运维需求。

**接单成功（Accepted）不等于业务完成（Completed）。**

例如视频上传后正在转码：可以告诉用户「任务已接收」，不能告诉用户「视频已处理完成」。

```http
HTTP/1.1 202 Accepted
Location: /operations/job-123
```

```json
{"operation_id":"job-123","status":"PENDING"}
```

客户端可以 `GET /operations/job-123`，使用 Polling、Long Polling、SSE 等方式获知完成结果。

## 3. 数字推演：面试最值得会算的 Queue 题

假设数据库每秒能处理 5K writes，平时每秒 2K，Black Friday 高峰每秒 10K，持续 60 秒。

第一步：每秒积压多少？

```text
10K - 5K = 5K writes/sec
```

第二步：高峰结束后共有多少积压？

```text
5K/sec × 60 sec = 300K writes
```

第三步：高峰结束后，正常业务仍以每秒 2K 到达。数据库每秒只能拿出 3K 处理旧积压。

```text
5K - 2K = 3K/sec spare capacity
300K / 3K = 100 sec to drain
```

第四步：每条任务若 1 KB，积压原始大小约 300 MB，不含副本、日志、协议开销。若队列已满，还需定义拒绝或降级策略。

```mermaid
flowchart LR
    A[Normal: 2K in / 5K capacity] --> B[60s peak: 10K in / 5K out]
    B --> C[Backlog: 300K]
    C --> D[Normal again: spare 3K/sec]
    D --> E[Drain in 100s]
```

如果系统要求每个事件 10 秒内写完，那么即使队列足够大，延迟也可能不符合要求。假设严格 FIFO、处理速率恒定，峰值结束时队尾等待约 300K / 5K = 60 秒（忽略服务时间和分区偏斜）。注意这与全部队列排空时间 100 秒不同：新事件继续到达，排空比老队尾等待更久。

### 对比：持续超载

如果高峰 10K/s 持续一小时，而处理仍是 5K/s：

```text
5K × 3600 = 18M pending events
18M × 1 KB = 18 GB raw backlog
```

如果永远维持这一速率，积压不会自动消失。Queue 无法改变 μ，只改变请求什么时候被处理。

**心法：Queue 是蓄水池，不是水泵。**

## 4. Auto Scaling 为什么不是万能答案？

扩容应用 Worker 常需要启动机器、加载依赖、等待健康检查、连接数据库；数据库扩容还可能需要分片迁移、重新平衡和恢复缓存。

如果下游 DB 已到容量极限，增加 Worker 可能只会产生更多并发请求，把 DB 压得更慢。

工程拓展：可预测的抢票时间可以提前预热和扩容；不可预测的尖峰需要队列、限流、负载保护配合。Autoscaling 关注 backlog age（最老消息等待多久）、arrival rate、processing rate，而不是只看 CPU。

## 5. 如何保证队列里接收的写不会丢、不会重复？

想象店员收了一张订单，必须先把小票可靠保存，再告诉顾客已下单。厨师只有完成订单之后才划掉它。

```mermaid
sequenceDiagram
    participant A as API
    participant Q as Queue
    participant W as Worker
    participant D as Database
    A->>Q: Publish event_id
    Q-->>A: Durable ACK per configured policy
    Q->>W: Deliver event
    W->>D: Commit business write with event_id
    D-->>W: Committed
    W->>Q: ACK or commit offset
```

### 场景 A：Worker 在写数据库前宕机

消息未 ACK，后续重新投递或从上次提交的 offset 重读。原始任务仍可恢复（在保留期及持久性配置满足的前提下）。

### 场景 B：数据库已写成功，Worker 在 ACK 前宕机

同一消息会再来一次。如果业务只是 `UPDATE count=count+1`，就可能加两次。

```mermaid
sequenceDiagram
    participant Q as Queue
    participant W as Worker A
    participant D as DB
    participant N as Worker B
    Q->>W: event E1
    W->>D: Apply E1
    D-->>W: Committed
    Note over W: Crash before ACK
    Q->>N: Redeliver E1
    N->>D: Apply once using event_id
    D-->>N: Already applied
    N->>Q: ACK
```

解决：Idempotency（幂等），将 event_id 去重记录和业务修改放进同一个本地事务或等价原子边界。如果外部服务不支持事务，则需要稳定幂等键、查询结果和对账。

Kafka offset 的提交粒度需要处理分区中并行消费的完成顺序；不能提交越过尚未完成的记录。队列重试、DLQ（Dead Letter Queue）只负责隔离失败消息，仍需告警、修复与安全重放。

**允许重复运输，不允许重复入账。**

## 6. Backpressure、Rate Limiting、Load Shedding 是一回事吗？

| 技术 | 大白话 | 用途 |
|---|---|---|
| Queue | 先把客人排起来 | 缓冲短期高峰 |
| Backpressure | 厨房说慢一点收单 | 下游反馈上游，控制流入 |
| Rate Limiting | 每人每分钟最多下几单 | 额度、租户公平、防止滥用 |
| Load Shedding | 店里实在忙不过来，暂停低优先级订单 | 保住核心服务与可用性 |

Backpressure 不一定能让外部客户端减速，因此还需要有限队列、入口 admission control、超时和拒绝策略。不要无限增加队列长度。

```mermaid
flowchart TD
    A[Incoming requests] --> B{Capacity available?}
    B -->|Yes| C[Accept durable work]
    B -->|No| D{Can safely defer or coalesce?}
    D -->|Yes| E[Bounded buffer or latest state]
    D -->|No| F[Explicit rejection or degrade]
    C --> W[Workers]
    W -.->|Backpressure| B
```

## 7. Load Shedding：究竟什么数据可以丢？

Uber 司机每 5 秒发一个位置。系统过载时，可以在「仅需要最新位置」的产品需求下，将接收频率降低到每 15 秒一次。

```mermaid
flowchart LR
    U[Driver location update] --> D{Overloaded?}
    D -->|No| S[(Location store)]
    D -->|Yes| T{At least 15s since last accepted update?}
    T -->|Yes| S
    T -->|No| X[Drop or coalesce intermediate update]
```

假设 300K active drivers，每 5 秒发 1 次：

```text
300K / 5 = 60K updates/sec
300K / 15 = 20K updates/sec after throttling
```

减少约三分之二写入。但代价是位置更新不够及时。如果数据用于行程轨迹、事故审计、计费或安全监控，不能直接采用这个丢弃策略。

### 状态和事实的区别

| 数据 | 是否可以合并/丢弃 | 原因 |
|---|---|---|
| 仅显示最新司机位置 | 可以在 freshness 约束内保留更新版本 | 更新覆盖旧状态 |
| CPU 使用率图表 | 可按明确策略采样或聚合 | 允许近似趋势 |
| 广告计费点击 | 不能随意丢 | 每次有效点击是独立事实 |
| 订单创建、支付记录 | 不可悄悄丢弃已确认的请求 | 业务承诺与账目完整性 |
| 安全审计事件 | 按合规与风险要求保留 | 无法事后凭空恢复 |

如果 analytics 系统选择优先保留 clicks 而丢部分 impressions，要明确这会让 CTR（点击率）的分母失真，不能继续把结果当作准确账单或精确统计。

可用 429 表示请求超出速率限制，503 表示服务暂时无法处理（具体按接口语义）。若建议重试，应采用 bounded exponential backoff + jitter，避免所有客户端同时重试形成 Retry Storm。已经接受的工作不能被悄悄丢弃；如失败，应通过状态接口明确告知。

## 8. 如何选 Queue 还是 Load Shedding？

- 允许延迟，但不能丢：可靠 Queue + 有界积压 + 扩容。
- 旧状态可替换：Coalescing 或按业务规则丢弃部分更新。
- 必须立即完成，不能排队：容量预留、限流、快速失败；不要把已接受写的语义悄悄改成 eventually done。
- 高峰长期超过处理能力：扩容、减少工作或主动限制接入，不能只靠 Queue。

面试英文：

> How long does the peak last, and how much delay can the business tolerate? If the burst is short and asynchronous processing is acceptable, I'd use a durable queue. I'd estimate backlog and drain time. If we cannot keep up, I would apply backpressure or shed low-priority traffic while protecting critical writes.

## 9. 本章最重要的三句

1. 接单成功不是业务完成。
2. 队列可以把时间错开，但不能创造处理能力。
3. 旧状态可以合并，已经承诺保存的事实不能随便丢。
