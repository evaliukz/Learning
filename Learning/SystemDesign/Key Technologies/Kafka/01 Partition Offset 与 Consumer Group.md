# Partition、Offset 与 Consumer Group

## 1. 一条消息长什么样？

把 Record 想象成一个快递包裹：Key 是分拣依据，Value 是货物，Headers 是标签，Timestamp 是时间。

```mermaid
flowchart TD
 R[Kafka Record] --> K[Key: order-123]
 R --> V[Value: JSON payload]
 R --> H[Headers: trace-id schema-version]
 R --> T[Timestamp: event creation time]
```

```json
{
  "key": "order-123",
  "value": {"event_id": "evt-001", "type": "OrderCreated", "amount": 25},
  "headers": {"schema-version": "1", "trace-id": "trace-123"},
  "timestamp": 1797379200000
}
```

Key 不是数据库 Primary Key：同一个 Key 可以有很多条消息。Offset 也不是全局 Event ID，因为每个 Partition 都可以有 Offset 0。完整位置通常是 topic + partition + offset；业务去重通常使用稳定 event_id。

## 2. 消息怎样找到 Broker？

Producer 先根据 Key 选择 Partition，再通过 Cluster Metadata 找该 Partition 的 Leader Broker。它不是每次先把消息发给 Controller 再转发。Bootstrap Server 用来发现集群，后续发送直接找目标 Broker。

```mermaid
sequenceDiagram
 participant P as Producer
 participant B as Bootstrap broker
 participant L as Partition leader
 P->>B: Fetch metadata
 B-->>P: Partition leader mapping
 Note over P: Hash key and select partition
 P->>L: Produce record
 L-->>P: ACK
```

简化教学公式：partition = positive_hash(key) % partition_count。Java 默认 keyed partitioner 常使用 Murmur2；其他客户端和自定义策略可能不同。不要用 Python 内置 hash 模拟跨进程稳定路由。

例如，假设 Alice 的 Key 哈希值为 17，Bob 为 20，有 3 个 Partition。Alice 去 P2，Bob 去 P2。两个不同 Key 可能落在同一个 Partition，完全正常。增加为 4 个 Partition 后 Alice 去 P1；旧事件还留在 P2，可能打破同 Key 的跨扩容顺序。这和 Consistent Hashing 不一样。

无 Key 时现代客户端常使用 sticky batching 等策略，先在某分区形成批次再切换，具体行为随客户端实现而变。不要假设严格逐条 Round Robin。

## 3. Append-only Log：为什么 Kafka 快？

数据库通常支持修改一条旧记录；Kafka 像账本一样把新事实追加到末尾。

```mermaid
flowchart LR
 A[Offset 0: Created] --> B[Offset 1: Paid]
 B --> C[Offset 2: Shipped]
 C --> D[Offset 3: Delivered]
 D --> E[Next append]
```

追加写有利于顺序 I/O、批量复制和恢复。工程拓展：Kafka 还利用操作系统 Page Cache、批量网络传输等机制；不要认为每个消息都单独同步刷盘。日志由 Segments 组成，过期删除通常以 Segment 为单位。Log Compaction 可按 Key 清理旧版本，但不是立即发生，也不是原地修改记录。

### Offset 到底是什么？

消费者处理完 Offset 42，通常提交 43，表示下次从 43 开始读取。提交的是下一条要读的位置，不是简单的消息已删除标志。

| Offset | 事件 | Consumer 状态 |
|---:|---|---|
| 40 | OrderCreated | 已处理 |
| 41 | PaymentSucceeded | 已处理 |
| 42 | ShipmentCreated | 已处理，下一位置43 |
| 43 | Delivered | 尚未处理 |

同一 Group 对不同 Partition 各有自己的 committed offset。Consumer 本地的读取位置（position）可能已到 50，而 committed offset 只有 43。崩溃后通常从 committed offset 恢复，因此 43–49 可能重新读取。

## 4. Consumer Group：一个分区不能由同组两人同时负责

假设有三个档案架，每个架子需要一个人按顺序读。两名员工时，一个人可以负责两个架子；三名员工时刚好一人一个；四名员工时至少一人空闲。

```mermaid
flowchart LR
 P0[Partition 0] --> C0[Consumer A]
 P1[Partition 1] --> C1[Consumer B]
 P2[Partition 2] --> C1
```

| Partition 数 | Group 成员数 | 最大活跃成员数 |
|---:|---:|---:|
| 3 | 1 | 1 |
| 3 | 2 | 2 |
| 3 | 3 | 3 |
| 3 | 5 | 3 |

这是传统 Kafka Consumer Group 的分配模型。不同 Group 可以各有一个消费者读取同一个 Partition。分配单位是 Partition，不是单条消息。成员也可以处理多个 Topic 的分区。

当成员加入、退出或失去会话，Group 会 Rebalance（重分配）。例如 B 宕机，A 接管 P1 和 P2，从该 Group 的已提交 Offset 开始。故障中的旧 Worker 仍可能有在途业务操作，分区所有权不等于外部副作用绝对互斥。

```mermaid
flowchart TD
 A[Consumer B stops] --> G[Group detects failure]
 G --> R[Reassign P1 and P2]
 R --> C[Consumer A resumes at committed offsets]
```

工程拓展：Heartbeat 用于维护成员会话；max.poll.interval.ms 限制应用两次 poll 间允许的时间。慢任务可能导致成员被踢出并重新分配。Cooperative rebalancing 可减少不必要的分区撤销，但仍需要正确处理撤销和未完成工作。

## 5. Ordering 不是全局时间排序

Kafka 只保证单分区日志顺序。即使两个事件同时发生，P0 offset 8 和 P1 offset 8 也没有天然先后关系。多个 Producer 写同一个 Key 时，Kafka 的追加顺序也未必等于真实发生顺序。

消费者如果把同一分区内的消息交给线程池并行处理，还可能使业务完成顺序颠倒。若需要严格顺序，按分区或 Key 串行处理，或者设计版本检查、序号和乱序缓冲。不要提交跨过尚未完成的低 Offset 的进度。

## 6. Pull vs Push

Kafka 消费者主动 Fetch/Poll，像咖啡师有空再取小票。Broker 不用不顾消费者能力硬塞消息，拉取还可以按批进行。消费慢时产生 Consumer Lag，不代表数据自动丢失；但如果落后超过日志保留期，旧消息可能被删除。

## 7. 最小命令行练习（需已运行 Kafka）

```bash
kafka-console-producer --bootstrap-server localhost:9092 --topic orders --property parse.key=true --property key.separator=:
```

输入 `order-1:created`、`order-1:paid`。然后另开终端：

```bash
kafka-console-consumer --bootstrap-server localhost:9092 --topic orders --group demo --from-beginning --property print.key=true
```

`--from-beginning` 对没有已有有效提交位置的组生效；要重放已有组需要显式重置或 seek。示例未在真实集群运行。

**心法：同 Key 同分区（路由规则稳定时），同分区有序，同组一人负责一个分区，不同组各读一遍。**

英文：
> I'll partition by order ID because ordering matters within an order, not across all orders. Within each consumer group, one consumer owns a partition at a time.
