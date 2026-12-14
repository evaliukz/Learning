# 01 Chat、SSE 与 Agent Loop

## 1. 数据模型：先找系统需要记住的东西

一位秘书需要知道：谁是老板？老板说过什么？有哪些工作没做完？以前学到的偏好是什么？对应四个 Core Entities。

| Entity | 建议字段（教学示例） | 用途 |
|---|---|---|
| User | user_id, connected_accounts | 识别用户及绑定的账号 |
| Message | message_id, user_id, task_id, role, content, created_at | 保存用户与助手消息 |
| Task | task_id, user_id, goal, status, summary | 跟踪一个独立目标 |
| Memory | user_id, content, version, source | 保存跨任务的信息 |

工程拓展：另外保存 ToolCall、ToolResult、Approval 等结构化实体。不要把密码或 refresh token 存进消息正文。连接账号表只存 credential reference。

```mermaid
erDiagram
  USER ||--o{ TASK : owns
  USER ||--o{ MESSAGE : sends
  USER ||--o{ MEMORY : owns
  TASK ||--o{ MESSAGE : relates
  TASK ||--o{ TOOL_CALL : requests
  TOOL_CALL ||--o| TOOL_RESULT : records
  TASK ||--o{ APPROVAL : requires
```

为什么 Message 与 Task 分开？同一个聊天可以同时安排旅行、晚餐和购物。一个 Task 可能包含十条 Message 和二十次 Tool Call。关闭聊天页面也不代表取消这些任务。

## 2. API：接单和交付分开

本题简化为每人一个可见聊天，不要求用户管理 Task ID。服务内部仍然需要 Task ID。

```http
POST /messages
Content-Type: application/json

{"text":"Find a vegetarian restaurant for Friday."}
```

```http
HTTP/1.1 202 Accepted
```

```http
GET /messages
Accept: text/event-stream
```

POST 负责提交请求，SSE（Server-Sent Events）负责推送响应。两个请求都通过已认证会话识别用户，服务端不相信客户端随意提供的 user_id。

202 的意思是“已接收，尚未完成”。想象你交衣服去干洗，拿到取衣单并不代表衣服已经洗好。即使请求只是普通聊天，也可以使用同一个异步接口。

```mermaid
flowchart LR
  C[Client] -->|POST message| H[Chat Service]
  H -->|SSE updates| C
  H -->|Instructions and history| M[Model API]
  M -->|Streaming response| H
  H <-->|Load and save conversation| D[(Postgres)]
```

## 3. SSE 为什么比一次性返回更自然？

假设模型要写 600 字，写完需要 15 秒。普通请求让你空等 15 秒。Streaming 可以在第一段生成后就显示，然后继续追加。它改善 perceived latency，不必然减少模型全部生成所需的时间。

| 指标 | 含义 |
|---|---|
| TTFT (Time To First Token) | 从请求到第一个模型 token 的时间 |
| Time To First Useful Update | 用户首次看到真正有用的进展 |
| End-to-End Latency | 从提交到任务完成的时间 |

对于查餐厅这种任务，第一条“正在查看日历”不等于已经查到可用时间。进度必须反映真实状态，不能靠虚构消息让 TTFT 好看。

```mermaid
sequenceDiagram
  participant C as Client
  participant H as Chat Service
  participant D as Postgres
  participant M as Model API
  C->>H: GET /messages (SSE)
  C->>H: POST /messages
  H->>D: Save user message
  H-->>C: HTTP 202 for POST
  H->>D: Load recent messages
  H->>M: Instructions and history
  loop Streaming model events
    M-->>H: Text delta
    H-->>C: SSE text event
  end
  H->>D: Save final assistant message
  H-->>C: Completion event
```

SSE 是单向 Server → Client；用户发新消息仍用 POST。WebSocket 是双向通信。没有高频双向实时交互的需求，不必先上 WebSocket。

### 工程拓展：断线重连与持久化

假设手机进入电梯，SSE 断了。后台任务和用户网络是不同生命周期。给事件分配递增 sequence，持久化重要进度和最终结果；重连带 Last-Event-ID 或显式 cursor。服务端从 cursor 后补发。单纯重连不等于自动保存之前的内容。可用持久日志加通知机制；不必逐 token 同步写数据库，可合并小片段，最终消息可靠提交。用客户端去重避免重复展示。

```text
id: 31
event: progress
data: {"task_id":"t1","message":"Calendar checked"}

id: 32
event: approval_required
data: {"task_id":"t1","approval_id":"a1"}
```

事件中的 task_id 用来区分任务卡片，不意味着用户必须自己管理任务 ID。跨设备同步同样依赖服务器的消息/事件记录，而非某个浏览器内存。

## 4. 为什么 Chatbot 不等于 Agent？

普通聊天只需要 Model API；Agent 还需要工具。模型训练数据不是实时的日历，也没有你的账户权限。

想象聪明的秘书被关在一间空办公室，知道很多餐厅名字，却没有电话。Tools 就是给她提供打电话、查档案、打开网页的能力。

工具定义（Tool Definition）描述名字、作用和参数。它不是代码本身。

```json
{
  "name": "get_calendar_events",
  "description": "Read events from the authorized user's calendar in a time window",
  "parameters": {
    "type": "object",
    "properties": {
      "start_time": {"type": "string"},
      "end_time": {"type": "string"}
    },
    "required": ["start_time", "end_time"],
    "additionalProperties": false
  }
}
```

模型可以返回一个结构化请求（下面是教学用统一协议，不是某一家 SDK 的固定格式）。

```json
{
  "status": "continue",
  "tool_calls": [
    {"id":"call_1","name":"get_calendar_events","arguments":{"start_time":"2027-01-08T17:00:00-08:00","end_time":"2027-01-08T23:00:00-08:00"}}
  ]
}
```

Harness（本题由 Chat Service 承担）验证参数、解析已认证账户、检查权限，再执行代码。返回结果要与 call ID 对应。

```json
{"tool_call_id":"call_1","result":{"busy":[{"start":"18:00","end":"19:00"}],"timezone":"America/Los_Angeles"}}
```

模型再次看到上下文，才能知道 19:00 以后可考虑预订。一次任务是多个模型调用和工具调用，不是单次模型请求。

```mermaid
flowchart TD
  C[Client] --> H[Chat Service / Harness]
  H <--> M[Model API]
  H <--> D[(Postgres: messages and tool results)]
  H --> T[Connector and browser tools]
  T --> A[Calendar]
  T --> G[Mail]
  T --> W[Restaurant site]
  T -->|Tool results| H
  H -->|SSE progress and answer| C
```

## 5. 一次晚餐任务的完整推演

| 步骤 | 模型知道什么 | 接下来做什么 |
|---|---|---|
| 1 | 用户说找周五晚餐 | 需要日期、城市和人数；不明确则问 |
| 2 | 日期明确，用户已授权日历 | 查询可用时间 |
| 3 | 19:00 之后有空 | 搜索符合饮食偏好、时间的餐厅 |
| 4 | 第一家满座，第二家有空 | 报告具体选项；不要凭空声称已预订 |
| 5 | 用户只要求找位置 | done，无需订桌 |
| 6 | 用户进一步要求预订 | 提交确切预订提议给权限系统 |
| 7 | 用户批准，条件未变 | 受信任执行器尝试预订 |
| 8 | 收到可靠的确认编号 | 保存结果，完成任务 |

如果家人的日历没有共享权限，只能使用已获授权的 free/busy 信息，或询问用户。用户本人同意不意味着另一人的私人账户也自动开放。

### 停止条件非常重要

```mermaid
flowchart TD
  A[Build context] --> B[Call model]
  B --> C{Outcome}
  C -->|continue| D[Validate tool proposal]
  D --> E{Allowed and within budget?}
  E -->|Yes| F[Execute and persist result]
  F --> A
  E -->|Needs approval| G[Persist and pause]
  E -->|Denied or limit| H[Report limitation]
  C -->|needs_input| G
  C -->|done| I[Persist and respond]
  G -->|Authenticated reply| A
```

`continue`、`done`、`needs_input` 是 harness 的控制协议。实际任务状态另由服务器维护。模型说 done 不代表动作成功；必须依据外部确认和任务状态。

教学伪代码：

```python
def run_task(task):
    while task.within_limits():
        result = model_call(build_context(task))
        save_model_result(task, result)
        if result.status == "needs_input":
            return pause(task, reason="clarification")
        if result.status == "done":
            return finalize_if_consistent(task, result)
        for call in result.tool_calls:
            decision = trusted_policy_check(task, call)
            if decision.needs_approval:
                return pause_for_approval(task, call)
            if not decision.allowed:
                save_tool_error(task, call, "denied")
                continue
            save_action_intent(task, call)
            outcome = execute_or_reconcile(task, call)
            save_tool_result(task, call, outcome)
    return mark_incomplete(task)
```

实际实现还需处理多工具调用部分完成、并发状态变更、流式参数解析和超时，后续章节展开。不要在模型还在流式生成 JSON 时就执行不完整参数。

## 6. Connector 与 Browser 的区别

Connector 通过结构化 API 读写应用。例如 calendar.list_events。Browser 像人一样看页面、点击、输入、滚动，适用于没有合适 API 的网站。每次操作后返回更新的视图（截图或 DOM/Accessibility Tree）。

| | Connector | Browser |
|---|---|---|
| 好处 | 参数清晰，易授权、测试 | 覆盖更多网站 |
| 局限 | 受 API 和 scopes 限制 | 页面变化、状态不确定、动作识别困难 |
| 风险 | 权限过大、错误参数 | 网页注入、Cookie、表单副作用 |
| 选择 | 优先可靠的结构化接口 | 必要时使用受控浏览器 |

不要把 Browser 当作一种能绕过审批的万能工具。它需要与 Connector 同样的权限边界。

## 7. 面试表达

> I'll use POST for incoming messages and SSE for asynchronous responses and progress. The internal task state remains independent of the client connection.

> The model proposes tool calls; the harness validates, executes, and persists them. Each tool result becomes context for the next model call.

> I'll stop the loop when the task completes, requires clarification or approval, or reaches its execution limits.

心法：**接单不等于完成；模型开口不等于工具已经运行；线路断开不等于后台任务取消。**
