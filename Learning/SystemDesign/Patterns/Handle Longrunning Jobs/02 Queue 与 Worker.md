# 02 Message Queue 与 Worker Pool

## 1. Queue 是什么？不是一个普通 Python List

想象一个餐厅的小票架。收银员是 Producer（生产者），厨师是 Consumer（消费者）。收银员只负责挂小票，厨师有空就来取。这样两者不需要同时在线，也不需要知道对方是谁。

```mermaid
flowchart LR
    P1[API Server 1] --> Q[Message Queue]
    P2[API Server 2] --> Q
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
```

这些 Worker 通常竞争领取任务，一个任务通常由一个 Worker 执行，而不是广播给所有人。这叫 Competing Consumers。队列的重试机制可能使同一个任务被多次执行，所以不能认为「领取一次」就等于「永远只做一次」。

Python 内存 List 在进程崩溃后会消失；分布式队列通常支持持久化、重投递、并发消费、流控等。实际可靠性取决于配置、复制、写入确认和故障模型。

### 一个小词典

| 术语 | 大白话 |
|---|---|
| Producer | 往小票架挂小票的人 |
| Consumer | 来取小票干活的人 |
| Message | 工作指令，通常只需要 job ID |
| ACK (Acknowledgment) | 告诉队列「我已经处理好了」 |
| In-flight message | 已被领取，尚未确认完成的任务 |
| Visibility Timeout | 暂时不让别人看到这张已被领取的小票 |
| Redelivery | 小票重新放回待办清单 |
| DLQ (Dead Letter Queue) | 反复处理失败的特殊小票放进单独盒子 |
| Offset | 读长篇流水账读到第几行 |
| Consumer Group | 分工读取流水账的一组消费者 |

## 2. 四种 Queue 选型

```mermaid
flowchart TD
    P[Producer] --> B[One chosen queue technology]
    B --> R[Redis and BullMQ]
    B --> S[SQS]
    B --> M[RabbitMQ]
    B --> K[Kafka]
    R --> C[Consumer workers]
    S --> C
    M --> C
    K --> C
```

上图的四个分支代表替代选项，不是生产环境必须同时使用四套队列。

| 技术 | 核心特点 | 最容易想到的场景 | 主要代价 |
|---|---|---|---|
| Redis + BullMQ | Redis 上封装 job、delay、retry、priority | 中小规模 Web 后台任务 | 需要管理 Redis 持久化、内存、故障恢复 |
| SQS | 托管消息队列，visibility timeout 与 delete | 云上异步任务、流量波动 | 请求成本、消息大小限制、至少一次语义 |
| RabbitMQ | Broker、Exchange、Routing、ACK | 复杂消息路由、工作队列 | 需要运营或使用托管服务，关注持久化与确认 |
| Kafka | 持久化分区日志、Offset、Replay | 高吞吐事件流、多消费组、可重放 | 任务级重试、延迟、优先级常需额外设计 |

如果面试题没有特别要求，选择你能解释可靠性的队列。Kafka 是熟悉事件流架构时的合理选择，但普通后台任务使用 SQS 或 RabbitMQ 往往更直接。

### Redis + BullMQ 到底是什么关系？

Redis 是仓库和提供原子数据操作的底层系统；BullMQ 是管理订单流转的应用库。BullMQ 负责延迟任务、重试、锁及任务状态等机制。只使用 Redis Pub/Sub 并不能替代持久化 Job Queue，因为断线订阅者可能错过消息。

### SQS 的直觉：取走小票，先盖一个暂时隐藏章

```mermaid
sequenceDiagram
    participant Q as SQS-like Queue
    participant W as Worker A
    participant B as Worker B
    W->>Q: Receive message
    Q-->>W: Job j123 and receipt handle
    Note over Q: Hidden during visibility timeout
    alt Worker finishes
        W->>Q: Delete message after commit
    else Worker disappears
        Note over Q: Visibility timeout expires
        B->>Q: Receive again
        Q-->>B: Job j123 redelivered
    end
```

消息不是领取时永久删除，而是暂时隐藏。Worker 处理结束后用对应 receipt handle 删除消息。长任务可以按需延长 visibility timeout，但仍要防止重复副作用。普通标准队列可能重复或乱序；FIFO 也不等于外部业务 exactly once。

### RabbitMQ 的直觉：先分拣，再发给厨师

Producer 可以通过 Exchange 路由到不同 Queue；Worker 消费后 ACK。若启用了手动确认，未 ACK 的投递可在连接/通道故障时重新入队，具体受队列和消息配置影响。

Connection heartbeat 检测连接是否活着，不直接证明某个任务仍在正确处理；一个卡住但连接健康的 Worker 仍可能需要业务级超时或 watchdog。

### Kafka 的直觉：一份可以反复读的流水账

Kafka 的消息保留由 retention 策略决定，不因为某消费者读完就立刻删除。一个 Consumer Group 会在组内分配 partition；另一个 group 可以独立从日志读取。

```mermaid
flowchart LR
    P[Producer] --> T0[Partition 0: offsets 0 1 2]
    P --> T1[Partition 1: offsets 0 1 2]
    P --> T2[Partition 2: offsets 0 1 2]
    T0 --> W0[Worker A]
    T1 --> W1[Worker B]
    T2 --> W1
    T0 -.-> A[Independent Audit Consumer Group]
    T1 -.-> A
    T2 -.-> A
```

Kafka 的顺序保证范围通常是 partition，不是所有 partition 的全局顺序。把同一个 job 或业务实体的相关消息用相同 key 路由，可以在一个 partition 内排序。但长任务会影响消费循环；不要随便提交尚未完成的 offset。若并发执行同一 partition 的任务，需要跟踪连续完成位置、暂停/恢复消费、正确处理 rebalance，或者先可靠转存到专门的任务系统。单纯一个 `poll()` 然后计算五小时可能造成 consumer 离组，配置与运行方式需要匹配。

**心法：消息系统的强项不同，任务执行保证不是消息系统免费送的。**

## 3. Worker 是一段程序，不一定是一台机器

你开了四台服务器，每台运行五个 Worker 进程，这就有 20 个 Worker。一个 Worker 也可以有多个执行槽（Execution Slots）。因此「需要 100 个并发执行槽」不等于「需要 100 台 VM」。

```python
# 概念伪代码：各队列真实 API 不同
while True:
    delivery = queue.receive()
    if delivery is None:
        continue
    job = jobs.get(delivery.job_id)
    if job.is_terminal():
        queue.ack(delivery)
        continue
    process_and_commit(job)  # 实际实现必须包含领取、重试与幂等保护
    queue.ack(delivery)
```

这里不使用 destructive pop（取出即删除），因为 Worker 可能在处理前崩溃。

## 4. Worker 怎么部署？

| 部署方式 | 生活类比 | 适合 | 代价 |
|---|---|---|---|
| 普通 VM / Server | 自己租下厨房，长期雇厨师 | 稳定任务、长时间执行、定制环境 | 闲时也有成本，需管理机器 |
| Serverless Function | 每来一单临时雇人 | 短任务、流量不规则 | 运行时长、内存、临时磁盘和并发配额限制；冷启动 |
| Container Workers (Kubernetes/ECS) | 标准化移动厨房，按需调度 | 多类任务、GPU、独立扩缩容 | 容器编排和集群运营复杂度 |

具体执行时间上限随产品和配置变化，面试无需死记厂商上限。五小时任务要先确认平台支持，否则使用容器/VM、切成可恢复的小块，或选择适合长流程的执行系统。

### CPU-bound vs I/O-bound

- CPU-bound：持续做数学运算、图片编码等，占用 CPU 计算资源。增加并发超过 CPU 容量不会凭空提高吞吐量。
- I/O-bound：大部分时间等待网络、DB 或外部 API。一个进程可以通过异步 I/O 交错执行多个任务，但需要限制连接数和下游请求量。
- GPU-bound：模型推理等受到显存、计算吞吐、batch size 限制。可独立使用 GPU worker pool。

### Prefetch：不要一个厨师把所有小票都拿走

Worker 若预取过多任务，在某个长任务卡住时其他小票也会被它占住。根据处理时间、并发槽、队列机制设置合适的 prefetch 或 batch receive，避免隐性排队和不公平。

## 5. 可靠性配置最重要的三个问题

1. Producer 收到 ACK 时，消息是否已经在期望的故障模型下可靠保存？
2. Worker 崩溃时，消息会不会重新交付？
3. 消息重新交付时，业务效果是否会重复？

只有三件事都考虑，才能有理由承诺可靠任务处理。下一章详细学习。

### 英文面试表达

> I would choose a durable queue with acknowledgment and redelivery semantics. The API tier publishes job IDs, and dedicated workers process jobs independently. The specific broker matters less than our delivery, retry, and idempotency guarantees.

**心法：不要背四种队列的功能清单，先明确谁收单、谁领取、谁确认、失败后怎么重来。**
