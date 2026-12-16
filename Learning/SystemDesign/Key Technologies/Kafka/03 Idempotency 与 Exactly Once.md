# Idempotency 与 Exactly-once：最容易答错的地方

## 1. 先区分投递和业务效果

假设你把一张付款小票交给银行。银行收到了，但确认短信丢了，你又发了一次。同一张小票重复运输，不应该导致重复扣款。

| 语义 | 大白话 | 风险 |
|---|---|---|
| At-most-once | 至多一次，宁可不做 | 可能漏做 |
| At-least-once | 至少一次，失败重来 | 可能重复做 |
| Exactly-once effect | 最终业务效果只生效一次 | 需要明确原子边界与去重机制 |

Kafka Producer 去重、Kafka 事务、外部数据库的业务幂等是三个层次。

## 2. Producer Retry：Broker 写成功但 ACK 丢失

```mermaid
sequenceDiagram
 participant P as Producer
 participant K as Kafka leader
 P->>K: Send event E1
 K->>K: Append E1
 Note over P,K: ACK lost
 P->>K: Retry same batch
 K-->>P: ACK without duplicate append if idempotence applies
```

Idempotent Producer 使用 Producer ID、Epoch 和 Sequence Number 等机制识别符合协议的重复批次。它主要解决客户端自动重试导致的重复追加，不会因为两个独立应用请求有一样的 JSON 就自动合并。应用重启后重新发同一个业务事件，也不能只依赖这个机制。

工程拓展：Java Producer 配置示例（具体版本和客户端应验证）：

```properties
enable.idempotence=true
acks=all
retries=5
max.in.flight.requests.per.connection=5
```

不要把 retries=5 理解为每次固定间隔。客户端还有超时和退避机制。配置需要相互兼容；不启用幂等时，多个在途批次加重试可能影响顺序。

## 3. Kafka 内部事务：Consume → Transform → Produce

假设咖啡师读一张订单，生成一张发货单。你希望「发货单已进入新 Topic」和「旧订单已处理」一起成功或一起失败。

```mermaid
flowchart TD
 I[Input Topic] --> W[Processor]
 W --> T[Kafka Transaction]
 T --> O[Write Output Topic]
 T --> F[Commit input offsets in transaction]
 O --> C[Commit transaction]
 F --> C
```

工程拓展：使用 transactional.id、事务 Producer、sendOffsetsToTransaction，并让下游以 read_committed 消费。事务提交之前写入的输出不应被这类消费者当成已提交结果。崩溃导致事务未提交时，输入 Offset 不前进，恢复后可重做。

这可以实现 Kafka-to-Kafka 的 exactly-once processing semantics（在正确配置和应用设计下）。不是说应用代码永远只运行一次，而是提交的输出和输入进度保持一致。外部 HTTP、支付、邮件、普通 DB 写入不自动参与 Kafka 事务。

## 4. Kafka 到数据库：Inbox / Deduplication Table

举例：广告点击 E1 要给广告 A 的计数加 1。第一次处理成功，Offset 未提交就崩溃。如果恢复后直接再加 1 就多算。

用稳定 event_id 建立唯一约束，去重记录和业务更新放入同一数据库事务。

```sql
CREATE TABLE processed_events (
  consumer_name TEXT,
  event_id TEXT,
  PRIMARY KEY (consumer_name, event_id)
);
```

```sql
BEGIN;
WITH accepted AS (
  INSERT INTO processed_events (consumer_name, event_id)
  VALUES ('click-counter', 'E1')
  ON CONFLICT DO NOTHING
  RETURNING event_id
)
UPDATE ad_counts
SET clicks = clicks + 1
WHERE ad_id = 'A' AND EXISTS (SELECT 1 FROM accepted);
COMMIT;
```

教学假设 ad_counts 中 A 已存在，真实代码应检查业务更新结果，缺少记录时回滚或使用正确的 upsert。成功后再 commit Kafka Offset。如果 DB 事务失败，去重标记也回滚，允许下一次重做。

```mermaid
sequenceDiagram
 participant K as Kafka
 participant W as Worker
 participant D as DB
 K-->>W: E1 offset 42
 W->>D: Atomic dedup + increment
 D-->>W: Commit success
 Note over W: Crash
 K-->>W: Replay E1
 W->>D: Same event ID
 D-->>W: Already processed, no increment
 W->>K: Commit offset 43
```

去重表保留期需要覆盖可能的重放范围；如果把标记删除后重放旧事件，还是可能重复。对金额等业务，应考虑永久交易 ID 或权威业务唯一约束。

## 5. 数据库到 Kafka：Transactional Outbox（工程拓展）

创建订单的事务成功，但发布 OrderCreated 失败，会导致订单存在而库存服务不知道。反过来先发布 Kafka 再提交订单也可能产生幽灵订单。

```mermaid
flowchart LR
 A[Order API] --> T[Single DB transaction]
 T --> O[(Orders)]
 T --> X[(Outbox)]
 X --> R[CDC or relay]
 R --> K[Kafka]
 K --> C[Idempotent consumer]
```

订单记录和发布意图一起提交；Relay 或 CDC 后续发布。Relay 写成功但标记失败仍可能重复发送，消费者必须用稳定 event_id 去重。Outbox 解决不可靠双写，不承诺所有下游恰好执行一次。

## 6. 外部 API 和 AI Agent

如果 Worker 调用支付服务或发送邮件，数据库去重无法与外部操作原子提交。先保存 action intent 与稳定 Idempotency Key；若外部支持该 Key，按其有效期重试。否则查询外部结果（Reconciliation），不确定就暂停或人工处理。不可把本地一个布尔标记当成跨系统 Exactly-once 保证。

## 7. 选择题心法

- Producer idempotence：防 Kafka 写入重试重复。
- Kafka transactions：让 Kafka 输出与输入 Offset 一起提交。
- DB Inbox：让去重与数据库业务变更一起提交。
- Outbox：让业务变更与发布意图一起提交。
- External idempotency：外部系统识别同一业务动作。

英文：
> Kafka transactions provide exactly-once semantics within a Kafka read-process-write pipeline. For external side effects, I would use application-level idempotency and an atomic deduplication strategy where possible.
