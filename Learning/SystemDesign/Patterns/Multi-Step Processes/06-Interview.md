# 06 · 面试速记与口述练习

[← 等待与升级](05-Long-Running.md) · [导读](README.md)

## 一分钟复习

**做到哪？谁来接？重复了呢？做不成呢？一直等呢？**

| 面试官在问什么 | 你先答什么 | 关键词 |
|---|---|---|
| 做到哪？ | 保存最后确认的步骤和凭据，区分已成功和未确认 | Durable Progress |
| 谁来接？ | 简单任务靠队列，复杂流程由协调者决定下一步 | Queue / Orchestration |
| 重复了呢？ | 同一操作沿用同一编号，在真正生效的地方去重 | Idempotency Key |
| 做不成呢？ | 短暂故障有限重试，明确走不通就补偿，结果未知先核对 | Retry / Compensation / Reconciliation |
| 一直等呢？ | 记录等什么、等多久、超时后怎么办 | Signal / Durable Timer |

**三个词别混**。Relay 只负责把待发消息送出去。Orchestrator 负责选择接下来的动作。Activity Worker 负责动手执行。一个订单系统里可以同时有这三种角色。

## 选方案时先问业务

```mermaid
flowchart TD
    A{"要保护的改动能在同一数据库提交吗？"}
    A -->|能，且没有后续外部动作| L["本地事务"]
    A -->|不能或还有外部动作| B{"只是一个独立后台任务吗？"}
    B -->|是| Q["Queue 与幂等 Worker"]
    B -->|否| C{"依赖少，各服务能独立反应吗？"}
    C -->|能| D["事件协作 Choreography"]
    C -->|分支多，要等人或统一追踪| E["集中编排 Orchestration"]
    D -.-> F["有已提交动作需要补救时，设计 Saga"]
    E -.-> F
```

面试官说“要么全部成功，要么都不做”。先问能不能让用户短暂看到 `PENDING`。如果连中间状态都不能暴露，Saga 单独提供不了严格原子性。优先考虑能否把关键数据放到同一事务边界，或评估所有参与方是否支持合适的原子提交协议。

| 场景 | 起步方案 | 什么时候再升级？ |
|---|---|---|
| 修改昵称、查询订单、普通 CRUD | 单次请求，必要时本地事务 | 出现持久的跨服务依赖才重新判断 |
| 单独压缩图片、发送一封邮件 | 消息队列与 Worker | 如果业务写入必须可靠触发任务，可配 Outbox |
| 订单完成后，积分、统计、通知各自订阅 | 事件协作 | 若积分影响退款、审核又阻塞发货，评估集中编排 |
| 支付、库存、物流，失败要退款 | Saga，可用工作流编排 | 需要明确补偿、重试、查账和告警 |
| 叫车等人接单、合同等签字 | 工作流、信号和定时器 | 说明迟到回复、超时和取消的竞争 |
| 高频且延迟预算极低的简单请求 | 尽量缩短同步路径 | 可把非关键步骤异步化，避免每次都支付调度和历史写入的开销 |

**为什么不每道题都上工作流？** 一次 Activity 往往涉及排队、网络往返和历史写入。一个只需发一次通知的任务，可能调度比干活还贵。反过来，当你开始自己写卡单扫描、定时器、恢复、补偿和审批迁移，引擎就值得考虑。

## 同一条订单，代码和状态机如何表达？

代码式（Code-first）用函数、循环和条件表达业务。声明式（Declarative）把步骤、跳转条件、异常出口写成状态机（State Machine）。下面这张图可以当成一份简化的状态机来读。

```mermaid
flowchart TD
    A["Task · 提交支付"] --> B{"Choice · 支付结果"}
    B -->|确认成功| C["Task · 预留库存"]
    B -->|明确拒绝| D["结束本次支付"]
    B -->|尚未确定| E["等待回调或主动查账"]
    A -.->|Catch · 请求异常| E
    E -->|已查清| B
    E -->|超过核对期限| F["人工核对"]
    C -->|留货成功| G["安排发货"]
    C -->|确认缺货| H["发起退款并跟踪结果"]
```

`Task` 表示执行动作，`Next` 指向下一站，`Choice` 看返回值选路，`Retry` 定义重试条件，`Catch` 处理运行异常。**银行正常返回“拒绝”走 Choice，调用超时走异常路径。** 两条路的处理方式不同。

状态机可以绕回去。DAG（Directed Acyclic Graph，有向无环图）要求不能沿箭头绕回原点，适合表达“先抽取数据，再转换，最后加载”这类依赖。不要把所有状态机都叫 DAG。

| 方案 | 如何写、怎么恢复 | 面试时值得说的取舍 |
|---|---|---|
| Temporal | Workflow 代码结合历史重放，Activity 负责外部操作 | 循环、动态分支好表达。要理解确定性、版本和历史增长。可自建或用托管服务 |
| AWS Step Functions | 服务端保存状态机的执行进度，从记录的状态继续 | 流程图直观，减少集群运维。可用 CDK 生成定义，复杂逻辑仍得映射到状态模型 |
| Azure Durable Functions | 用编排函数描述流程，通过历史重放恢复状态 | 已在 Azure 上运行时可考虑，同样要区分确定性决策和外部动作 |
| Google Cloud Workflows | 用声明式步骤编排云服务 | 适合已有云服务集成，先确认流程限制与错误处理方式 |
| Apache Airflow | 用 Python 描述 DAG，调度批处理任务 | 适合定时 ETL。遇到大量逐用户的互动等待，优先评估支持信号的流程引擎 |

代码式和声明式讲的是**流程怎么表达**，自建和托管讲的是**谁来运维**。两件事可以分别选。其他实现还包括 DBOS、Hatchet 和 Conductor，面试先把一种方案的恢复原理讲透。

**限额题怎么答？** 以 Step Functions Standard 为例，按单次执行最长 1 年、单个状态输入或输出上限 256 KiB 这组约束做练习。要处理 5 MB 的合同、还要跟踪两年怎么办？文件留在对象存储，流程只带版本化引用。按业务周期分段交接到新执行，用稳定业务 ID 串联历史。不要把这组限制套给所有产品或模式。

## 五个追问，先遮住答案试讲

<details>
<summary>1．已扣款、已留货，发货前进程崩了。接手时能直接发货吗？</summary>

先查工作流历史，确认扣款和留货的凭据。如果发货尚未安排，继续发货。如果已经请求过物流，回执未知，就按原运单请求号查证或幂等重试。看不到成功记录，无法证明包裹没寄出。

**English** — “I distinguish an unscheduled step from an attempt with an unknown outcome.”

</details>

<details>
<summary>2．有一万笔审批在跑，新加的合规检查怎么上线？</summary>

先明确新规覆盖哪些申请。仅对新单生效就让旧单跑完旧版本。在途申请也要改，就区分还没走到检查点的和已经走过的。前者用兼容分支，后者可能要暂停、补查和迁移。用旧历史测试重放，确保不会重复放款。

**English** — “Versioning protects existing runs. A mandatory change may also require migrating or backfilling in-flight cases.”

</details>

<details>
<summary>3．用户每天产生大量事件，跑半年历史会怎样？</summary>

区分单条数据太大与事件条数太多。前者传带版本的引用，后者通过 Continue-as-New 交接游标、必要状态和未决任务。监控历史大小与恢复耗时。

**English** — “I bound payload size and history length separately.”

</details>

<details>
<summary>4．用户五天后才签字，是否要开一条线程等五天？</summary>

工作流记录等待条件和持久化计时器，Worker 可以处理别的任务。签约平台回调后，入口验证消息并按 Workflow ID 发信号。超时和签名撞在一起时，按权威状态裁决，避免既取消又签成。

**English** — “The workflow waits durably without dedicating a worker thread to each pending signature.”

</details>

<details>
<summary>5．能保证退款只执行一次吗？</summary>

先区分尝试次数与退款效果。支付方可能退款成功但回执丢了。重试沿用同一退款键，并保存原交易号。确认完成就复用结果，不确定就查账。若外部服务无法去重也无法查询，就不能承诺严格的一次效果。

**English** — “Attempts can repeat. A single external effect depends on idempotency or reconciliation at the provider boundary.”

</details>

## 迁移练习 · 换成 AI Agent 还能用吗？

一个 Agent 读取工单，生成处理建议，等工程师批准，最后把回复发给客户。你想让它在审批期间重启也能继续。

1. 模型同一问题可能给出不同回答。把推理放进 Activity，保存建议的版本化引用，重放时复用该版本。
2. Workflow 记录等待审批的状态。Signal 要带工单号和草稿版本。工程师批准的是第 3 版，第 4 版不能沿用旧批准。
3. 发送回复使用稳定的操作编号。发送成功但回执丢了，先核对发送记录。误发后通常只能发更正说明，这也是业务补偿的边界。

## 面试前最后读一遍

> “For a single background task, I’d start with a queue and an idempotent worker. Here, payment, inventory, and shipping can fail independently, and the warehouse may take hours. I’d use a durable workflow to track progress. If inventory is unavailable after a confirmed charge, I’d issue an idempotent refund. If the charge times out, I’d reconcile it before deciding what to do next. The trade-off is extra scheduling and history writes.”

把这段话换成自己的例子时，保留顺序就够了。**先说简单方案哪里不够，再说进度存在哪、失败怎么救、重复怎么挡，最后说付出了什么代价。**
