# 01 | 面试开场：Requirements、Entities、API

## 1. 什么是需求？先问目标，而不是技术

题目：Design a personal assistant that helps users get things done.

不要马上问用哪个模型、多少台 GPU。先想：用户到底想让助手做什么？像聘请秘书，先明确工作职责，再决定给他什么电脑。

### 三种功能层次

| 层次 | 例子 | 技术问题 |
|---|---|---|
| Personal retrieval | 查询我的日历、邮件、文档 | 用户身份、访问权限、数据新鲜度 |
| Shared knowledge retrieval | 查公司政策、网页、技术文档 | 检索质量、来源、版本 |
| Action | 订餐、发邮件、退款、提交 PR | 审批、权限、审计、恢复、幂等 |

Read-only 与 Write-capable 的区别非常重要。查询有没有空位和真的订下一张桌子，不是同一件事。

**英文开场（直接背）：**

> Before jumping into the architecture, I'd like to clarify the scope. Is the agent expected to answer questions only, or can it take actions on behalf of the user?

> What are the top two or three user flows we should support?

> Which actions require explicit user approval, and what should happen if the agent cannot proceed?

## 2. Functional Requirements（FR）

写成 `Users should be able to ...`，把能力表达清楚。

贯穿案例：个人助手帮你安排晚餐。

- Users should be able to chat with the assistant.
- Users should be able to ask it to use connected apps and a browser to answer questions or complete tasks.
- The assistant should remember relevant preferences across conversations.

业务边界：需要批准才能真正订餐，日期不明确需要追问。连接的日历服务负责日历事实，餐厅系统负责真实预订结果。

不在本轮范围（Below the line）：Voice、Personality customization、Scheduled tasks。不是说它们不重要，而是本题优先保证最核心流程。

| FR（要做什么） | NFR（做得怎么样） |
|---|---|
| 对话 | 几秒内开始响应 |
| 查日历与订餐 | 不使用其他用户账号；批准后才能订 |
| 记住饮食偏好 | 不用过时或不相关的记忆 |
| 本轮不设计语音或定时任务 | 本轮不优先设计百万用户及区域级故障切换 |

上面的 below-the-line 是个人助理练习中的优先级示例，不是任何 Agent 都能忽略规模或成本。

## 3. Non-functional Requirements（NFR）

普通系统常说 availability、latency、scalability。Agent 还必须问：**它做对了吗？做错了会有什么后果？花了多少钱？**

| NFR | 初级描述 | 更可验证的描述（假设） |
|---|---|---|
| Quality | 准确 | 给出的餐厅符合日期、预算和偏好；需要时主动澄清 |
| Safety | 安全 | 未经授权不得提交预订；每次动作有 audit record |
| Latency | 快 | P95 首次有效响应 2s 内，长任务持续反馈进度 |
| Cost | 便宜 | 平均每个任务模型费用小于 $0.05 |
| Reliability | 不丢任务 | 接收成功的任务可恢复，已确认成功的动作不重复执行 |

这些数字只是与面试官商定的示例。不是固定行业 SLA。P95 指 95% 的样本不超过该时延；如果 100 个请求按时间排序，第 95 个附近的值就是直观的 P95。

### 为什么要问时间预算？

假设你叫秘书查餐厅：如果你正站在门口，3 秒内就需要建议，秘书最多查一两处快速给你答复。如果你下周才要用结果，她可以花 10 分钟做完整对比。

| 交互模式 | 时间预算示例 | 设计选择 |
|---|---|---|
| Live Chat | 几秒内开始响应 | 快速检索、小模型或快速模型、SSE |
| Email Drafter | 数分钟 | 多来源验证、后台处理、草稿确认 |
| Incident Investigation | 数十秒到数分钟 | 并行查日志、分阶段报告、有限重试 |

**Question: What latency target should we design for?**

> How quickly should the user see the first meaningful response, and how long can the full task take? That will determine how many model and tool calls we can afford.

**Question: What matters more, quality or speed?**

> For a high-impact action, I'd prioritize correctness and authorization. For read-only requests, I'd optimize for interactive latency and allow the user to request a deeper investigation.

## 4. 数字估算什么时候做？（工程拓展）

不是每道 Agent 面试都需要详细计算存储容量，但至少问规模、模型调用预算以及第三方 API 限额。若规模是主要要求，再展开传统系统设计。

- How many active users or tasks per day should we support?
- How many model calls and tool calls do we expect per task?
- Do we have a per-task cost budget or provider rate limits?

例如每天 1M tasks，每个 task 3 次模型调用：一天 3M model calls，除以约 100K 秒，平均约 30 calls/sec；假设 5 倍高峰，约 150 calls/sec。这是请求数，不是 GPU 数；GPU sizing 要知道模型、tokens、batching、实测容量。如果使用外部 API，先检查 provider quota 和排队策略。

## 5. Core Entities：先列名词，不必一开始画完整 Schema

把一个业务想象成几本账：

| Entity | 大白话 | 要保存什么 |
|---|---|---|
| User | 谁的秘书 | user_id、tenant、账号关联 |
| Message | 聊天记录 | role、content、conversation_id、time |
| Task / Run | 一次委托 | goal、status、budget、state、版本 |
| Memory | 长期备忘录 | fact、provenance、freshness、scope |
| Action | 每一次拟执行动作的账单 | tool、args、approval、result、idempotency_key |

个人助理基本版可先写 User、Message、Task、Memory；Action 是支持执行和审计时值得明确补充的持久化记录。Conversation 可以先按每个用户一个会话简化，也可以拓展为多个会话。

```mermaid
erDiagram
    USER ||--o{ CONVERSATION : owns
    CONVERSATION ||--o{ MESSAGE : contains
    CONVERSATION ||--o{ TASK : starts
    TASK ||--o{ ACTION : proposes
    USER ||--o{ MEMORY : owns
    ACTION ||--o| APPROVAL : requires
```

### Message、Task、Action 有什么不同？

用户说「帮我周五订餐」是 Message。一整个找餐厅、查日历、等批准、下单的过程是 Task。真正调用 `book_table` 是 Action。后续用户说「确认」可能是新的 Message，但仍属于之前的 Task。

不要把全部状态塞进一条巨大的聊天文本：审批状态、外部交易 ID、重试次数需要结构化查询和可靠更新。

```json
{
  "task_id": "t123",
  "status": "WAITING_APPROVAL",
  "goal": "Book dinner Friday",
  "pending_action_id": "a42",
  "remaining_steps": 5,
  "model_version": "model-a",
  "prompt_version": "p3"
}
```

### Ownership：什么不是你系统的数据库？

日历事件由日历 provider 保存；餐厅的库存和预订由餐厅系统保存。你的 DB 只保存 Agent 状态、必要的引用和动作结果。不要顺着题目把整个 Google Calendar、Gmail、餐厅数据库再设计一遍。

> I'll persist the conversation, task state, and action audit records. Calendar events remain in the calendar provider, which we access through an authorized tool.

## 6. API：接单与输出分开

最小版可以只需：

```http
POST /messages
GET /messages
```

POST 接受消息并返回 `202 Accepted`，GET 建立 SSE（Server-Sent Events）连接，输出文字、进度、澄清和审批请求。这里假设单用户一个会话；真实产品可以用 conversation/run ID 区分。

### 202 不是 200 completed

你去洗衣店，前台收下衣服给你取衣单，不代表衣服洗好了。对 Agent 也是如此。任务可能需要多次模型调用甚至等待人工批准，所以先返回已接受状态。

```json
{
  "message_id": "m123",
  "task_id": "t123",
  "status": "accepted"
}
```

客户端通过 SSE 收到事件：

```text
id: 101
event: progress
data: {"task_id":"t123","text":"Checking your calendar"}

id: 102
event: approval_required
data: {"action_id":"a42","summary":"Book 2 seats at 7pm"}
```

用户批准可以使用 POST /messages（结构化关联 action_id），或专门的 `POST /actions/{id}/approval`（工程拓展）。

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Chat API
    participant D as DB
    participant W as Agent Worker
    C->>A: POST message
    A->>D: Persist message and task
    A-->>C: 202 Accepted + task ID
    C->>A: GET SSE stream
    W->>D: Claim task
    W-->>A: Persist progress event
    A-->>C: SSE progress
    W-->>A: Approval required
    A-->>C: SSE approval request
    C->>A: POST approval for action ID
    A->>D: Validate and persist approval
```

生产拓展：持久化接单与调度意图（例如 Transactional Outbox），避免 API 已返回成功却没有任何 worker 发现任务；SSE 重连用 cursor 和持久化事件补发，不是只依靠内存。第04章讲恢复边界。

### 身份为什么不能相信 Request Body？

假如请求体中有 `user_id: alice`，恶意用户可以把它改成 `bob`。服务端应该从已经验证的 session/JWT 中获取 user_id，再检查 task 和 connected account 的 ownership。模型输出中的 user_id 同样不能作为授权来源。

**英文回答：**

> I'll derive user identity from the authenticated session, not from a user-supplied ID. Every task, memory lookup, and tool execution is scoped to that identity.

## 7. 开场模拟（大声朗读）

Interviewer: Design a personal assistant.

Candidate: Before jumping into the design, I'd like to clarify three things: what users want to accomplish, what actions the assistant can take, and how quickly it needs to respond.

Interviewer: It should chat, access calendar and browser, and remember preferences. Bookings require approval.

Candidate: Great. I'll prioritize conversation, tool-assisted tasks, and cross-conversation memory. For non-functional requirements, I'll focus on isolation, accurate task completion, fast initial responses, and safe recovery. Can we leave voice and scheduled tasks out of scope?

Interviewer: Yes.

Candidate: I'll assume a model API is available. The core entities are users, messages, tasks, and memories, plus action records for auditing. I'll keep the API simple: a POST to submit a message and an SSE stream for text, progress, and approval requests.

## 8. 心法与自测

- 先问「答」还是「做」；会做事就必须问审批。
- NFR 写数字和结果，不只写漂亮形容词。
- 名词定账本，动词定 API；外部系统的事实不要自己重复造。
- 接单与完成分开，身份从认证来，权限在执行前再验。

自测：为什么 memory 不是 message？为什么用户给出的身份不能直接使用？为什么 202 后仍需要持久化调度？答案分别是长期事实与对话记录职责不同、身份必须由可信认证绑定、否则 API 崩溃时可能丢掉已接受的任务。
