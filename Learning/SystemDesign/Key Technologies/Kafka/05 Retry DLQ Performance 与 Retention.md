# Retry、DLQ、Performance 与 Retention

## 1. Producer 和 Consumer 的重试不是一回事

Producer 重试是快递员没收到仓库收货确认，可能需要再送一次。Consumer 重试是厨师拿到订单后做菜失败。前者由 Kafka 客户端提供重试机制，后者需要业务应用或框架定义处理失败策略。

重试之前分类：网络超时、临时限流可能恢复；非法 JSON、缺少必要字段等永久错误不会因为重复尝试就变好。使用有限重试、Exponential Backoff、Jitter，避免 Retry Storm。

## 2. 三种 Consumer Retry 策略

### A. 原地重试（Blocking Retry）

当前 Partition 的 Offset 42 处理失败，等待一段时间再尝试，不让 43 越过它。优点是保持处理顺序；缺点是坏消息会阻塞整条 Partition。要注意 poll/heartbeat 配置，不要无限阻塞。

### B. Retry Topic（Non-blocking Retry）

把失败记录转发到专门的 Retry Topic，主消费者可以处理后续消息。Retry Consumer 根据 next_attempt_at 和重试次数安排下一次尝试。Kafka 普通 Topic 不提供单消息定时可见性，延迟需要应用或框架实现。

### C. Dead Letter Queue / Topic（DLQ）

达到重试上限或无法修复的记录进入 DLQ，保存 event_id、原 topic/partition/offset、错误类别、尝试次数等最少必要信息。敏感 payload 应脱敏或限制访问。告警、排查、修复后有控制地重放。

```mermaid
flowchart TD
 M[Main Topic] --> C[Consumer]
 C --> R{Processing result}
 R -->|Success| A[Commit offset]
 R -->|Transient failure| T[Retry Topic]
 T --> W[Retry Consumer with delay]
 W -->|Retryable| T
 W -->|Success| B[Commit retry offset]
 W -->|Exhausted| D[DLQ]
 R -->|Permanent failure| D
 D --> H[Alert investigate and controlled replay]
```

## 3. Retry Topic 的隐藏陷阱（工程拓展）

如果先提交原 Offset 后写 Retry Topic，宕机会丢失待重试消息；先写 Retry Topic 再提交，宕机会重复派发。Kafka-to-Kafka 可以把 retry record 与原 offset 放入同一个 Kafka Transaction；否则使用持久化转发与稳定 ID 去重。

另一个问题是顺序：订单 Created 失败被送去 Retry Topic，Paid 却在 Main Topic 成功处理。若必须严格维持订单状态，不能让 Paid 先于 Created 生效。可按 Key 阻塞、检查状态版本、使用持久化暂存或采用适合业务的补偿策略。

**DLQ 不是垃圾桶；Retry Topic 不是免费重试，必须讨论顺序和可靠转移。**

## 4. Performance：为什么 Batching 快？

假设每次网络请求固定开销 1ms，每条处理开销 0.01ms。单独发送100条约需101ms；一次批量发送约需2ms。这个简化模型说明固定开销可被摊薄，不是实际 Kafka benchmark。

```mermaid
flowchart LR
 A[100 small records] --> B[Producer batch]
 B --> C[One or fewer network requests]
 C --> D[Broker append log]
```

batch.size 控制每分区批次目标大小，linger.ms 允许等待短时间形成批次（具体客户端行为和默认值随版本变化）。Batch 越大通常吞吐越高，但低流量时等待可能增加延迟。满了就发，等久也发。

Compression 在批次上压缩可减少网络和存储，但消耗 CPU。GZIP、Snappy、LZ4 等算法适用于不同延迟和压缩率要求。图片和视频通常已压缩，再压缩收益可能较小。

KafkaJS 示例（教学代码，需安装依赖并运行 Kafka）：

```javascript
const { Kafka, CompressionTypes } = require('kafkajs');
const kafka = new Kafka({clientId: 'demo', brokers: ['localhost:9092']});
const producer = kafka.producer({idempotent: true, retry: {retries: 5}});
async function publish() {
  await producer.connect();
  try {
    await producer.send({
      topic: 'orders',
      acks: -1,
      compression: CompressionTypes.GZIP,
      messages: [
        {key: 'order-1', value: JSON.stringify({event_id:'E1', type:'Created'})},
        {key: 'order-2', value: JSON.stringify({event_id:'E2', type:'Created'})}
      ]
    });
  } finally { await producer.disconnect(); }
}
publish().catch(console.error);
```

消费伪代码：

```python
for partition, records in poll_batches():
    for record in records:  # 此处按分区顺序处理
        apply_idempotently(record)
        commit_next_offset(partition, record.offset + 1)
```

实际应用可批量提交连续成功的 Offset，减少提交开销。若失败则停止跨越该位置，或先可靠转入重试策略。真实客户端还要管理 rebalance、heartbeat、超时等。

## 5. Retention：看完不删，过期才清理

Kafka 常见默认时间保留设定是7天，但可修改，也可能受大小限制和清理策略影响。

- retention.ms：时间保留上限配置（清理不是精确到毫秒执行）。
- retention.bytes：每个 Partition 的日志大小限制配置，并非整个 Topic 共用同一个额度。
- cleanup.policy=delete：按日志段进行删除。
- cleanup.policy=compact：逐步保留每个 Key 的最新状态记录，删除标记 Tombstone 也有保留规则。

```mermaid
flowchart LR
 A[Old segment] --> B[Recent segment] --> C[Active segment]
 A --> D[Eligible for retention deletion]
```

Consumer Lag 超过保留范围时，Offset 可能不再有效。若业务不允许丢原始事件，需增加保留期、归档至 Object Storage、监控 lag 并设计回补。Compaction 不适合作为需要保留每次点击事实的唯一历史存储。

## 6. 大文件不要直接放 Kafka

假设100K个视频，每个100MB，总共10TB。若只放1KB的对象路径和元数据，只有100MB。大文件进 S3/Blob Storage，小票走 Kafka。1MB 是常用消息大小设计锚点，不是绝对上限；实际 Producer、Broker、Topic、Consumer 都有相关大小配置。

```mermaid
flowchart LR
 U[Upload client] --> S[(Object Storage)]
 S --> E[Upload completed event]
 E --> K[Kafka: object key and version]
 K --> W[Transcode worker]
 S --> W
```

引用对象时必须确保对象已经可靠存在、版本正确、权限受控，且保留时间覆盖任务重试和重放。

## 7. Kafka vs SQS vs Redis Pub/Sub

| 需求 | Kafka | SQS 类工作队列 | Redis Pub/Sub |
|---|---|---|---|
| 多组独立重放历史 | 擅长 | 通常需额外分发与存储 | 不保留历史 |
| 独立任务重试及可见性超时 | 应用设计 | 原生能力较合适 | 不适合可靠任务 |
| 顺序 | 分区内日志顺序 | FIFO 队列按消息组等约束 | 实时通知，不是持久日志 |
| 轻量在线通知 | 可用但复杂 | 通常非首选 | 擅长即时广播 |

不要把 Kafka 与 Flink 混为一谈。Kafka 保存和传递事件，Flink 等处理框架执行窗口、状态、聚合、Checkpoint。Kafka Streams 也可提供流处理能力，但 Kafka Broker 不会自动做业务聚合。

英文：
> If we only need independent background jobs with built-in visibility timeouts and dead-letter handling, I'd consider a managed task queue. If replay, multiple independent consumers, and partition-level ordering matter, Kafka is a better fit.
