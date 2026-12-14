# 03 Multi-task Routing：一个聊天，多个任务

## 1. 为什么一个 Chat 不等于一个 Task？

你给秘书同时交代两件事：“帮我订周五晚餐”“帮我找下个月机票”。几分钟后你说：“改成周六吧。”

人类看到的是同一条聊天记录；系统需要知道“改成周六”属于哪个任务。否则可能把晚餐改成周六，也可能把机票改错。

想象秘书桌上有两个档案袋：Dinner 和 Flight。她先根据你的话找到正确档案袋，再读取里面的详细内容，而不是每次把两个档案袋混成一堆。

| | Conversation | Task |
|---|---|---|
| 用户视角 | 连续对话 | 想完成的一件事 |
| 数据 | 消息流 | goal、status、tool results、approval、summary |
| 生命周期 | 可以持续多年 | 有开始、暂停、结束 |
| 多任务 | 一个 conversation 可包含多个 task | 每个 task 有独立状态 |

## 2. Task Router：先找档案袋，再读全部资料

路由器只需要最近的对话、活跃和最近谈论任务的简短 summaries，以及当前消息。它不用读取每个任务的所有 tool results。

```mermaid
flowchart TD
  C[New user message] --> R[Task Router / decision model]
  S[Recent conversation and task summaries] --> R
  R -->|Existing dinner task ID| D[Load dinner history and tool results]
  R -->|Existing flight task ID| F[Load flight history and tool results]
  R -->|New task| N[Create new task]
  R -->|Unclear| Q[Ask clarification]
  D --> A[Agent Loop with selected task context]
  F --> A
  N --> A
  Q --> C
```

一个轻量模型或 Decision Model 输出受约束的选择：既有 Task ID、新任务、需澄清。它并不负责完成全部推理。先用简单便宜的决策，再用更强的模型完成任务。

```json
{"decision":"existing_task","task_id":"t_dinner"}
```

```json
{"decision":"needs_clarification","candidate_task_ids":["t_dinner","t_flight"]}
```

路由结果必须经过代码检查：只能选择当前用户实际有权访问的 task。一个模型凭空生成 `t_other_user` 不能导致越权加载。

### 路由示例

| 当前对话 | 用户新消息 | 正确决策 |
|---|---|---|
| 刚问意大利餐厅好不好 | Let's go with the Italian place. | dinner |
| 第一次提到机票 | Find flights to Boston. | new task |
| 刚在问航班出发日期 | Make it Saturday. | flight（语义清楚时） |
| 最近两个任务都提到周五 | Make it Saturday. | clarification |
| 用户明确说不订晚餐了 | Cancel dinner planning. | dinner 的取消操作 |

澄清不是系统失败，而是拒绝擅自猜测。保存 pending clarification 的候选 task IDs 和问题，这样用户只回答“dinner”时，路由器才能理解它指什么。

### 为什么不使用一整个聊天记录？

假设 Flight Task 有 20K tokens 的搜索结果，Dinner Task 有 10K。只问晚餐时加载全部 30K，浪费 20K，还可能把机票日期混进预订。Router 只看短摘要，选中任务后再加载详细上下文和 relevant memories。

注意 Summary 是目录，不是完整记录。路由摘要可以说“等待选择意大利餐厅”，执行订位却需要具体餐厅 ID、时间、价格、之前查询结果和最新状态。不能拿摘要代替事实。

## 3. Task State Machine（任务状态机）

想象取衣单上的状态：已接单、正在洗、等待客户确认、已完成。数据库要明确当前到底处于哪一步。

```mermaid
stateDiagram-v2
  [*] --> Queued
  Queued --> Running
  Running --> WaitingInput: ambiguous request
  Running --> WaitingApproval: proposed side effect
  WaitingInput --> Running: answer received
  WaitingApproval --> Running: valid approval
  WaitingApproval --> WaitingInput: parameters changed
  Running --> Reconciling: uncertain external outcome
  Reconciling --> Running: confirmed result
  Reconciling --> WaitingInput: unresolved
  Running --> Completed: goal achieved
  Running --> Incomplete: budget or failure
  Running --> CancelRequested: user cancels
  CancelRequested --> Reconciling: in-flight action
  CancelRequested --> Cancelled: no action pending
  WaitingInput --> Cancelled: cancel
  WaitingApproval --> Cancelled: cancel
  Completed --> [*]
  Incomplete --> [*]
  Cancelled --> [*]
```

这是一种教学状态机。真实系统可以区分 task-level 与 action-level 状态；例如任务被标记 CancelRequested 后仍需要恢复和对账，最终终止任务并报告已发生的副作用。

## 4. 用户切换话题不代表取消任务

如果你让秘书继续查机票，并不意味着她应该把晚餐搜索丢掉。可以允许两个 task 并行，或在资源不足时排队。切换 UI 当前任务和取消后台 task 是不同事件。

工程拓展：每个 task 可以有 mailbox（持久化事件收件箱）。用户发新消息后由 Router 写入对应 task 的 input event。正在运行的 Agent Loop 在安全边界读取更新。不同任务可以并行，但同一个 task 的状态更新需要有序或通过版本控制。

```mermaid
flowchart LR
  R[Router] --> I[(Task input events)]
  I --> W[Task runner]
  W --> D[(Task version and state)]
  W --> T[Next model or tool call]
  T --> W
```

## 5. Staff 级追问：批准后修改日期怎么办？

这是 Task State、Approval 和 Recovery 三者连接起来的地方。

时间线：

| 时间 | 发生什么 | 系统应该做什么 |
|---|---|---|
| 10:00 | 找到周五晚餐 | task version = 1 |
| 10:01 | 用户批准周五预订 | approval 绑定 version 1 和确切参数 |
| 10:02 | 用户说改周六 | 保存修改事件，version = 2 |
| 10:03 | 旧 worker 想发起周五预订 | 版本校验不通过，拒绝执行旧动作 |
| 10:04 | 找周六的新位置 | 查询最新 availability，重新批准 |

如果请求已经在 10:01:59 发出，就不能假定取消成功。外部服务可能已经预订周五。此时必须对账，告诉用户真实状态；如果要取消周五预订或改订周六，视具体政策和影响重新取得授权。

```mermaid
sequenceDiagram
  participant U as User
  participant R as Router
  participant D as Task DB
  participant W as Worker
  participant P as Trusted executor
  U->>R: Approve Friday
  R->>D: Record approval for version 1
  U->>R: Change to Saturday
  R->>D: Update task to version 2
  W->>P: Request old action, version 1
  P->>D: Recheck version and approval
  D-->>P: Current version 2
  P-->>W: Stale approval, do not execute
  W-->>U: Ask for approval of new reservation
```

这个图描述旧操作尚未开始的情况。若请求已经在途，进入 Reconciling，不可以用版本校验魔法撤回已经发送的外部操作。

### 工程拓展：解决多个 Worker 的竞争

对 task 运行者使用 lease 和 monotonic generation/fencing token；写入 checkpoint 时 CAS，保证只有当前 owner 可以更新持久状态。对于外部操作，内部 fencing 本身不能阻止已发出的请求，因此需要受信任执行器、持久 action identity、外部幂等或对账。

两个不同 task 也可能对同一账户或日历产生冲突，例如同时预订两个互相冲突的晚餐。不能把“task 隔离”误解成“业务资源不存在竞争”。必要时以资源为粒度做校验、预约或串行化，并在执行前重新检查可用性。

## 6. 英文面试表达

> I'd separate the visible conversation from the underlying tasks. Each task has its own goal, status, summary, and durable tool history.

> A lightweight router selects an existing task, creates a new one, or asks for clarification. Once we know which task to resume, we load its detailed context.

> Changing topics is not the same as cancelling a task. A change to the task invalidates approvals that no longer match the proposed action.

> If an external request is already in flight, I'd reconcile its outcome before retrying or taking a compensating action.

心法：**先找档案袋，再翻详细资料；切换话题不是取消；修改目标不等于撤回已发出的动作。**
