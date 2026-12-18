# Multi-Step Processes：多步骤业务流程、Saga 与 Durable Execution

> 系统设计从零到 Senior SDE：先理解一个业务怎样做到一半失败，再理解系统怎样记住进度、恢复执行、补偿和防止重复副作用。

适用题型：Payment System、Uber、Order Fulfillment、Notification System，以及需要调用多个工具、等待审批的 AI Agent Workflow。

## 0. 先建立整章的直觉

想象你开了一家网店。顾客买一双鞋。你要收钱、留货、打快递单、等待仓库人员打包、发邮件、等快递员取件。这些事并不都在你的电脑里发生：银行、仓库、快递公司和邮件服务分别独立工作。任何一个环节都可能失败，而且有些环节需要等很久。

如果电脑关机了，鞋子已经被打包，钱也已经扣了，不能假装什么都没发生。你需要一本不会随电脑关机而消失的账本，并且需要有人依据账本决定下一步怎么做。

| 概念 | 大白话 | 系统里做什么 |
|---|---|---|
| Workflow | 一本业务操作手册 | 描述先后顺序、分支、等待和终止条件 |
| Saga | 一串独立办好的手续，办不下去就做补救 | 处理跨服务部分成功 |
| Compensation | 退款、取消预留、改签 | 用新的业务动作抵消旧动作 |
| Choreography | 接力赛，看到交棒就跑 | 各服务订阅事件并触发后续步骤 |
| Orchestration | 有总导演安排每个人什么时候上场 | 一个逻辑协调者明确管理流程 |
| Durable Execution | 换了工作人员，也能按账本接着做 | 持久保存进度并自动恢复 |
| Idempotency | 同一张收据不能报销两次 | 同一业务操作重复尝试不重复生效 |
| Signal | 客人签字后通知办事员继续 | 唤醒正在等待外部事件的流程 |

**最重要的区分：Saga 是业务失败时如何补救的设计模式；Orchestration/Choreography 是协调方式；Durable Execution 是让流程经得起宕机的执行机制。三者可以组合，不是三个互斥的选项。**

读每个方案都问：谁知道当前做到哪了？谁决定下一步？谁接手失败的工作？已经完成的动作如何补偿？重复执行是否安全？

---

# 第一部分：从一个普通 API 逐步演化

## 1. 为什么简单的多步骤流程很难？

先画出最朴素的订单履约过程。实际的流程不止有成功路径，还有失败、人工等待、外部回调等支线。

```mermaid
flowchart TD
    P[Charge Payment 扣款] --> I[Reserve Inventory 预留库存]
    I --> L[Create Shipping Label 打快递单]
    L --> W[Pick and Pack 仓库拣货打包]
    W --> E[Send Confirmation 发确认邮件]
    E --> C[Wait for Pickup 等快递取件]
    P -.->|支付未确认| PG[等待支付回调]
    PG -.-> P
    I -.->|没货| RF[退款或人工处理]
    L -.->|设备或物流服务故障| T[重试或创建工单]
    W -.->|可能几小时| H[等待人工完成]
    H -.-> E
    E -.->|发送失败| R[邮件单独重试]
    R -.-> E
```

假设顾客支付 $100，第三方支付成功，但你自己的服务器恰好死机。你还没给顾客留货，也没把付款成功写进订单状态。这时候回一个 HTTP 500 就结束了吗？当然不行：钱真的被扣了。

这里有两种性质不同的问题：

| 类型 | 例子 | 常见处理 |
|---|---|---|
| Infrastructure Failure 基础设施故障 | 网络超时、Worker 宕机、服务重启 | 有界重试、接管、恢复状态 |
| Business Failure 业务失败 | 库存不足、信用审批未通过 | 业务分支、取消或补偿 |
| Ambiguous Outcome 结果未知 | 支付 API 超时，不知道是否扣款 | 查询权威结果、同 key 幂等重试或对账 |
| Long Wait 长等待 | 等顾客签字、仓库人工打包 | 持久化等待、Signal、Deadline |

不能把四种情况都当作普通异常 `catch` 后重试。没货时无限重试可能没有意义；支付超时也不能马上认定没有扣款。

### 为什么这也是 AI Agent 系统设计的重要模式？

Agent 的计划可能包含检索、模型推理、工具调用、人工审批、再调用另一个工具。模型回答属于外部计算，工具调用可能造成真实副作用。它与订单流程有共同点：步骤多、长等待、失败结果不确定、需要恢复和审计。

**心法：先画成功路径，再逐步追问「这一步失败、超时、重复或机器宕机，会发生什么？」**

## 2. Single Server Primitive：普通函数调用

最初可以写成这样的 Python 风格伪代码：

```python
async def fulfill_order(order):
    try:
        await charge_payment(order)
        await reserve_inventory(order)
        # 服务器可能在这里崩溃
        await create_shipping_label(order)
        await send_confirmation_email(order)
        return {"status": "success"}
    except Exception:
        return {"status": "failed"}
```

```mermaid
flowchart LR
    C[Client] -->|Order| A[API Server]
    A --> P[Payment Service]
    A --> I[Inventory Service]
    A --> S[Shipping Service]
    A --> E[Email Service]
    P -.->|异步 Webhook| A
    F[Server crash 进度丢失] -.-> A
```

这个方案不是一无是处。若只是两三个短暂、低风险操作，它最简单，网络跳数少，也不用运营新组件。但 `async/await` 只表示等待异步调用，并不意味着进度会自动保存在磁盘上。

### 2.1 Crash：机器记不住做到哪一步

| 时刻 | 已发生的事 | 进程内变量 |
|---|---|---|
| 10:00:00 | 开始订单 123 | payment=false |
| 10:00:01 | 银行已扣 $100 | payment=true |
| 10:00:02 | 库存已预留 | inventory=true |
| 10:00:03 | 进程崩溃 | 全部内存变量丢失 |
| 10:01:00 | 新机器启动 | 不知道外部操作结果 |

就像你在厨房做蛋糕，把进度记在脑子里。你突然离开，换一个厨师，他看不到你脑子里的记录。盲目从头开始，可能放两次糖；直接跳过，又可能漏掉鸡蛋。

### 2.2 Callback Routing：回调可能落在另一台服务器

Webhook 是外部服务主动向你的 HTTP Endpoint 发送通知。例如支付平台不保证在原来的连接内告诉你最终结果，而是在几分钟后发送 `PaymentSucceeded`。

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as API Server A
    participant P as Payment Provider
    participant L as Load Balancer
    participant B as API Server B
    U->>A: 创建订单 123
    A->>P: 创建支付 pay_123
    P-->>A: Processing
    Note over A: 只在 A 内存记录关联关系
    P->>L: 支付成功 Webhook
    L->>B: 请求被分配到 B
    Note over B: B 没有 A 的内存记录
```

Sticky Session 不能真正修复这个问题。外部回调不是原用户的同一个会话，A 也可能在回调前已经重启。正确思路是共享、持久地保存 `payment_id -> order_id/workflow_id` 映射，而不是试图把所有回调送回原机器。

**心法：长流程不能依赖某台机器、某条 TCP 连接或某个线程的生命周期。**

## 3. 把进度写入 DB，为什么仍然不够？

可以先给每个订单建立持久化状态。例如：

| order_id | payment | inventory | shipping | next_attempt_at |
|---|---|---|---|---|
| 123 | COMPLETED | RESERVED | PENDING | 10:05 |

新机器读到这行数据，便知道支付与库存已经确认完成，下一步可能是创建物流单。

```mermaid
flowchart LR
    U[Client] --> L[Load Balancer]
    L --> A[API Server Pool]
    A --> P[Payment Service]
    A --> I[Inventory Service]
    A --> S[Shipping Service]
    A --> E[Email Service]
    A <-->|读写进度| D[(Order State DB)]
    P -->|Webhook| H[Callback Handler]
    H --> Q[Pub/Sub 或 Durable Queue]
    Q --> A
    R[Recovery Poller] -->|找待处理订单| D
    R -->|派发任务| A
```

DB 像餐厅墙上挂的订单本。它知道哪些桌已经点菜，但订单本自己不会走进厨房做饭。你仍然要实现以下基础设施：

- Recovery Poller：定期发现长时间卡住的流程。
- Work Claim：让一位 Worker 抢到订单处理权，而不是两个同时处理。
- Timeout / Retry：判断什么时候重试、最多几次、是否继续等待。
- Callback Routing：把外部事件定位到正确订单。
- Compensation：库存失败时退款，物流失败时释放库存。
- Observability：查看每一步失败原因、时长、重试次数和当前状态。

### 3.1 工程拓展：如何让两个 Worker 不重复抢同一个订单？

假设 Worker A 和 B 同时发现 `order_123` 是 PENDING。如果它们都简单读 DB 后开始工作，就可能创建两张快递单。

一种手写方案是原子取得租约（Lease）：

```sql
-- 概念示例：在短事务内尝试认领订单
UPDATE workflows
SET owner = :worker_id,
    lease_until = CURRENT_TIMESTAMP + INTERVAL '30 seconds',
    version = version + 1
WHERE workflow_id = :workflow_id
  AND status = 'READY'
  AND (lease_until IS NULL OR lease_until < CURRENT_TIMESTAMP)
RETURNING version;
```

只有拿到返回值的 Worker 才拥有这次处理权。生产实现需要考虑运行时间超过租约、续租、旧 Worker 恢复后继续写等情况。写回时检查版本或 fencing token（递增的所有权编号）；下游如果支持，也校验 fencing token。租约只能约束协调状态，不能独自保证已经发出去的支付请求不会重复生效，外部操作仍要幂等。

大白话：医院有一块任务牌，护士拿到牌后才接手病人。如果她离开太久，另一位护士可以接手，但第一位护士回来时不能拿着过期牌继续开药。

### 3.2 工程拓展：Dual-Write Problem 与 Transactional Outbox

写完订单状态后还要发一条 `OrderPlaced` 事件。两次写入属于不同系统：

```mermaid
flowchart TD
    A[保存订单到 DB] --> B{发布 Kafka 事件成功?}
    B -->|成功| C[下游继续]
    B -->|失败或宕机| D[订单存在但没人处理]
```

更可靠的方式：同一个本地 DB Transaction 内，同时保存业务状态和待发送事件（Outbox）。

```sql
BEGIN;
INSERT INTO orders(order_id, status) VALUES ('123', 'PENDING');
INSERT INTO outbox(event_id, aggregate_id, event_type)
VALUES ('event-123', '123', 'OrderPlaced');
COMMIT;
```

```mermaid
flowchart LR
    A[Order Service] -->|同一事务| D[(Orders + Outbox)]
    D --> R[Outbox Relay 或 CDC]
    R --> K[Kafka]
    K --> W[Idempotent Worker]
```

Outbox Relay 从已经提交的记录发布事件。如果发布成功后、标记已发送前死机，恢复可能再发布一次。所以 Outbox 解决的是「已提交的业务变更有机会被可靠发布」，不是自动 exactly-once；消费者依旧需要稳定 event_id 和幂等处理。

**心法：持久化状态解决「记得住」；任务调度解决「有人做」；幂等解决「重复做也没事」。三者不能互相替代。**

---

# 第二部分：Saga——业务做到一半失败怎么办？

## 4. Saga：每步独立提交，失败后补偿

Saga 可以理解为一串小事务，而不是一个跨多个服务、始终不提交的大事务。

假设这三个步骤：扣款 $100、预留一双鞋、创建物流单。每一步成功后都独立生效。如果物流无法创建，需要释放库存，再退款。

```mermaid
flowchart TD
    P[扣款成功] --> I[预留库存成功]
    I --> S{创建物流单}
    S -->|成功| F[继续履约]
    S -->|确定失败且无法继续| RI[释放库存]
    RI --> RF[退款]
    RF --> E[订单取消]
```

| Forward Action 正向操作 | Compensation 补偿 |
|---|---|
| Charge Payment | Refund Payment 退款 |
| Reserve Inventory | Release Reservation 释放预留 |
| Create Shipping Label | Void Label 取消标签（若尚未使用且支持） |
| Send Confirmation Email | 不能收回，可能需要更正通知 |
| 已发货 | 可能改为退货或人工处理 |

补偿一般按依赖关系逆序执行。不是所有步骤都有完美的反向操作，也不是每个流程都适合逆序机械回滚。要先定义业务可接受的终态。

### 4.1 退款与数据库 ROLLBACK 的本质区别

假设你的银行账户初始 $500。

本地 DB Transaction 内的未提交扣款如果失败，可以回滚。扣款没有作为已提交业务操作对外生效。

Saga 则可能有如下历史：

| 时间 | 动作 | 余额 |
|---|---|---:|
| 10:00 | 初始余额 | $500 |
| 10:01 | 支付扣款（已提交） | $400 |
| 10:02 | 库存不足 | $400 |
| 10:05 | 退款（新的已提交交易） | $500 |

最终余额一样，但两笔历史真实存在，期间顾客确实暂时少了 $100。退款也可能需要几天才能到账。

大白话：数据库回滚像草稿纸上的一行还没写进正式账本；Saga 补偿像正式账本记了支出，再记一笔收入。不能把已经发生的历史直接擦掉。

### 4.2 为什么不用 2PC / Distributed Transaction？

Two-Phase Commit（两阶段提交）可以让参加协议的多个数据库就一个事务的提交或中止达成一致。

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P as Payment DB
    participant I as Inventory DB
    C->>P: Prepare
    C->>I: Prepare
    P-->>C: Prepared
    I-->>C: Prepared
    Note over P,I: 保留事务所需资源和锁
    alt 所有参与者准备完成
        C->>P: Commit
        C->>I: Commit
    else 有参与者拒绝
        C->>P: Abort
        C->>I: Abort
    end
```

2PC 的难点是 Prepare 之后参与者可能等待最终决定，协调者故障时可能阻塞；它会增加网络和锁持有成本。更重要的是第三方支付 API、物流公司、仓库人工步骤一般不会参与数据库的事务协议。你也不能让一个数据库事务锁住库存三天等顾客签字。

| 比较 | 2PC | Saga |
|---|---|---|
| 目标 | 参与事务系统统一 commit/abort | 业务步骤局部提交并补偿 |
| 中间状态 | 由隔离和提交协议控制 | 允许存在业务中间态 |
| 资源占用 | 可能持有事务锁等待 | 不跨整个长流程持有数据库事务锁 |
| 外部服务 | 必须有兼容参与机制 | 可调用普通 API，需补偿或对账 |
| 适用 | 边界明确的短跨库事务 | 分钟至天的业务工作流 |

注意：2PC 不是自动提供所有隔离级别或线性一致性；Saga 也不会自动维护所有业务不变量。两者关注的保证不同。

### 4.3 工程拓展：不要把所有中间态都暴露为失败

订单可以显式建模：

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PAID: 支付确认
    PAID --> RESERVED: 库存确认
    RESERVED --> FULFILLED: 履约完成
    PAID --> COMPENSATING: 库存不足
    RESERVED --> COMPENSATING: 履约确定失败
    COMPENSATING --> CANCELLED: 补偿完成
    COMPENSATING --> MANUAL_REVIEW: 补偿结果未知
    PENDING --> CANCELLED: 确定未扣款且取消
    MANUAL_REVIEW --> COMPENSATING: 人工确认可继续补偿
    FULFILLED --> [*]
    CANCELLED --> [*]
```

不要在退款尚未确认时就返回 `FAILED_AND_REFUNDED`。应显示 `CANCEL_PENDING` 或 `REFUND_PENDING`。这样用户、客服、后台任务对真实状态有共同理解。

Saga 允许暂时不一致，不等于最后一定成功：要有可靠重试、业务补偿、对账和人工处理才能最终收敛。

### 4.4 工程拓展：Reservation、Pivot 与不可逆动作

把库存预留设计成 `reservation_id`，而不是一开始就永久扣除所有库存。比如最后一双鞋，Alice 预留后 Bob 不能再次买到；如果 Alice 的订单取消，释放自己的 reservation。预留可以设业务过期时间，但需要与付款及履约状态协调，防止付款成功后自动释放导致超卖。

一些动作是不可逆边界（Pivot）：包裹已经交给快递、邮件已发送、外部操作不可撤回。越过这个点后，通常优先向前完成，或切换到退货/纠错流程，而不是简单逆向撤销。

**心法：先定义业务终态和不可逆点，再决定哪个步骤重试、哪个步骤补偿。**

## 5. Compensation 本身也可能失败

假设库存不足，调用 `refund_payment(order_id)`，第三方支付返回超时。你不知道退款已经发生还是没有发生。

```mermaid
flowchart TD
    A[库存失败] --> B[标记 REFUND_PENDING]
    B --> C[发起退款 使用稳定退款 key]
    C --> D{结果}
    D -->|确定成功| E[标记 REFUNDED]
    D -->|临时错误| F[有界退避重试]
    F --> C
    D -->|超时 结果未知| G[查询支付平台或对账]
    G -->|已退款| E
    G -->|确定未退款| F
    G -->|仍无法确认| H[人工处理队列]
```

退款并不是魔法。它也是一个可能失败、可能重试、可能重复执行的 Activity。需要独立稳定的 idempotency key，例如 `order:123:refund:payment-456`，不要每重试一次就生成一个新的随机 key。

注意：如果前向扣款结果不确定，应先确认扣款状态，不能盲目退款或直接认为未支付。

大白话：订机票、酒店、租车。租车失败后，你取消酒店和机票，但酒店可能没有立即确认取消。你应该把它记成「取消申请中」，继续跟踪，而不是把信用卡账单上的扣款当作已经消失。

**面试表达：Compensation is a first-class, failure-prone operation. I would make it idempotent, retryable, observable, and provide a reconciliation or manual recovery path.**

---

# 第三部分：Saga 有两种协调方式

## 6. Choreography：没有总导演，大家靠事件接力

把公司想成几个相互独立的部门。销售在公告栏贴「订单已创建」，财务看到就收款；财务贴「款已收到」，仓库看到就留货。没有一个经理逐个给所有人打电话。

```mermaid
flowchart LR
    U[Client] --> A[API Server]
    A -->|OrderPlaced| K[(Durable Event Log)]
    K -->|OrderPlaced| P[Payment Workers]
    P --> PS[Payment Service]
    PS -->|Webhook| P
    P -->|PaymentCharged or PaymentFailed| K
    K -->|PaymentCharged| I[Inventory Workers]
    I -->|InventoryReserved or InventoryFailed| K
    K -->|InventoryReserved| S[Shipping Workers]
    S -->|ShipmentCreated| K
    K -->|ShipmentCreated| E[Email Workers]
    E -->|ConfirmationSent| K
    K -->|InventoryFailed| P
    P -->|PaymentRefunded| K
```

用 Kafka 作为 Durable Event Log（持久事件日志），按照不同主题保存订单、支付、库存、物流事件。Redis Streams 在适合其持久化与保留策略的场景也可承担类似角色。普通 Redis Pub/Sub 不保存离线期间遗漏的事件，不能直接等价替代可靠事件日志。

### 6.1 Event、Topic、Producer、Consumer 分别是什么？

| 名词 | 餐厅例子 | 技术含义 |
|---|---|---|
| Event | 一张写着「订单已创建」的小票 | 已发生事实的消息 |
| Topic | 财务、仓库各自关注的公告类别 | 按逻辑主题组织的事件流 |
| Producer | 贴出新小票的人 | 发布消息的服务 |
| Consumer | 看公告后做事的人 | 消费消息的 Worker |
| Consumer Group | 同一个部门的多个工作人员 | 分摊同一订阅的处理任务 |
| Offset | 已经看到第几张小票 | 某个 Partition 内的读取进度 |

一条事件可以这样设计（教学示例）：

```json
{
  "event_id": "evt-456",
  "event_type": "PaymentCharged",
  "order_id": "order-123",
  "payment_id": "pay-789",
  "correlation_id": "order-123",
  "causation_id": "evt-order-placed",
  "schema_version": 1,
  "occurred_at": "2026-01-01T10:00:00Z"
}
```

`correlation_id` 用于把同一个业务流程的事件串起来；`causation_id` 表示哪个事件导致当前事件；`event_id` 用于消息级去重。业务操作级幂等 key 则需要根据支付或库存等逻辑动作稳定生成，不能盲目用每次重发的新 event_id。

### 6.2 Durable Log 为什么能容错？

Worker 在处理完一条事件后提交 Offset。若中途宕机，Kafka 消费组重新分配 Partition，新 Worker 可以从已提交进度继续。前提是事件仍在保留期内、日志可靠保存、处理及提交顺序正确。

```mermaid
sequenceDiagram
    participant K as Kafka Partition
    participant A as Worker A
    participant B as Worker B
    K->>A: Event 101
    A->>A: 完成库存预留
    Note over A: 尚未提交消费进度就宕机
    Note over K,B: Consumer group 重新分配
    K->>B: 再次投递 Event 101
    B->>B: 检查业务幂等 key 已完成
    B->>K: 提交处理进度
```

为什么不能在预留库存之前就提交 Offset？因为之后若宕机，系统可能认为事件已经处理完成，实际库存没有预留。先处理、再提交会出现重复尝试；先提交、再处理会出现漏处理。一般选择前者，再用幂等解决重复。

实际还要确保只提交已经连续处理完成的 Offset，避免并行处理时越过尚未成功的消息。

**心法：允许小票被递交两次，但同一张小票只能入账一次。**

### 6.3 如何扩容？

一个 Kafka Partition 在同一个 Consumer Group 中通常由一个消费者负责。假设一个 Topic 有 12 个 Partition，部署 8 个消费者，可能有人负责 2 个 Partition。部署 20 个消费者，至少有 8 个消费者没有独立 Partition 可分配（具体实现和并行处理方式另论）。

```mermaid
flowchart LR
    K[Order Topic] --> P1[Partition 0]
    K --> P2[Partition 1]
    K --> P3[Partition 2]
    P1 --> W1[Worker 1]
    P2 --> W2[Worker 2]
    P3 --> W3[Worker 3]
```

按 `order_id` 分区，通常使同一订单在同一个 Topic Partition 中的事件具有日志顺序，但不能保证不同 Topic 之间全局有序，也不能保证网络回调的业务时间顺序。消费者仍应验证状态转换与版本，处理迟到、重复和乱序事件。

### 6.4 Choreography 与 Event Sourcing 的区别

Choreography 指的是如何协调工作。Event Sourcing 指的是用事件历史作为权威数据，并通过重放事件推导当前状态。

你完全可以有一个正常的 Orders 数据库作为订单权威来源，同时用 Kafka 传播 `OrderPlaced`，这属于事件驱动协调，但不一定是 Event Sourcing。事件流如果只保留七天，也不能说它永远保存全系统历史。

### 6.5 为什么流程越复杂，Choreography 越难维护？

```mermaid
flowchart TD
    O[OrderPlaced] --> P[Payment]
    O --> A[Analytics]
    O --> N[Notifications]
    P --> C[PaymentCharged]
    C --> I[Inventory]
    C --> R[Receipt]
    C --> L[Loyalty]
    I --> F[InventoryFailed]
    F --> RF[Refund]
    F --> S[Support]
    F --> N2[Failure Notification]
```

现在老板要求「付款成功以后、库存预留之前，插入一次风控审批」。你不能只新增一个独立的审计消费者就完成：旧库存消费者仍会在看到 `PaymentCharged` 时继续执行。必须修改事件契约、触发条件、部署兼容策略和历史在途订单。

相比之下，增加一个完全独立的 Analytics 消费者通常很容易，因为原主流程不必改变。

Choreography 的优点是服务团队相对独立、易增加旁路反应、消费者可横向扩容、有事件审计线索。代价是流程逻辑散在许多订阅里，排错和改变中间步骤更复杂。它并非不能处理高 QPS；它的问题主要是业务流程复杂度和治理成本，而非天然不能水平扩展。

### 6.6 工程拓展：避免消息死循环和毒消息

比如 A 消费 `InventoryFailed` 后产生退款事件，B 错误地把退款事件当成库存重新处理请求，可能形成无限循环。需要明确合法的状态转换、事件的业务版本、重试上限和异常隔离（DLQ / Dead Letter Queue）。DLQ 不是成功终态：必须有告警、排查、修复和有控制的重新投递。

**心法：新增独立反应适合事件驱动；改变主业务流程更适合显式编排。**

## 7. Orchestration：有一个逻辑总导演

Orchestrator 负责明确地决定「下一步该做什么」。它可以调用 Worker、等待结果，再根据结果继续、取消或补偿。

```mermaid
flowchart TD
    C[Durable Coordinator] -->|1 扣款| P[Payment Worker]
    P -->|结果| C
    C -->|2 预留| I[Inventory Worker]
    I -->|结果| C
    C -->|3 履约| S[Shipping Worker]
    S -->|结果| C
    C -->|失败时安排补偿| R[Refund or Release Worker]
    C <-->|保存执行状态| H[(Durable History or State)]
```

一个总导演不等于只部署一台服务器。协调者是逻辑角色，服务本身可以有多个节点和共享持久状态。不能为了避免「中央协调」就断言它必然是单点故障；要看实现是否有高可用、任务归属和恢复机制。

| 维度 | Choreography | Orchestration |
|---|---|---|
| 下一步由谁决定 | 订阅事件的各服务 | 明确的 Workflow Coordinator |
| 流程在哪里 | 分散在事件契约与 Worker 逻辑 | 代码或状态机定义 |
| 简单旁路扩展 | 方便 | 也可使用事件，但需考虑主流程边界 |
| 复杂分支、等待、补偿 | 容易分散难追踪 | 更容易集中描述和观察 |
| 运维 | 需要日志、消费组、事件治理等 | 需要运营/使用可靠工作流系统 |
| 适合 | 独立团队、中等复杂业务 | 多分支、长时间、需要集中控制的业务 |

两者可以共存：订单履约由 Temporal 编排，Analytics、审计、通知等旁路依旧订阅事件。

---

# 第四部分：Durable Execution 与 Temporal

## 8. Durable Execution：让代码在机器宕机后还能接着执行

普通函数从头到尾执行，机器重启会丢失内存中的程序计数器和局部变量。Durable Execution Engine 则记录足够的执行历史或状态，让新的 Worker 可以恢复逻辑进度。

Temporal 是代码式持久执行的典型例子。它与手写 Saga 最大的不同不是业务代码看起来多复杂，而是业务代码运行在一种有持久历史、任务调度、计时和重试机制的执行环境中。

### 8.1 Workflow 与 Activity：大脑和双手

| 概念 | 厨房类比 | 技术职责 |
|---|---|---|
| Workflow | 菜谱、决定下一步做什么 | if/else、循环、等待、调用 Activity、安排补偿 |
| Activity | 真正切菜、开火的人 | DB 查询、RPC、扣款、发邮件、模型推理、外部工具调用 |

Workflow 必须遵守确定性重放规则（Deterministic）；Activity 应能安全重试（Idempotent 或有等价恢复策略）。

下面是简化的 TypeScript 风格流程示例，强调正常分支和明确的库存业务失败；不是可直接上线的完整 Temporal 项目。

```typescript
const a = proxyActivities<Activities>({
  startToCloseTimeout: '5 minutes',
  retry: { maximumAttempts: 3 },
});

async function fulfillOrder(order: Order) {
  const payment = await a.chargePayment({
    orderId: order.id, key: `${order.id}:charge`,
  });
  if (payment.status === 'DECLINED') return 'PAYMENT_FAILED';
  // 约定 chargePayment 只有明确成功或明确拒绝才返回。
  // 未知结果要在 Activity 中通过幂等重试/查询解决，
  // 或进入人工处理，不应直接当成拒付。
  const stock = await a.reserveInventory({
    orderId: order.id, key: `${order.id}:reserve`,
  });
  if (stock.status === 'OUT_OF_STOCK') {
    await a.refundPayment({
      paymentId: payment.id, key: `${order.id}:refund`,
    });
    return 'CANCELLED_AND_REFUNDED';
  }
  await a.shipOrder({ orderId: order.id, key: `${order.id}:ship` });
  await a.sendConfirmation({ orderId: order.id, key: `${order.id}:email` });
  return 'FULFILLED';
}
```

工程上仍要补上物流明确失败时释放库存、退款的逻辑，以及邮件失败后的独立通知重试。发货结果未知时不能直接取消并退款；发货已经完成时也不应因邮件失败就撤销整个订单。引擎不理解业务规则，开发者需要显式设计。

## 9. Temporal Architecture：谁负责什么？

```mermaid
flowchart LR
    U[Client] --> A[API Server]
    A <-->|Start / Signal / Query| T[Temporal Server]
    subgraph Cluster[Temporal Cluster]
        T <-->|保存 History 与任务状态| H[(Persistence / History DB)]
        T --> Q[Task Queues]
    end
    Q <-->|Poll / Report| W[Workflow Workers]
    Q <-->|Poll / Report| X[Activity Workers]
    X <-->|真正调用| S[External Services]
```

- Temporal Server：协调与记账，处理任务、计时、持久历史等；不直接运行你写的订单业务函数。
- History / Persistence：保存每次运行的事件历史，包括 Activity 调度、完成、结果和信号等。
- Workflow Worker：执行 Workflow 的决策代码，通过 History 恢复局部状态并决定下一步。
- Activity Worker：真正调用支付、库存、物流等外部系统，再报告结果。
- Task Queue：传递工作任务，让 Worker 主动领取并执行。不是业务权威数据库，也不是同一条队列必须处理所有工作。

Workflow Worker 与 Activity Worker 可以在同一进程，也可独立部署和扩容。历史数据库和 Temporal 服务需要高可用设计，不是加上引擎就自动消除所有故障。

### 9.1 `await processPayment()` 背后到底发生什么？

```mermaid
sequenceDiagram
    participant W as Workflow Worker
    participant T as Temporal Server
    participant H as History DB
    participant A as Activity Worker
    participant P as Payment Provider
    W->>T: Schedule chargePayment
    T->>H: 记录 ActivityTaskScheduled
    A->>T: Poll Activity Task Queue
    T-->>A: chargePayment task
    A->>P: charge with stable key
    P-->>A: pay-789 succeeded
    A->>T: Report completion
    T->>H: 记录 ActivityTaskCompleted + result
    W->>T: Poll Workflow Task
    T-->>W: History / new events
    W->>W: 继续决策 reserveInventory
```

大白话：餐厅经理把「请财务收款」记到任务本上，财务员工拿到任务后真正收钱，再把收据交回经理。经理看到收据才安排仓库，而不是自己去银行排队。经理换人时，只要看任务本和收据就能继续。

注意，图中省略了 Worker 缓存、内部服务分片与具体协议；目的是理解职责，不是完整生产部署图。

## 10. 最重要：Deterministic Replay 怎么恢复？

假设 Workflow 已经成功完成 payment 和 inventory，接下来应该 ship。

### 10.1 第一次执行时的 History

| 序号 | 历史事件（简化） | 内容 |
|---|---|---|
| 1 | WorkflowExecutionStarted | order-123 |
| 2 | ActivityTaskScheduled | chargePayment |
| 3 | ActivityTaskCompleted | pay-789, success |
| 4 | ActivityTaskScheduled | reserveInventory |
| 5 | ActivityTaskCompleted | reservation-456 |
| 6 | Worker crash | Workflow Worker 本地内存消失（示意，不是必须有此历史事件） |

```mermaid
flowchart TD
    A[第一次运行 Workflow] --> B[真正扣款]
    B --> C[History 记录支付结果]
    C --> D[真正预留库存]
    D --> E[History 记录预留结果]
    E --> F[Workflow Worker 崩溃]
```

### 10.2 新 Worker 恢复时：从头运行代码，不是从头做业务

```mermaid
flowchart TD
    A[新 Workflow Worker 读取 History] --> B[从函数开头重放决策代码]
    B --> C[遇到 chargePayment]
    C -->|历史已有成功结果| D[返回 pay-789 不再调用支付]
    D --> E[遇到 reserveInventory]
    E -->|历史已有成功结果| F[返回 reservation-456]
    F --> G[遇到 shipOrder]
    G -->|尚未安排过| H[安排新的 Activity Task]
```

用 Python 风格的极简模拟理解（并不是 Temporal SDK 或完整的执行引擎）：

```python
history = {
    "charge": {"payment_id": "pay-789"},
    "reserve": {"reservation_id": "res-456"},
}

def activity(step):
    if step in history:
        return history[step]  # 回放已有结果
    result = execute_external_step(step)
    history[step] = result   # 真实系统要可靠持久化
    return result

def workflow():
    payment = activity("charge")
    reservation = activity("reserve")
    shipment = activity("ship")
    return shipment
```

真实引擎匹配的是历史事件与确定性指令顺序，不是简单地按字符串查字典；示例也省略了调用成功但历史记录失败的灰色窗口，后面会专门解释。

### 10.3 大白话：听录音重演，而不是重复付钱

老师带学生做实验。助教把每次实验结果记录了下来。新老师从实验说明书第一页开始读，第一步问「温度多少」，直接读上一次记录 20℃；第二步问「重量多少」，读记录 5g。直到发现第三步没有做过，才真正开始实验。

所以 Replay 重新运行的是**决策代码**，使用已记录的结果重建局部变量和控制流程。它不应该重新产生已确认完成的外部副作用。若某个 Activity 已调度但尚无完成结果，恢复应遵循它的现有任务和重试状态，而不是简单重复创建新逻辑动作。

**心法：重放的是脑子里的决策，不是双手已经完成的动作。**

## 11. 为什么 Workflow 必须 Deterministic（确定性）？

如果用相同输入和历史重放，应该安排相同的 Activity、Timer、Signal 等指令，才能与历史对应。

举例：第一次运行时 `random()` 返回 0.9，于是选择扣款；宕机之后重放时它返回 0.1，于是选择不扣款。历史中已经有扣款事件，但新代码要走另一条路，引擎无法正确匹配。

```mermaid
flowchart TD
    A[相同输入与历史] --> B{非确定性分支?}
    B -->|第一次随机数 0.9| C[安排扣款]
    B -->|重放随机数 0.1| D[跳过扣款]
    C --> E[指令与历史不一致]
    D --> E
```

| 操作 | Workflow 直接做是否合适 | 原因或替代办法 |
|---|---|---|
| if/else 根据已记录 Activity 结果 | 合适 | 重放得到同一结果 |
| 直接查询数据库最新余额 | 不合适 | 重放时余额可能已经变了；放 Activity |
| 网络请求调用 LLM | 不合适 | 输出可能不同；放 Activity 并记录结果/引用 |
| 普通随机数、系统时间 | 需遵守 SDK 规则 | 使用引擎提供的确定性时间/随机 API 或 Activity |
| 发送邮件、退款 | 不应直接做 | 外部副作用放到 Activity |

部分 SDK 会对时间和随机行为提供可重放的封装。不能机械地认为所有 `Date.now()` 或随机 API 在每种 SDK 中都禁止；要使用该运行时支持的确定性机制。

工程拓展：在 Agent Workflow 里，模型推理应当视作 Activity。第一次模型选择了「先读取数据」，重放时应使用已经记录的模型决策，而不是重新问模型一次并可能得到「先执行删除」。要保存模型输出或不可变版本的引用，并将有副作用的工具执行单独建模、授权和幂等。

## 12. Activity 为什么仍然需要 Idempotency？（核心追问）

前面说已记录成功的 Activity 在正常 Replay 时不重做，那为什么还要幂等？因为「外部已经成功」与「Temporal 已经记录成功」不是同一件事。

```mermaid
sequenceDiagram
    participant T as Temporal Server
    participant W as Activity Worker
    participant P as Payment Provider
    T->>W: charge(order-123)
    W->>P: 请求扣款 $100
    P-->>W: 成功
    Note over W: Worker 在报告结果前宕机
    Note over T: 历史只有 Scheduled 没有 Completed
    T->>W: 超时后重新安排 Activity 尝试
    W->>P: 再次使用同一个幂等 key
    P-->>W: 返回原支付结果 不再扣款
    W->>T: 报告成功
```

如果不使用稳定的业务 key，第二次支付可能再扣 $100。即使 Temporal 的 History 完全可靠，也不能自动知道第三方是否已经完成操作。

| 情况 | 已知结果 | 处理 |
|---|---|---|
| Activity 成功已记入 History | 确认成功 | Replay 读历史结果，不再次执行已完成的逻辑 Activity |
| Activity 尚未执行或明确失败 | 确认未成功（按错误语义） | 符合策略则重试 |
| 外部成功但结果报告丢失 | 不确定 | 稳定 key 幂等重试或查权威结果 |
| 超时但旧 Worker 仍在执行 | 可能并发尝试 | 下游幂等与必要的所有权保护 |

**记忆公式：Workflow = deterministic decision；Activity = idempotent side effect。**

---

# 第五部分：长等待、外部事件和托管状态机

## 13. Durable Wait：为什么可以等待 30 天而不占线程？

签合同的流程可能要等客户五分钟，也可能要等一个月。如果一个后台进程直接 `sleep(30 days)`，机器重启会丢进度，也不应长期占用线程、连接或执行槽位。

Workflow Engine 可以记录持久化 Timer 和等待条件，让 Worker 去做其他任务。外部事件到来或 Timer 到期时，重新安排 Workflow Task。等待仍占持久状态及引擎管理资源，并非完全零成本。

```mermaid
sequenceDiagram
    participant W as Workflow Worker
    participant T as Temporal Server
    participant S as Signing Service
    participant U as Customer
    W->>S: 通过 Activity 发出签署请求
    W->>T: 等待 documentSigned 或 30 天 Timer
    Note over W,T: 持久化等待状态，释放 Worker
    U->>S: 5 天后签字
    S->>T: 通过 Webhook Handler Signal 对应 Workflow
    T->>W: 安排 Workflow Task
    W->>W: 恢复状态并判断签署结果
```

### 13.1 Signal 是什么？

Signal 是外部发送给某个 Workflow 的异步消息。比如 `driverAccepted`、`paymentConfirmed` 或 `documentSigned`。引擎负责将信号与正确的 Workflow Execution 关联。

| 概念 | 类比 |
|---|---|
| Webhook | 邮递员把签好的文件送进公司 |
| Callback Handler | 前台核验文件、找对应档案号 |
| Signal | 前台通知正在等待的办事流程 |
| Durable Timer | 到期提醒的预约日历 |

Webhook 与 Signal 不是同一个东西：Webhook 是外部 HTTP 通知方式；Signal 是工作流引擎内接收事件的接口。

### 13.2 签署流程示例：30 天没签，提醒，再等 7 天

```mermaid
flowchart TD
    A[Send for signature] --> B{30 天内签署?}
    B -->|Signal 到达| C[处理签名]
    B -->|Timer 到期| D[发提醒]
    D --> E{再等 7 天}
    E -->|已签署| C
    E -->|超时| F[取消文档或人工处理]
```

TypeScript 风格教学示例：

```typescript
const documentSigned = defineSignal<[SignatureData]>('documentSigned');

async function documentSigningWorkflow(docId: string) {
  let signature: SignatureData | undefined;
  setHandler(documentSigned, data => {
    if (!signature) signature = data;
  });
  await a.sendForSignature(docId);
  if (!(await condition(() => signature !== undefined, '30 days'))) {
    await a.sendReminder(docId);
    if (!(await condition(() => signature !== undefined, '7 days'))) {
      await a.cancelDocument(docId);
      return 'CANCELLED';
    }
  }
  await a.processSignature(signature!);
  return 'SIGNED';
}
```

### 13.3 工程拓展：Signal 到得太早、太晚、重复怎么办？

1. 创建流程时保存外部 `document_id -> workflow_id` 的关联；信号处理器应在等待前准备好。
2. 验证外部 Webhook 签名、身份和事件归属，不能让任何人凭一个 ID 就批准流程。
3. Webhook 可以重复投递；使用 `provider_event_id` 或业务版本去重。
4. 如果签名与取消几乎同时到达，要明确谁有权改变终态，必要时向签署服务查询最新权威状态。
5. 流程已经结束后收到信号，不能无条件重新开启；进入审计或另一个纠错流程。

大白话：你预订餐厅，过了保留座位的时间，餐厅可能已经给了另一桌。迟到通知不能直接把座位抢回来，需要判断当前实际状态。

**心法：长等待持久化的是条件和截止时间，不是让一个线程一直睡觉。**

## 14. Managed Workflow Systems：用状态机而不是普通函数表达流程

Temporal 是 code-driven 的代表；AWS Step Functions、Google Cloud Workflows 是偏 declarative 的代表。它们都用于持久编排，但恢复方式不同。

```mermaid
stateDiagram-v2
    [*] --> ProcessPayment
    ProcessPayment --> CheckPaymentResult
    ProcessPayment --> ResolveUnknownPayment: Task error
    CheckPaymentResult --> ReserveInventory: Success
    CheckPaymentResult --> PaymentFailed: Declined
    ReserveInventory --> CheckInventory
    CheckInventory --> ShipOrder: Reserved
    CheckInventory --> RefundPayment: Out of stock
    ShipOrder --> Completed: Confirmed
    RefundPayment --> Cancelled: Confirmed
    ResolveUnknownPayment --> ManualReview
    PaymentFailed --> [*]
    Completed --> [*]
    Cancelled --> [*]
    ManualReview --> [*]
```

状态机每个节点是一个 State。Task 做工作，Choice 做分支，Wait 表示等待，Retry/Catch 表示失败处理。状态机也可以有循环，所以不是所有工作流都严格是 DAG（有向无环图）。

### 14.1 一个小型状态机定义

以下为 Amazon States Language 风格的简化示例，只演示支付分支，不是完整订单履约定义；实际需填写真实 Lambda 资源与权限，并补充重试及未知结果处理。

```json
{
  "StartAt": "ProcessPayment",
  "States": {
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:processPayment",
      "ResultPath": "$.paymentResult",
      "Next": "CheckPaymentResult",
      "Catch": [
        {"ErrorEquals": ["States.ALL"], "Next": "ManualReview"}
      ]
    },
    "CheckPaymentResult": {
      "Type": "Choice",
      "Choices": [
        {"Variable": "$.paymentResult.success", "BooleanEquals": true, "Next": "PaymentAccepted"}
      ],
      "Default": "PaymentDeclined"
    },
    "PaymentAccepted": {"Type": "Succeed"},
    "PaymentDeclined": {"Type": "Fail"},
    "ManualReview": {"Type": "Fail"}
  }
}
```

这里 ManualReview 是进入人工处理的示意终止状态，实际应用还要持久记录工单并通知处理人员，不能仅靠 `Fail` State 自动完成对账。

### 14.2 Temporal vs Step Functions：不是谁更高级，而是谁适合需求

| 维度 | Temporal | AWS Step Functions（以 Standard 为例） |
|---|---|---|
| 表达方式 | 常规编程语言描述决策逻辑 | 状态机定义，可通过 CDK 等工具生成 |
| 恢复模型 | 读取 History，确定性 Replay | 服务端保存 State Machine 的运行进度并恢复 |
| 复杂逻辑 | 循环、分支、动态逻辑表达自然 | 逻辑需要适应状态机模型 |
| 运维 | 自建或使用托管 Temporal | 云厂商管理工作流服务 |
| 观察方式 | Workflow History 与任务监控 | 可视化状态机执行与历史 |
| 约束 | 历史大小、确定性、版本管理等 | 执行时长、状态 payload、服务配额等 |

面试可以提到 Standard Workflow 的执行时长与状态载荷存在上限（学习场景中的典型数字为一年、256 KiB），具体配额应在真实部署时核实。不要拿某一工作流类型的保证直接套给所有模式。Azure Durable Functions 也是代码式编排/持久执行方案之一，不应仅因它是托管服务就归为声明式 JSON 状态机。

Apache Airflow 常用于定时批处理、ETL 数据流水线。比如每天凌晨读取销售数据、清洗、汇总、写入报表。它也有等待机制，但与按用户请求触发、持续数天且频繁接收回调的业务流程相比，典型定位不同。DBOS、Hatchet、Conductor 等也属于可考虑的工具生态；面试不必背所有产品名。

**心法：选工具时先说恢复模型，再说表达能力、运维成本和限制。**

---

# 第六部分：Senior SDE 高频 Deep Dive

## 15. Deep Dive 1：Saga Coordinator 自己挂了怎么办？

面试官问：已经支付和预留库存，Coordinator 宕机，新 Coordinator 怎样知道是继续发货还是退款？

回答要分清三种状态，而不是一概从头开始。

| 状态 | 例子 | 恢复动作 |
|---|---|---|
| 已确认完成 | 付款成功已持久化 | 跳过该逻辑动作，使用结果 |
| 明确还未执行 | 还没有安排物流 | 安排下一步 |
| 已发起但结果未知 | 物流创建超时 | 查询结果或使用原幂等 key 重试 |

如果业务失败已经被记录，而且已经开始补偿，恢复时应该继续补偿路径，不应突然恢复正向流程。手写 Coordinator 要保存状态、任务所有权、尝试与补偿进度；Durable Engine 将许多执行层基础设施封装起来，但业务判断仍要由你定义。

```mermaid
flowchart TD
    A[Worker/Coordinator crash] --> B[读取持久进度]
    B --> C{当前状态}
    C -->|Forward 已完成| D[继续下一步]
    C -->|Forward 结果未知| E[幂等重试或查结果]
    C -->|Compensating| F[继续未完成补偿]
    C -->|人工处理| G[保留待处理状态]
```

工程拓展：RTO（多久恢复工作）取决于故障检测、任务超时、重新调度以及积压；RPO（可能丢失多少状态）取决于持久化及复制策略。Workflow Worker 的代码恢复不等于第三方系统永不丢数据。真实设计还需考虑引擎存储故障、跨可用区、备份与恢复。

## 16. Deep Dive 2：10,000 个运行中的 Workflow，如何发布新版本？

贷款审批可能要持续一周。今天增加一项合规检查。旧版流程：提交材料 → 信用审核 → 放款。新版流程：提交材料 → 信用审核 → 合规审核 → 放款。

如果直接替换 Workflow 代码，旧订单历史可能已经记录 `DisburseLoan`，新代码却在那个位置想安排 `ComplianceCheck`。这可能破坏确定性 Replay。

### 16.1 Workflow Versioning：旧流程用旧版，新流程用新版

```mermaid
flowchart LR
    L[已经运行的贷款流程] --> V1[Workflow v1 Worker]
    N[新贷款申请] --> V2[Workflow v2 Worker]
    V1 --> F1[按旧版完成或显式迁移]
    V2 --> F2[包含新合规步骤]
```

好处：兼容、容易理解、降低变更风险。缺点：旧版本可能需要保留很久。如果新法规要求所有尚未放款的业务立即执行合规检查，单纯等待旧流程完成不够。

### 16.2 Workflow Migration / Patch：兼容历史地改变未来路径

Temporal 有 Patching 思路。以 TypeScript 风格举例：

```typescript
if (patched('add-compliance-check')) {
  await a.complianceCheck(loanId);
}
await a.disburseLoan(loanId);
```

- 新流程，或尚未执行到插入点的流程：可以走新逻辑并记录相应的版本标记。
- 已按旧逻辑经过插入点、历史中已有后续指令的流程：重放时保留旧路径，避免历史不匹配。

这不代表已通过该点的旧流程会自动补做合规检查。若法规必须覆盖那些流程，要设计额外迁移、暂停或独立补救逻辑。对已产生的不可逆操作尤其谨慎。

对于声明式工作流，正在运行的执行通常基于启动时的定义；若要改变已运行的流程，可能需要显式迁移或在预设分支中读取新规则。不能简单停止再重启，因为已完成的外部步骤可能再次执行。

### 16.3 工程拓展：部署前应该问什么？

| 问题 | 处理方式 |
|---|---|
| 哪些版本仍有活跃实例？ | 监控版本分布与存量 |
| 新步骤需要追溯旧实例吗？ | 由业务合规要求决定，单独迁移 |
| 老 Activity 输入输出是否兼容？ | 使用向后兼容 Schema 或版本化接口 |
| 如何验证代码能重放历史？ | 用代表性旧 History 做 Replay 测试 |
| 什么时候能移除旧分支？ | 确认相关旧历史与运行不再依赖该分支 |

大白话：修订毕业条件时，你不能把已经毕业的学生直接送回大一。要判断新规适用哪个年级，老生是否需要补课。

**心法：更新的是未来决策，不是篡改已经发生的历史。**

## 17. Deep Dive 3：History 越积越大怎么办？

Temporal 用历史恢复局部状态。长时间循环的 Workflow 不断记录事件，可能导致存储、网络传输和 Replay 成本越来越高。

假设一个长期 Agent Workflow 每 10 秒检查一次任务，每次产生约 8 个历史事件：一天有 8,640 次循环，约 69,120 个事件。这里只是数量级推算，不代表 Temporal 每次循环一定生成 8 个事件或固定限制。随着运行时间变长，历史会增长。

### 17.1 第一层：减小 Activity 输入与结果

不要把 100 MB 文档、完整日志、全部对话或大型模型输出直接塞进每个 Activity Result。把内容放到对象存储或权威数据库，只传递 `object_key`、`document_id`、`content_hash` 等小引用。

```mermaid
flowchart LR
    A[Activity 生成大型结果] --> S[(Object Storage / DB)]
    A -->|保存不可变引用与必要摘要| H[(Workflow History)]
    H --> W[Workflow 恢复]
    W -->|需要详细结果时安排 Activity| R[读取对应版本]
    R --> S
```

注意引用必须在恢复时仍然有效，版本稳定，访问权限正确。把可变 URL 放进历史并在重放时直接读取最新内容，会破坏恢复语义。Workflow 决策所需的稳定小结果可以直接保留在 History；真实读取仍由 Activity 执行。

### 17.2 第二层：Continue-as-New

想象你每年写一本日记。工作十年以后，不需要每天出门前重新看完十本日记。你写一张摘要：当前工作、未完成事项、上次处理的位置，然后开始一本新日记。

```mermaid
flowchart TD
    A[Run 1 History 持续增长] --> B[达到安全切换点]
    B --> C[保存业务当前状态]
    C --> D[Continue-as-New]
    D --> E[Run 2 新 History]
    E --> F[从保存的逻辑位置继续]
```

新 Run 具有新的 Run ID；逻辑 Workflow ID 可保持不变。旧 Run 的 History 不是立刻被物理删除，而是遵循保留策略；新 Run 不再需要把旧 Run 的完整 History 作为自己的重放历史。

要传递哪些状态？例如：下一条待处理事件位置、当前余额/计数、最后处理的事件 ID、未完成业务标识、配置版本及必要的去重信息。应在没有未处理的关键 Signal、或有明确移交策略的安全边界进行切换；不能无意中漏掉消息。真正的业务数据仍可保存在外部权威存储中。

Python 风格心智模型：

```python
# 示意：切换前处理好待办消息并保存必要状态
state = {"processed_until": 9000, "total": 28000}
continue_as_new(state)
# 新 run 从 processed_until 继续，不是从订单第一步重新扣款
```

**心法：长期运行的进程要限制自己的历史负担；传递当前状态，不重复携带所有已经消化的过去。**

## 18. Deep Dive 4：Exactly Once 到底能不能实现？

把问题拆成三个层次：

| 概念 | 关注什么 |
|---|---|
| Message delivery | 消息被送达几次 |
| Activity attempt | 实际执行代码尝试了几次 |
| Business effect | 钱被扣了几次、库存被占了几次 |

我们最在意的是第三个。引擎可以管理任务和记录成功，但在网络中断后不能凭空判断外部副作用是否发生。不要笼统说所有系统都无法提供任何 exactly-once 保证；应具体说明跨哪些边界、对哪些可观测效果有保证。

### 18.1 错误实现：先查，再执行，再记完成

```python
# 错误：不是原子操作
if not db.exists(operation_key):
    provider.charge(amount=100)
    db.insert(operation_key)
```

有两种错误：两个 Worker 同时检查都看到不存在；或者支付成功后、写本地记录前宕机。第二次尝试又会扣款。

### 18.2 如果副作用都在同一个数据库里

可以让唯一业务 key 和修改业务数据属于同一数据库事务。

```sql
BEGIN;
INSERT INTO processed_operations(operation_key)
VALUES ('order-123:reserve')
ON CONFLICT DO NOTHING;
-- 仅当上一步确实插入新记录时才执行以下业务更新；
-- 否则读取既有处理结果并返回。
UPDATE inventory SET available = available - 1
WHERE sku = 'shoe-1' AND available >= 1;
-- 若没有更新到库存行，按业务语义回滚或保存明确失败结果。
COMMIT;
```

这里需要在事务中检查 affected rows，并记录业务结果；不能把示意 SQL 的注释误当成数据库自动执行分支。这使操作标记与业务数据修改可以原子提交。

### 18.3 如果副作用发生在外部支付系统里

推荐优先使用支付平台提供的 Idempotency Key，让幂等边界覆盖真正的扣款操作，而不是只在调用者 DB 上做标记。Key 的作用域、参数一致性与保留期要符合提供商合同，且重试周期不能超出可安全去重的范围。

```python
# 伪代码：提供商必须真正支持幂等语义
key = f"{order_id}:charge:v1"
result = payment_provider.charge(
    amount=100, currency="USD", idempotency_key=key
)
return result
```

同一笔业务支付的重试沿用同一个 key，不同支付或退款动作使用不同 key。不能用每次 RPC request ID、每次 Activity attempt 的序号，或每次都重新生成的 UUID 当业务幂等 key。

### 18.4 IN_PROGRESS / COMPLETED：处理灰色窗口

```mermaid
stateDiagram-v2
    [*] --> IN_PROGRESS: 原子认领 operation key
    IN_PROGRESS --> COMPLETED: 确认外部成功并保存结果
    IN_PROGRESS --> UNKNOWN: 超时或 Worker 宕机
    UNKNOWN --> COMPLETED: 对账确认成功
    UNKNOWN --> IN_PROGRESS: 确认未成功 或供应商幂等重试
    UNKNOWN --> MANUAL_REVIEW: 无法安全判断
    COMPLETED --> [*]
```

| 查询到的状态 | 应该做什么 |
|---|---|
| 没有记录 | 通过唯一约束或原子操作认领执行权 |
| IN_PROGRESS 且所有者正常 | 等待或返回处理中，不争抢重复执行 |
| IN_PROGRESS 已超时 / UNKNOWN | 查询提供商、用原 key 安全重试或对账 |
| COMPLETED | 返回已保存结果，不重复产生副作用 |

IN_PROGRESS 并没有关掉外部调用与本地记录之间的原子性窗口。它的价值是把不知道的情况显式标记出来，而不是把未知错误当成失败来盲目重试。如果邮件提供商既无幂等 key，也无法查询是否已发送，就无法仅靠本地去重表证明只发了一封。你需要权衡重复邮件与漏发邮件的业务成本，并允许人工对账或明确的近似策略。

大白话：你用银行卡买菜，刷卡机突然没显示成功。正确做法是先查支付记录或让收银系统使用同一支付流水号，而不是立刻再刷一次。

**面试表达：Activity attempts can be at least once when retries are enabled. We make the business effect effectively once through a stable operation ID and an idempotent downstream operation, or reconcile ambiguous outcomes before retrying.**

## 19. 工程拓展：Retry、Timeout、Heartbeat、Cancellation

这四个词容易混淆。

| 概念 | 大白话 | 作用 |
|---|---|---|
| Timeout | 等到约定时间还没结果 | 判断当前等待不能无限持续 |
| Retry | 再试一次 | 恢复短暂故障，需幂等 |
| Heartbeat | 干活的人定时报平安 | 发现长期 Activity 失联，也可记录恢复所需进度 |
| Cancellation | 发出停止请求 | 让任务尽量终止，不等于撤销已生效的副作用 |

举例：下载一个大型文件可能用十分钟。如果 Worker 每十秒 Heartbeat 一次，故障后引擎可更早发现失联。Heartbeat 不是支付成功证明；进度检查点也不能替代权威业务结果。

一个合理的教学重试策略是 1s、2s、4s、8s……加入随机抖动（Jitter）且限制最大间隔、尝试次数或总 Deadline。不要让成千上万个 Workflow 在依赖服务恢复时同时重试。对于确定的参数错误、库存不足等业务失败，进入明确的业务分支；对超时未知结果，按上节处理。

Activity 执行超时不代表外部服务立即停止工作。若原 Worker 后来成功，新的尝试可能与旧的并发。这也是幂等与业务所有权控制必须同时存在的原因。

**心法：超时表示我没等到答案，不表示事情没发生。取消表示我请求停止，不表示历史被撤销。**

---

# 第七部分：把模式迁移到真实系统设计题

## 20. Uber / Ride Matching：等司机接受订单

乘客请求叫车后，匹配服务寻找附近司机，发送邀请，等待司机接受或超时。如果第一个拒绝，就尝试下一个。

```mermaid
flowchart LR
    C[Client] --> R[Rider Service]
    C --> D[Driver Service]
    R -->|Request Ride| T[Temporal Workflow]
    T <-->|安排任务和等待信号| M[Matching Workers]
    M -->|Propose Ride| D
    D -->|Accept or Reject Ride Signal| T
    M -->|Notify Ride Found| R
```

```mermaid
flowchart TD
    A[乘客请求] --> B[查找附近司机]
    B --> C{仍有候选司机?}
    C -->|有| D[发送司机邀请]
    D --> E{接受、拒绝或超时}
    E -->|拒绝或超时| C
    E -->|接受| F[原子确认匹配]
    F -->|司机仍可用| G[通知乘客]
    F -->|司机已经接别单| C
    C -->|没有| H[重新搜索或结束]
```

为什么还要原子确认匹配？因为同一司机可能同时收到两个乘客的邀请。Workflow 负责一笔乘客请求的生命周期，但跨不同乘客 Workflow 的司机唯一占用是独立的并发控制问题。需要 Driver Service 使用原子预留、条件更新等保护约束。

迟到接受也要带 `offer_id` 和过期时间，不能让上一位已超时司机突然覆盖当前匹配结果。

## 21. Payment / Notification / Agent：不同系统的共性与边界

| 场景 | Workflow 管理什么 | 哪些事情不能只靠 Workflow |
|---|---|---|
| Payment | 扣款、确认、对账、退款、等待回调 | 支付提供商幂等、账本正确性、权限控制 |
| Notification | 邮件失败后切换渠道、重试、用户确认 | 提供商重复发送语义、用户订阅偏好 |
| Uber | 多轮匹配、司机接受、取消、超时 | 司机资源原子预留、位置索引 |
| AI Agent | 模型决策、检索、工具执行、人工审批 | 工具级权限、危险操作审批、业务幂等 |
| ETL | 多数据处理阶段依赖、失败后重跑 | 大规模数据计算、数据质量与存储设计 |

### 工程拓展：一个 AI Security Agent 的流程例子

这是模式迁移练习，而非产品 API 规范。目标是让自动安全分析 Agent 先读取告警与证据、提出建议，再由人审批高风险动作。流程不应持有某台推理 Worker 的内存等待几小时。

```mermaid
flowchart TD
    A[Security Alert] --> W[Durable Workflow]
    W --> R[Activity: Retrieve evidence]
    R --> M[Activity: LLM propose action]
    M --> P{Policy check}
    P -->|只读低风险| V[Activity: Analyze]
    P -->|高风险需要审批| H[Wait for Human Approval Signal]
    P -->|不允许| D[记录拒绝]
    H -->|批准 且重新授权| T[Activity: Execute approved tool]
    H -->|拒绝或超时| D
    T --> S[持久记录操作结果]
    V --> S
```

模型推理与工具调用可能返回不同结果，因此记录必要决策及不可变证据引用；实际执行工具前重新验证权限、目标和审批是否仍有效。不要把模型输出当作授权，也不要让 Replay 再次执行已经确认完成的外部动作。每个逻辑工具调用用稳定 operation_id，失败时依工具语义查询结果或重试。并非所有工具副作用都能补偿，危险动作需要更严格的前置控制。

---

# 第八部分：什么时候用？什么时候不要用？

## 22. 选型思路：先从最简单的合理方案开始

```mermaid
flowchart TD
    A{操作是否跨多步骤?}
    A -->|否| B[同步 API 或简单 Queue]
    A -->|是| C{全部操作能在短本地事务完成?}
    C -->|是| D[使用本地 Transaction]
    C -->|否| E{需要长等待、恢复、补偿或复杂分支?}
    E -->|很少| F[普通服务编排或持久任务]
    E -->|是| G{主流程能否用少量独立事件表达?}
    G -->|能| H[考虑 Event-driven Choreography]
    G -->|难 或需要集中控制| I[Durable Workflow Orchestration]
```

不是所有「有两步」的流程都需要工作流引擎。如果只是更新用户头像，并异步缩放图片，可以用普通 DB 与队列。引擎每次 Activity 可能增加任务调度、网络往返和历史写入；每秒百万个简单操作都启动独立 Workflow 可能成本过高。是否使用工作流应基于失败成本、流程复杂度、延迟 SLO 和团队运维能力。

| 工具 | 一句话定位 | 例子 |
|---|---|---|
| Database Transaction | 在事务边界内一起提交或回滚 | 更新同库库存与订单 |
| Message Queue | 把待办任务交给有空的人 | 缩放图片、简单邮件发送 |
| Job Scheduler | 决定什么时候执行任务 | 每天凌晨跑报表 |
| Stream Processor | 连续处理数据流与聚合 | 每分钟广告点击统计 |
| Workflow Engine | 管理有状态业务过程的下一步、等待与恢复 | 支付、司机匹配、人工审批 |

它们不是互斥的。Workflow Engine 底层可能有队列和持久化定时器，Activity 内也可以使用数据库事务。Flink 与 Workflow Engine 都能恢复，但前者典型地处理高吞吐数据流与状态计算，后者典型地协调单个业务实例跨多个动作的生命周期。

## 23. 工程拓展：容量、监控和运维应该怎么回答？

### 23.1 先估算活跃工作流，而不只是 API QPS

假设每秒启动 100 个订单，每个订单平均持续 10 分钟。稳定条件下用 Little's Law（平均在途数量 ≈ 到达速率 × 平均停留时间）：

```text
100 workflows/sec × 600 sec = 60,000 in-flight workflows
```

如果每个订单平均执行 5 个 Activity（不含重试），平均约 500 次逻辑 Activity/sec。若每个 Activity 产生多个持久历史事件，还要估算 History 写入吞吐、存储、任务队列延迟。等待中的 60,000 个流程不等于要 60,000 个线程；真正运行的并发任务取决于 Activity 时长、负载与限制。

不要忘记外部服务才可能是最慢一段：支付提供商每秒只能处理 100 个请求时，把 Worker 加到 1,000 台也不能让支付吞吐无限提高。需要按下游容量限制并发、设置 Backpressure，避免重试风暴。

### 23.2 API 如何返回长流程状态？

```http
POST /orders
Idempotency-Key: order-create-123
```

如果仅确认订单被可靠接收，返回 HTTP 202 或符合业务语义的创建响应，告诉客户端订单 ID 和状态查询路径。不要把「已接收」误当成「已发货」。

```json
{
  "order_id": "123",
  "status": "PENDING",
  "status_url": "/orders/123"
}
```

客户端之后通过 GET 查询、SSE/推送等获得进度。创建订单与启动 Workflow 的可靠衔接需要明确边界，例如使用稳定 Workflow ID 并在确认接收前持久化启动，或采用 Outbox 异步启动并追踪。

### 23.3 监控最重要的是什么？

| 指标 | 为什么重要 |
|---|---|
| Workflow 完成率 / 每种终态数量 | 区分正常完成、业务失败与异常 |
| In-flight 数量 / Age / Stuck workflow | 找出卡住的业务流程 |
| Task Queue backlog / schedule-to-start latency | 判断 Worker 是否不足 |
| Activity 超时率、重试率 | 发现外部依赖故障或容量压力 |
| Compensation backlog / pending refunds | 找出长期没有补救的用户影响 |
| UNKNOWN / Manual Review 数量 | 发现结果无法确认的操作 |
| History size / replay latency | 识别长流程历史增长 |
| Workflow Version 分布 | 安全发布和淘汰旧版本 |

大白话：不要只监控餐厅有没有开门（服务存活），还要监控有没有订单一直没有出菜（业务进度），以及有没有顾客已经付款却一直没收到退款（业务不变量）。

---

# 第九部分：面试回答、记忆心法与自测

## 24. 30 秒英文面试回答

> This process spans multiple independently committed services and may wait for external events, so I would model it as a saga. For a simple event-driven flow, choreography is sufficient, but for complex branching, compensation and long waits, I would use a durable workflow engine such as Temporal. The workflow history survives worker crashes and enables deterministic replay. External calls live in activities, and those activities and compensations must be idempotent or explicitly reconcile ambiguous outcomes before retrying.

中文：跨服务的小事务无法直接回滚为一个大事务，所以用 Saga。简单独立服务可以事件接力，复杂长流程用持久化编排。引擎记住进度，恢复时重放决策；外部动作可能重试，因此需要业务幂等与对账。

## 25. 3 分钟白板回答顺序

1. 画正常业务步骤，定义成功、取消、人工处理等终态。
2. 逐个找失败边界：Worker crash、外部超时、长等待、部分成功。
3. 判断能否用本地事务；跨服务且需补偿时使用 Saga。
4. 选 Choreography 或 Orchestration，并说明理由。
5. 说明持久化进度、任务分发、回调定位、恢复模型。
6. 说明 Activity 幂等、未知结果、补偿和人工对账。
7. 补充版本、历史大小、容量与监控；不要一开始就画大型平台。

## 26. 高频追问速记

| Interviewer 问题 | 关键回答 |
|---|---|
| Why not just call APIs in order? | 机器重启丢进度，回调可能落在别的实例，外部副作用不会自动回滚。 |
| Why not store state in a DB? | 可以，但仍要处理调度、锁/租约、重试、超时、补偿和回调。 |
| Why not a distributed transaction? | 长时间锁、外部系统不参加协议、故障可能阻塞。 |
| Choreography or orchestration? | 独立事件反应 vs 显式复杂流程；按治理和业务复杂度选择。 |
| What if the coordinator crashes? | Durable progress + recovery; unknown steps require idempotency or reconciliation. |
| Why does Temporal replay from the beginning? | 重建确定性决策与局部状态，用历史结果代替已确认 Activity。 |
| Can Temporal charge twice? | Activity 未确认完成时可能重试；依赖稳定业务 key 和下游幂等。 |
| How to wait for human approval? | Durable timer + signal, no dedicated sleeping thread. |
| How to update 10K in-flight workflows? | Version routing, deterministic patching, explicit migration for mandatory changes. |
| What about huge history? | Small immutable payload references; Continue-as-New at safe boundaries. |
| What if refund fails? | Persist pending compensation, retry safely, reconcile, manual review. |
| What if an external API times out? | Timeout is unknown; query authoritative outcome or retry with same supported key. |
| How to scale? | Separate worker pools, task queues, downstream concurrency limits, history capacity. |
| Do we need a workflow for resizing an image? | Usually no; durable queue + idempotent worker is simpler. |

## 27. 可以迁移到任何分布式系统的心法

| 口诀 | 对应的工程直觉 |
|---|---|
| **先记账，再交接** | 状态/事件必须能在进程崩溃后恢复 |
| **记住不等于会做** | DB 持久化与 Scheduler/Worker 调度是两件事 |
| **事实已发生，补偿不能抹历史** | Saga 是新的业务操作，不是普通 ROLLBACK |
| **逻辑集中不等于单机集中** | Coordinator 可以高可用、横向扩展 |
| **超时是未知，不是失败** | 第三方调用需要权威查询、幂等重试、对账 |
| **重复送达不等于重复入账** | Delivery / attempt / business effect 分开设计 |
| **脑子重放，双手幂等** | Workflow deterministic；Activity idempotent |
| **等待是状态，不是睡眠** | 持久 Timer + Signal，释放 Worker |
| **推倒未来计划，不改写过去历史** | Workflow Versioning 与兼容 Replay |
| **带摘要继续，不拖整本日记** | Continue-as-New 与小型 History Payload |
| **补偿也是正常业务** | Compensation 有失败、重试、审计与人工兜底 |
| **先保业务不变量，再保流程顺序** | Saga 不能取代库存、司机等共享资源的并发控制 |
| **能用一张表就别先搭一套引擎** | 避免过度设计，按风险和复杂度选工具 |

## 28. 自测（先想答案，再看提示）

### Q1. 为什么把 order.status 写入 Redis 或 PostgreSQL 还不够？

答案：持久记录只能让新进程知道状态，不能自动派发任务、判断超时、认领工作、路由回调或补偿。Redis 还需要考虑自身的持久化和故障恢复能力。

### Q2. 用户的退款请求超时，是否可以改用一个新 UUID 再退款？

答案：不行，应该保留原逻辑操作 key，使用提供商幂等语义查询或重试。超时不是失败证明。

### Q3. 订单成功发货但确认邮件失败，是否应立刻退款？

答案：通常不应。通知失败与履约失败是不同业务问题，邮件可独立重试或人工处理。

### Q4. Kafka 先处理事件再提交 Offset，中间宕机怎么办？

答案：恢复可能再收到同一事件，用稳定的业务 key、事务性处理或下游幂等避免重复生效。

### Q5. 为什么 Workflow Worker 重放代码时不会重新调用已成功的支付 Activity？

答案：引擎通过 History 匹配已经记录完成的 Activity，并提供原结果来重建决策。如果成功结果没记入 History，则存在重试灰色窗口，仍需幂等。

### Q6. 为什么不能把所有外部 API 都直接写进 Workflow 函数？

答案：网络调用和外部数据可能变化，破坏确定性；外部副作用在 Replay 时还可能重复产生。把它们放进 Activity。

### Q7. Workflow 需要等 30 天，部署多少 Worker？

答案：等待中的 Workflow 不需要各占一个线程；按真正活跃的 Workflow Task 和 Activity 吞吐量、执行时长、下游限制及引擎存储容量扩容。

### Q8. Continue-as-New 是否等于重新扣款一次？

答案：不等于。将当前业务状态传入新 Run，从逻辑进度继续。若错误地把新 Run 设计为从业务第一步开始，仍会造成重复风险。

### Q9. 如果增加新审批步骤，所有旧 Workflow 是否自动走新分支？

答案：不一定。已经越过插入点的历史必须兼容；强制旧流程补审需要显式业务迁移。

### Q10. 为什么 Saga 不能防止两个顾客抢到最后一双鞋？

答案：Saga 管理的是一笔订单的步骤与补偿。不同订单之间共享库存的业务不变量必须由库存服务的事务、条件更新或其他并发控制保证。

### Q11. 用户重复点击「创建订单」会怎样？

答案：API 创建本身也需要稳定幂等 key 和原子唯一约束，不能只让已经创建的 Workflow 内部步骤幂等。

### Q12. Event Sourcing 与 Choreography 是不是同一个概念？

答案：前者把事件作为权威状态来源，后者用事件协调各服务，二者可以组合但不必绑定。

---

## 29. 最后一张图：串起全章

```mermaid
flowchart TD
    A[复杂业务跨多个独立服务] --> B{部分成功后失败?}
    B --> C[Saga 正向步骤与业务补偿]
    C --> D{如何协调?}
    D -->|各服务独立事件接力| E[Choreography]
    D -->|显式流程控制| F[Orchestration]
    E --> G[Durable Event Log + Idempotent Consumers]
    F --> H[Durable Workflow Engine]
    H --> I[History + Task Queues + Workers]
    I --> J[Deterministic Replay]
    I --> K[Durable Wait + Signal]
    I --> L[Versioning + Continue-as-New]
    G --> M[At-least-once Attempts]
    J --> M
    M --> N[Idempotency + Reconciliation]
    N --> O[可恢复、可审计、可收敛的业务流程]
```

如果只记四句话：**Saga 管业务补偿，Coordinator 管下一步，Durable Engine 管进度恢复，Idempotency 管重复副作用。** 不要试图用其中一项代替其他三项。

