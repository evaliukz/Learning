# Replication、ACK 与故障恢复

## 1. 三种不同的成功

咖啡店前台收到小票，不代表咖啡做好了；咖啡做好了，不代表财务知道已经做好。Kafka 也有三个边界：

| 边界 | 英文 | 含义 |
|---|---|---|
| Producer 收到 Broker 确认 | Producer ACK | Kafka 接受记录，耐久程度取决于配置 |
| Consumer 完成业务操作 | Processing success | 例如订单真正写入数据库 |
| Consumer 提交进度 | Offset commit | 记录本组下次从哪里读 |

三个动作不能相互替代。最常见的面试错误是把 Producer ACK 当成消费者处理成功。

## 2. Replication Factor（RF）

假设一家银行的账本有三份，分别存放于三个办公室。正常时一个办公室负责收录，另外两个复制它的账本。某个办公室停电，仍有其他副本可以接管。

```mermaid
flowchart LR
 P[Producer] --> L[Broker A: P0 Leader]
 L --> F1[Broker B: P0 Follower]
 L --> F2[Broker C: P0 Follower]
 L --> C[Consumer]
```

RF=3 指总共三份（一个 Leader 加两个 Follower），不是三个 Follower。每个 Partition 有自己的 Leader；Broker A 可以是 P0 的 Leader，同时是 P1 的 Follower。Leader 通常负责读写，Follower 主动抓取日志；部分配置可允许就近副本读取。

Controller 管理集群元数据和领导权变更，不处理所有消息的数据路径。工程拓展：现代 Kafka 可用 KRaft 元数据仲裁；控制面多数派与数据分区的 ISR 是两个不同概念。

## 3. ISR：有备份不代表备份已经跟上

In-Sync Replicas 是当前与 Leader 保持足够同步的副本集合，包含 Leader。Follower 落后太久会被移出 ISR，追上后可重新加入。想象三个抄账本的人，其中一个去吃饭了：虽然他仍然有账本，但不能把它当作最新账本。

## 4. acks=0、1、all

| acks | 等待谁 | 可能的风险 |
|---|---|---|
| 0 | 不等 Broker 确认 | 发送失败可能不知道 |
| 1 | Leader 本地接收 | 尚未复制时 Leader 故障可丢失已确认消息 |
| all | 当前 ISR 全部达到确认条件 | 更可靠，但延迟、写可用性依赖 ISR |

注意 all 是当前 ISR，不是所有配置的副本。RF=3 但 ISR 只剩 Leader，如果没有最低 ISR 保护，all 仍可能只靠一份数据确认。

### min.insync.replicas 为什么重要？

常用起点：RF=3，min.insync.replicas=2，acks=all，禁止不干净的领导者选举（unclean leader election）。

| 健康 ISR 数 | 结果（上述配置） |
|---:|---|
| 3 | 三份同步后确认 |
| 2 | 两份同步后可确认 |
| 1 | 拒绝符合 acks=all 的新写入，避免仅靠一份确认 |

```mermaid
sequenceDiagram
 participant P as Producer
 participant L as Leader
 participant F as Follower in ISR
 P->>L: Record R
 L->>L: Append R
 F->>L: Fetch R
 L-->>F: R
 F->>L: Report replicated progress
 L-->>P: ACK when ISR conditions satisfied
```

这里的可靠性不是绝对承诺。多副本同时丢失、保留策略删除、错误配置、跨可用区故障等仍需考虑。ACK 也不必然代表每份数据都已单独 fsync 到物理盘。

**心法：副本数量是备份潜力，ISR 是当前跟上进度的队伍，ACK 是确认规则。**

## 5. Leader 失效怎么办？

```mermaid
flowchart TD
 A[Leader crashes] --> B[Controller detects failure]
 B --> C{Eligible replica exists?}
 C -->|Yes| D[Elect new leader]
 D --> E[Clients refresh metadata and retry]
 C -->|No| F[Partition unavailable until recovery]
```

Producer 和 Consumer 需要处理暂时不可用、元数据过期、重试等情况。不能声称 Kafka 永远可用或简单把它归为 AP。为了不丢已确认数据，系统可能拒绝写入。其他 Partition 仍可能正常。

## 6. Consumer 失效：什么时候 Commit？

情景 A：先 commit 再做业务。

```mermaid
sequenceDiagram
 participant C as Consumer
 participant K as Kafka
 participant D as DB
 C->>K: Commit next offset 43
 Note over C: Crash before saving offset 42 to DB
 Note over K: Restart starts at 43
 Note over D: Event 42 business effect missing
```

情景 B：先做业务再 commit。

```mermaid
sequenceDiagram
 participant C as Consumer
 participant D as DB
 participant K as Kafka
 C->>D: Apply event at offset 42
 D-->>C: Success
 Note over C: Crash before offset commit
 Note over K: Offset 42 can be delivered again
```

第二种通常更好，因为少做一次无法恢复，但重复做一次可以通过幂等避免副作用。前提是记录仍在保留期内，失败后能恢复消费，并且重试逻辑正确。Kafka 并非在所有客户端配置下自动保证 at-least-once；自动提交与异步处理组合尤其需要小心。

Web Crawler 例子：下载网页后，先把原始 HTML 可靠保存至 Object Storage，再提交 Offset。解析网页可以交给第二阶段，这样宕机不必重新下载全部内容。若需要可靠地派发解析任务，还需要 Outbox 或等效恢复机制。

## 7. 高水位（工程拓展）

Log End Offset（LEO）是日志末端下一位置；High Watermark（HW）限制普通消费者可读的已复制范围。事务消费者使用 read_committed 时还受 Last Stable Offset（LSO）约束。不要把这些水位与业务完成进度或 Flink Event-Time Watermark 混淆。

## 8. 面试句型

> I would configure replication factor three, acks all, and a minimum ISR of two as a starting point, assuming the durability requirement justifies it.

> I would commit offsets only after the business result is durable. If the consumer crashes before committing, the event may be replayed, so processing must be idempotent.
