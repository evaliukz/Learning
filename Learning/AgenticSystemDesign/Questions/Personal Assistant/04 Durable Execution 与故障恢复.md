# 04 Durable Execution：任务做到一半宕机怎么办？

## 1. 用秘书的工作日记理解 Checkpoint

秘书今天有三件工作：查日历、订餐厅、发邮件。她完成前两件后电脑突然坏了。如果所有进度只存在她的脑子里，新秘书接手时就只能从头开始，甚至订两次餐厅。

Checkpoint 是一个可靠的工作记录，让新进程知道已经完成哪些步骤、下一步该做什么。它不只是把自然语言总结写下来，而是保存足够恢复执行的结构化数据。

| 要保存什么 | 为什么 |
|---|---|
| Task goal、status、version | 确定当前目标和生命周期 |
| Messages、model responses | 恢复模型所需上下文 |
| Tool call ID 与完整参数 | 知道之前请求执行什么 |
| Tool result | 已获得结果不必再调用 |
| Action intent 与 idempotency key | 安全恢复有副作用的操作 |
| Approval state | 等待用户批准时继续暂停 |
| Budget、deadline | 重启不能把预算重置 |

## 2. Checkpoint 放在哪里？

本题每个用户的 VM 有自己的持久卷（Persistent Volume）。进程或 VM 被替换，挂载回正确的卷后，可以加载该用户的 Task DB 与 workspace。Persistent 不等于永远不丢：磁盘损坏、误删除、区域故障仍需额外备份和复制方案；这些不作为本题主要扩展目标。

```mermaid
sequenceDiagram
  participant A as Agent process
  participant D as Durable DB
  participant T as Tool executor
  A->>D: Save model response and requested call
  A->>T: Execute tool
  T-->>A: Result
  A->>D: Save result and task status
  Note over A: Process crashes and restarts
  A->>D: Reload task and saved history
  D-->>A: Completed result
  A->>A: Continue with next model call
```

如果状态是 WaitingApproval，不能因为系统重启就自动批准；如果状态为 WaitingInput，仍然等待用户回答。

### 工程拓展：如何发现需要恢复的任务？

仅仅保存 DB 并不会自己启动任务。可以由 supervisor 在 VM 启动时扫描 unfinished runnable tasks，或使用 durable task queue / scheduler。等待用户的任务不需要长期占用 Worker。运行中的任务使用 lease、heartbeat 与 owner generation，避免重复接管。任务提交时可以使用 Transactional Outbox（事务内保存 Task 和派发意图）防止 DB 写成功但排队失败。

## 3. 三个宕机位置决定三种恢复方式

假设用户已批准发一封确认邮件。

| 宕机位置 | 本地记录 | 外部世界 | 恢复策略 |
|---|---|---|---|
| Intent 保存后，明确尚未发送 | 有请求，未执行 | 无副作用 | 校验授权后执行 |
| 请求发出后，结果未保存 | 有请求，无结果 | 可能已发送 | 幂等重试或对账 |
| 结果成功保存后 | 有请求，有成功结果 | 已发送 | 直接继续，不再发送 |

第二行最难。新进程从数据库看到的都是“没有结果”，但真实世界可能已经改变。即使 HTTP timeout，也不能得出邮件没发送的结论。

**Timeout means unknown, not failure.**

## 4. Idempotency Key：把每次业务操作变成有编号的取货单

去银行存钱时，柜员系统已经处理交易，但收据打印机坏了。你不能再提交一笔新的存款，而应拿原交易编号问银行原来那笔做没做完。

如果外部服务支持幂等 API，执行前生成一个稳定的 key 并持久化，重启后仍用同一个 key 和同一组参数重试。

```mermaid
sequenceDiagram
  participant A as Worker A
  participant D as Durable DB
  participant E as Idempotent external API
  participant B as Worker B
  A->>D: Save action intent and key k1
  A->>E: Execute exact request with k1
  E-->>A: Action succeeds
  Note over A: Crash before persisting response
  B->>D: Load saved request and k1
  B->>E: Retry same request with k1
  E-->>B: Return original outcome
  B->>D: Persist success
```

关键点：

- Idempotency Key 是一次逻辑动作的身份，不是每一次网络请求的身份。
- 第一次尝试前必须保存 key。重启后生成新 key 就失去了保护。
- 相同 key 必须绑定相同业务参数，改变收件人或时间应视为新动作，重新审批。
- 外部提供方的幂等契约有范围、有效期和异常行为。不能假设所有 API 都支持，也不能假设永不过期。

教学记录：

```json
{
  "action_id":"act_101",
  "task_id":"t_dinner",
  "approval_id":"ap_123",
  "task_version":4,
  "idempotency_key":"book-act-101",
  "status":"in_flight",
  "external_reference":null,
  "request_hash":"example-canonical-request-digest"
}
```

为什么单纯本地记录 `action_id` 不够？本地数据库可以阻止我们重复创建一条记录，却不能替外部餐厅阻止两次订位。**谁实际产生副作用，谁才需要能够识别重复操作。**

## 5. 外部 API 不支持幂等怎么办？Reconciliation

餐厅网页上的 Submit 按钮不一定接受任何幂等 key。浏览器点击后断网，可能已经成功订位。

正确处理：先去用户的 booking history、确认邮件或服务提供方查询原动作是否成功。查到匹配的可靠确认编号，记录成功，不再提交。查不到不一定说明失败：外部列表可能延迟更新，邮件也可能尚未收到。

```mermaid
flowchart TD
  A[Uncertain action result] --> B{Valid provider idempotency contract?}
  B -->|Yes| C[Retry exact request with same saved key]
  B -->|No or expired| D[Query external state or receipt]
  D --> E{Outcome known?}
  E -->|Confirmed succeeded| F[Save existing result]
  E -->|Confirmed not executed| G[Revalidate authorization before retry]
  E -->|Unknown| H[Pause and explain uncertainty]
  C --> I[Persist reliable result or reconcile again]
```

不要无限制地尝试搜索 sent folder，也不要用一个相似标题就认定邮件一定是本次发送的。工程上可以使用 provider message ID、预先保存的唯一标记（如果提供方支持）、收件人、内容与时间窗口等组合核实。若无法可靠区分，交给用户处理。

例如助手应说明：“我提交了周五的预订请求，但没有收到确认，目前无法确认餐厅是否已接受。为了避免重复预订，我没有再次提交。” 这比凭空报告成功或失败更准确。

## 6. 为什么 Checkpoint 和 Exactly-once 是两回事？

Queue 提供任务重新派发，Checkpoint 提供已完成进度，Idempotency 或 Reconciliation 尽量避免重复业务效果。

| 技术 | 解决什么 | 不保证什么 |
|---|---|---|
| Durable Queue | Worker 死亡后任务可再领取 | 外部动作只发生一次 |
| Checkpoint | 恢复模型、工具、状态 | 未保存结果的外部操作状态 |
| Idempotency Key | 在提供方契约内重复请求不重复执行 | 所有网站永远支持幂等 |
| Reconciliation | 查询外部真实结果 | 每次都能立刻确定结果 |
| Human review | 无法判断时停止错误动作 | 自动完成全部任务 |

若使用 Temporal 等 Durable Execution 框架，可以管理 workflow replay、timer、retry、signal。它不会自动让外部发邮件或网页点击变成 exactly-once。Activity 仍需幂等/对账；LLM 的非确定性结果也要作为已记录的外部执行结果，而不是在 workflow replay 时重新生成。

## 7. 综合图：权限与恢复必须一起看

```mermaid
flowchart TD
  U[Client] <--> A[Agent loop in user VM]
  A <--> M[Model API]
  A <-->|Checkpoint and reload| D[(User DB on persistent volume)]
  A --> P[Trusted permission and tool executor]
  U -->|Exact approval| P
  P <--> V[Protected credentials]
  P <--> D
  P -->|Saved action ID or key when supported| X[Apps and websites]
  X --> P
  A --> S[User memory in S3]
  D --> J[Memory job]
  J --> S
```

## 8. 英文面试答案

> I'd persist every tool request before execution and its result afterward. On restart, I'd reload the task and continue from the last durable checkpoint.

> The tricky case is when an external action succeeds but its response is lost. I'd reuse the original idempotency key where supported; otherwise, I'd reconcile with the external system before retrying.

> If the outcome is still uncertain, I'd pause instead of risking a duplicate side effect.

> A resumed task must respect the current authorization and task version. Recovery must not bypass approval.

心法：**先记准备做什么，再动手；保存结果再向前；超时先对账；不确定就不重复动手。**
