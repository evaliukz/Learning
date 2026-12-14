# 02 | High-Level Design：从聊天到真正会做事的 Agent

## 1. 白板画图的原则：按需求一层一层加

面试最容易犯的错误是刚听完题目，就画出 API Gateway、Kafka、Redis、Vector DB、Planner、Executor、十个微服务。面试官看不出来为什么需要它们。

想象盖房子：先盖一间能住的房间，再加厨房、卫生间；不要一开始画出整个小区。

本章按三个 FR 推进：Chat → Tools → Memory。每完成一步，用一个真实的请求走过图中的箭头。

## 2. 第一步：普通聊天系统（Chat）

```mermaid
flowchart LR
    C[Client] -->|POST message| S[Chat Service]
    S -->|Instructions and history| M[Model API]
    M -->|Stream output| S
    S <-->|Load and save conversation| D[(Postgres)]
    S -->|SSE text| C
```

### 一次用户请求的生命周期

用户说：「帮我安排周五晚餐。」

1. Client 将文字发给 Chat Service。
2. Service 验证身份，保存用户 Message。
3. Service 从 Postgres 取相关历史消息。
4. Service 拼装 Model Request：system instructions、history、current message。
5. Model API 逐步返回生成结果。
6. Service 通过 SSE 将文本发给客户端，并持久化最终消息。

此时助手只能根据已有上下文回答，无法真的知道日历的实时状态。

### 为什么不是 Client 直接调用模型？

就像银行客户不会直接拿到银行数据库的管理员密码。Server 可以统一管理模型凭据、用户身份、提示词版本、日志、预算与访问策略。客户端只接触产品 API。

### 为什么还需要数据库？模型不是记得聊天吗？

模型每次推理看到的是这次送进去的 context；服务端要持久化对话、任务、工具结果。部分模型服务提供会话管理功能，但你仍要明确状态的责任归属、恢复边界和访问控制。

**英文边画边讲：**

> I'll first support basic chat. The chat service loads the conversation history, constructs the model request, streams the response back, and persists the messages for the next turn.

## 3. 第二步：让助手使用工具（Tools）

用户说：「帮我找一个周五晚上有空、适合素食的餐厅。」

模型不知道你的真实日历，也没有餐厅最新空位。它需要工具，而不是自己猜答案。

```mermaid
flowchart TD
    C[Client] <-->|Message and SSE| H[Chat Service - Agent Harness]
    H <-->|Context, tool definitions, responses| M[Model API]
    H <-->|Conversation and task state| D[(Postgres)]
    H -->|Execute approved requests| T[Connector and Browser Tools]
    T -->|Observations| H
    T <--> K[Calendar]
    T <--> G[Gmail]
    T <--> R[Restaurant website]
```

这里 Tool 是程序提供给模型的能力。例如查日历的函数：

```json
{
  "name": "list_calendar_events",
  "description": "List events in the current user's calendar for a time interval",
  "parameters": {
    "type": "object",
    "properties": {
      "start": {"type": "string"},
      "end": {"type": "string"}
    },
    "required": ["start", "end"],
    "additionalProperties": false
  }
}
```

工具定义是菜单，不是工具本身。给模型看菜谱并不意味着模型真的有厨房的钥匙。模型返回的 tool call 是结构化请求，Harness 才有执行代码。

### Agent Loop 的详细过程

```mermaid
sequenceDiagram
    participant U as User
    participant H as Harness
    participant M as Model
    participant T as Calendar Tool
    participant R as Restaurant Tool
    U->>H: Find dinner on Friday
    H->>M: Instructions + context + tool schemas
    M-->>H: Call calendar lookup
    H->>T: Validate and execute for authenticated user
    T-->>H: Busy 6pm, free after 7pm
    H->>M: Append tool result
    M-->>H: Search restaurants after 7pm
    H->>R: Validate and execute search
    R-->>H: Two suitable options
    H->>M: Append search result
    M-->>H: Recommend options and ask user
    H-->>U: Options + clarification or approval
```

每一轮都是一次模型调用。模型先看到工具描述和已知信息，然后可以提出工具调用；应用执行后，把结果加入下一轮 context。最后模型可以输出回答，或者提出需要批准的动作。这个反复循环就是 **Agent Loop**。

### 用客服退款再推演一遍

```mermaid
flowchart TD
    H[Harness] -->|Context and observations| M[Model]
    M -->|Reply or tool proposal| H
    H -->|Authorized order lookup| O[Order service]
    O -->|Order details| H
```

用户问：「我买的鞋不合适，可以退吗？」

- 第一次模型调用：提出查订单。
- 第二次：收到订单显示已经购买 20 天，提出查退款政策。
- 第三次：收到政策后回答是否符合，并询问是否要提交申请。
- 只有经过权限和规则检查，且满足该产品的审批要求，才实际发起退款。

这不是三次不同 Agent，也不一定是三个模型。是同一个 loop 的三次调用。

## 4. Harness 到底是什么？

Harness 是围绕模型的应用程序，通常由以下职责组成。它可以先是一个进程中的模块，不必是七个服务。

| 模块 | 大白话 | 责任 |
|---|---|---|
| Context Builder | 整理资料的助理 | 选择 instructions、history、memory、tool results |
| Model Client | 打电话问专家 | 调模型，处理超时、限流和输出 |
| Tool Registry | 工具菜单 | 工具描述、参数类型、风险等级 |
| Policy Gate | 门卫 | 身份、权限、租户、审批、业务规则 |
| Tool Executor | 真正干活的人 | 调外部 API 或隔离的 browser / sandbox |
| State Manager | 记账员 | 持久化 step、action、状态与结果 |
| Loop Controller | 项目经理 | 预算、停止、澄清、重试与失败处理 |

```mermaid
flowchart TD
    A[Load task and identity] --> B[Build context]
    B --> M[Call model]
    M --> R{Response type}
    R -->|Final answer| F[Persist and stream answer]
    R -->|Clarification| U[Persist waiting state]
    R -->|Tool proposal| V[Validate tool and arguments]
    V --> P{Policy allows?}
    P -->|No| E[Reject or return safe error]
    P -->|Approval needed| W[Persist proposal and wait]
    P -->|Yes| T[Execute tool]
    T --> S[Persist observation]
    E --> S
    S --> L{Within budget?}
    L -->|Yes| B
    L -->|No| X[Stop with partial result]
```

### 教学伪代码（不是生产可运行 SDK）

```python
def run_agent(task_id, auth):
    task = load_authorized_task(task_id, auth)
    while task.within_budget():
        context = build_context(task, auth)
        response = model.generate(context, allowed_tool_schemas(auth))
        if response.kind == "answer":
            return persist_and_publish_answer(task, response.text)
        if response.kind == "clarification":
            return persist_waiting_for_user(task, response.question)
        proposal = parse_and_validate(response)
        if proposal is None:
            record_safe_error(task, "Invalid tool request")
            continue
        decision = policy_check(auth, task, proposal)
        if decision == "deny":
            record_safe_error(task, "Action not permitted")
            continue
        if decision == "approval_required":
            return persist_proposal_and_pause(task, proposal)
        result = execute_with_action_record(task, proposal, auth)
        persist_observation(task, result)
    return finish_with_partial_result(task)
```

生产系统还需要原子认领任务、每次调用消耗预算、有限失败次数、动作执行前的权限复验以及持久化恢复。不能把 `policy_check` 当成一个神奇的万能函数，第04章拆解它。

### 面试常见追问：模型选了不存在的 Tool 怎么办？

例如模型输出 `delete_calendar`，但系统只提供 `list_calendar_events`。Executor 必须拒绝未知工具，而不能根据名字动态执行任意代码。可以把结构化错误返回模型，让它在有限预算内重新选择；若仍失败，说明不能完成该任务。

> The model proposes a tool call, but the harness validates the tool name, arguments, user authorization, and task state before execution. Invalid calls are rejected or repaired within a bounded retry budget.

### 停止条件不能只靠模型自己说结束

工程拓展：设置最大 step、绝对 deadline、token/cost budget、重复调用检测、取消信号。长任务等待用户时进入持久化 WAITING 状态，不要持续调用模型问「批准了吗？」。

## 5. 第三步：跨会话记忆（Memory）

用户上周说自己吃素，这周再订餐，不想重新解释一遍。

最简单的方案：每个用户一份 Memory File（例如 Object Storage），在任务结束后由后台 Memory Job 读取对话，提取可复用偏好，更新该文件。以后 Chat Service 把它加载到模型 context 中。

```mermaid
flowchart TD
    C[Client] <--> H[Chat Service and Agent Loop]
    H <--> M[Model API]
    H <-->|History and task state| D[(Postgres)]
    H <--> T[Connector and Browser Tools]
    T <--> E[Calendar, Gmail, Websites]
    F[(Object Storage - per-user memory file)] -->|Load memory| H
    H -->|Task completed| J[Background Memory Job]
    D -->|Read history| J
    J <-->|Extract and update memory| M
    J <-->|Read and write user memory| F
```

第一版不用向量数据库就能完成需求。记忆文件很大、频繁修改、跨会话冲突和删除控制，是 Deep Dive 再解决的问题。下一章会讲检索式记忆。

**为什么 Memory Job 放后台？**

用户主要在等订餐结果，不是在等你整理笔记。把不影响当前任务完成的工作放后台，可以缩短关键路径。代价是记忆更新有延迟；如果必须立即使用本轮偏好，可以先把它留在当前对话 context 中。

> I'd start with a per-user memory file and a background job that extracts relevant durable preferences after a task. As memory grows, I'd move to selective retrieval and versioned updates.

## 6. High-Level Design 完成后，如何过渡到 Deep Dives？

在白板上写三个还没解决的问题：

- Safety：不同用户的浏览器和凭据如何隔离？
- Quality：记忆增长或变旧，怎么找对信息？
- Reliability：外部订餐请求超时，怎么知道有没有成功？

不要马上全部展开，先让面试官选择最重要的两个。

> This covers our functional requirements. The biggest gaps I see are context quality, isolation of user credentials, and recovery after an ambiguous external action. I'd like to address those next. Is there a particular area you'd like me to prioritize?

每个 Deep Dive 都用同一个句型：Problem → Design change → Why it works → Trade-off。

## 7. 心法和自测

- 先画出能工作的单循环，再按需要加组件。
- Tool schema 是菜单，executor 才是厨房；模型提议，代码裁决。
- 每个工具结果是下一轮模型的输入，而不是终点。
- 持久化业务状态，不能只保存聊天文字。
- 后台整理记忆，关键路径只做必要工作。

自测：一个 Model API、一个 Harness、两个 Tools 可以构成 Agent 吗？可以。SSE 是 agent loop 吗？不是，SSE 是传输输出的协议。工具返回正确内容后，模型一定会使用吗？不一定，需要验证和 Evals。
