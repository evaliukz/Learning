# 03 · 事件协作与可靠交接

[← Saga](02-Saga.md) · [导读](README.md) · [下一篇 → Temporal 与重放](04-Replay.md)

假设餐厅把每张单子的进度写在一条不断变长的纸带上。收银员写“123 号已付款”。厨房看到后留出食材，写“123 号已备料”。配送员只看自己关心的消息。没有领班挨个催，大家靠约定往下做。

这叫事件驱动协作（Event-Driven Choreography）。**事件（Event）说已经发生了什么，命令（Command）说接下来请谁做什么。** 例如 `PaymentCharged` 是事件，`ReserveInventory` 是命令。

## 从订单入口一路跟到退款

```mermaid
flowchart TD
    U["顾客"] --> API["Order API"]
    API -->|OrderPlaced| Log[("持久事件日志 · 按主题组织")]
    Log -->|下单或留货失败| P["Payment Workers"]
    P -->|扣款或退款| G["支付网关"]
    G -->|Webhook| P
    P -->|支付或退款结果| Log
    Log -->|PaymentCharged| I["Inventory Workers"]
    I -->|留货结果| Log
    Log -->|InventoryReserved| S["Shipping Workers"]
    S -->|发货结果| Log
    Log -->|需要通知的结果| E["Email Workers"]
    E -->|通知结果| Log
```

图中来回的箭头表示每个团队都能读事件、写新事件。沿一条实际路线读起来就简单了。

| 日志中新出现的事实 | 谁读到 | 做完后可能写出什么 |
|---|---|---|
| `OrderPlaced` | 支付 Worker | 网关确认后写 `PaymentCharged` 或 `PaymentFailed` |
| `PaymentCharged` | 库存 Worker | `InventoryReserved` 或 `InventoryFailed` |
| `InventoryReserved` | 物流 Worker | `OrderShipped`，邮件 Worker 随后通知 |
| `InventoryFailed` | 支付 Worker | 确认是永久缺货且款已扣后退款，写 `PaymentRefunded` |

这里的 `InventoryFailed` 约定表示已确定无法留货。如果库存服务暂时没回复，要保留“待确认”的含义。一个含混的事件名就可能引起误退款。

### 用事件协作，必须做事件溯源吗？

不用。持久日志（Durable Log）可以用 Kafka 等实现，部分场景也可用 Redis Streams。它负责在保留期内存下事件，方便消费和回看。订单服务依然可以拿数据库里的订单行作为当前状态的权威记录。

事件溯源（Event Sourcing）多了一条重要约定。**业务事件历史是权威数据**，可以从历史推导当前状态。只因为系统里用了 Kafka，就说采用了事件溯源，面试官很可能追问“那订单表删了，能靠事件完整重建吗？”

## 一条消息怎么被多台机器处理？

把日志想成几本不断追加的账册。每本是一条分区（Partition），页码是这一本里的偏移量（Offset）。同一消费组（Consumer Group）内的多个 Worker 分摊账册，不同组各有自己的书签。

假设一个主题（Topic）有 3 个分区。库存消费组来了 5 个 Worker，假设采用分区独占分配方式，同一时刻最多 3 个能分到该主题的分区。另一个审计组还能独立看同样的消息。

**为什么处理完再提交书签？** 假设书签写着“下一条读 42”。

```mermaid
sequenceDiagram
    participant L as 分区日志
    participant A as 库存 Worker A
    participant D as 库存数据库
    participant B as 接手机器 B
    L->>A: 读取 42 号事件 E9
    A->>D: 提交留货结果和 E9 去重记录
    Note over A: 未提交新偏移量就宕机
    L->>B: 重新分配后仍从 42 开始
    B->>D: 尝试登记 E9，已处理过
    D-->>B: 跳过留货
    B->>L: 提交下一条位置 43
```

先翻书签后干活，宕机可能漏掉第 42 条。先干活后翻书签，宕机可能重复看到第 42 条。通常选择后者，用幂等消除重复效果。**提交偏移量只说明这一组读到哪儿，不能替代库存数据库里的业务凭据。**

## 再放大一步 · 数据库已写好，消息没发出去

库存 Worker 要做两件事，给订单 123 留一双鞋，再告诉物流来发货。数据库和消息系统是两套系统。先写库存再发消息，中间崩了就漏通知。先发消息再写库存，数据库失败时物流可能收到一条假的成功消息。这就是双写问题（Dual Write）。

```mermaid
flowchart TD
    E["收到支付成功 E9"] --> K{"本地事务内尝试登记 E9"}
    K -->|同一消费者已处理| A["确认消费，不再留货"]
    K -->|首次处理| W["同一事务内留货并写发件箱 E10"]
    W --> C["去重记录、留货和 E10 一起提交"]
    C --> A
    C --> R["Relay 从 Outbox 取出 E10"]
    R --> Q["消息系统持久接收 E10"]
    Q -->|发送确认| M["Relay 标记已发"]
    Q --> S["物流按 E10 幂等处理"]
    R -.->|没收到确认| T["仍用 E10 重发"]
    T --> Q
```

- **Outbox** 是本地数据库里的一张待发消息表。业务结果与待发消息同时提交，避免业务成功却连通知记录都找不到。
- **Relay** 是转发进程。它扫描发件箱，或跟踪数据库变更，把消息交给消息系统。它负责送信，退款与否由业务规则决定。
- **Idempotency** 是同一笔操作重复执行，业务效果保持不变。Relay 发出 E10 后来不及标记，物流会再看到 E10。物流要能认出来。
- **两种确认**。消息系统向 Relay 确认“我收好了”，库存 Worker 则在本地事务提交后向上游确认“我办好了”。前者不能证明物流已经发货。

### 去重怎样写才经得住两台机器同时来？

两台机器都先查“没处理过”，然后都扣库存，仍会重复。让数据库用唯一约束（Unique Constraint）决定谁先登记成功。假设库存服务在同一个数据库里管理去重表、预留表和发件箱。

```python
with db.transaction():
    first = insert_if_absent(consumer="inventory", event_id="E9")
    if first:  # 唯一键冲突时返回 False，其他数据库错误要抛出
        result = reserve_once(order_id=123, reservation_id="res_09")
        outbox.append(event_id="E10", payload=result)
# 成功提交或确认是已处理的重复消息后，才确认消费
ack("E9")
```

任一步抛出异常，整个事务回滚，E9 仍能重试。明确缺货是业务结果，可以提交“留货失败”事件。**E9 是输入，E10 是新事实。重发 E10 沿用 E10。** 若上游可能为同一请求创建两个不同事件，还要让 `reservation_id` 这类业务编号唯一。

## 最容易出错的边界 · 外部 API

本地数据库管不到支付公司。就算本地先查了键，再去扣钱，扣款成功后进程仍可能来不及写结果。

| 看到的记录 | 下一步 |
|---|---|
| 没有记录 | 原子地认领操作，写 `IN_PROGRESS`。用稳定的幂等键请求对方 |
| `COMPLETED` | 直接复用已保存的交易结果 |
| `IN_PROGRESS` | 可能有人正在做，也可能已成功但回执丢了。先等或按交易号核对，别盲目重发 |
| 对方既不支持幂等也不能查询 | 保留不确定状态，按业务风险选择人工核对或接受漏发、重复的可能 |

同一次扣款重试沿用 `order123-charge-1`。退款是另一笔动作，用 `order123-refund-1`。第二次合法的部分退款必须有新编号。还要让去重记录的保存时间覆盖可能的重试和重放窗口。

**At-least-once delivery** 允许重复送达。在去重边界可靠时，才谈得上 **effectively-once business effect**。一张本地去重表无法单独保证外部世界只发生一次。

## 什么时候会觉得事件链难管？

加一个统计订阅者很容易。想在“已付款”和“留货”之间强制插入风控审核，库存服务就不能再直接认 `PaymentCharged`，得等 `RiskApproved`。发布者、订阅者、旧消息都要考虑。这叫事件契约（Event Contract）变化。

排查卡单时，用 `order_id` 串起整单，`event_id` 识别单条事件，`causation_id` 指向触发它的上一条事件。找到最后一条已确认的事实，再查后来有没有消费者、消费积压（Consumer Lag）和报错。日志提供线索，仍需要工具把一笔订单的故事拼起来。

> **面试口述**  
> “I commit the business change and the outbox record in one local transaction. The relay may publish twice, so each consumer deduplicates the event before applying its effect.”
