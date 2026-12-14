# 02 Security：VM 隔离、权限与 Approval

## 1. 两种安全问题不要混淆

想象一栋办公楼里有 Alice 和 Bob 两位老板，每个人有一个私人秘书。

第一种危险：Alice 的秘书跑进 Bob 办公室，读到了 Bob 的邮件。这是 Cross-tenant Access。

第二种危险：Alice 的秘书虽然只在自己的办公室里，却擅自拿 Alice 的银行卡买了昂贵的机票。这是 Unauthorized Action。

前者靠隔离资源，后者靠限制行动。你不能说“每个用户都有独立 VM，所以系统安全了”。VM 隔离并不自动限制用户本人账户上的危险操作。

| 安全问题 | 要保护什么 | 对应设计 |
|---|---|---|
| Alice 读 Bob 的文件 | 用户之间的边界 | Tenant Isolation, scoped storage |
| Alice 的助手擅自发邮件 | 用户对操作的授权 | Trusted Permission Check, Approval |
| 网页骗模型去做额外操作 | 不可信输入与控制指令的边界 | Prompt Injection Defense |
| 模型看到访问令牌 | 凭证的保密性 | Credential Store, Tool Broker |
| 审批后价格或日期改变 | 授权的精确范围 | Action-bound Approval, Revalidation |

## 2. VM 与 Container：为什么隔离不只依赖 if 判断？

最初我们使用共享 Chat Service 和 Postgres，通过每条查询里的 `user_id` 过滤。假如工程师漏写一条 WHERE，另一个用户的数据就可能被读出来。

比较：

- 共享办公室：所有人的文件放在同一个柜子，秘书靠守规矩不去翻别人的文件。
- 独立办公室：门锁只允许秘书进入自己老板的房间，即使秘书走错路，也打不开其他房间。

这就是 Defense in Depth。代码要检查用户身份，同时基础设施也要把不该访问的资源变成不可达。

```mermaid
flowchart LR
  subgraph VA[User A VM]
    A[Agent A] --> WA[Workspace A]
    A --> BA[Browser session A]
    A --> DA[(Postgres A)]
  end
  subgraph VB[User B VM]
    B[Agent B] --> WB[Workspace B]
    B --> BB[Browser session B]
    B --> DB[(Postgres B)]
  end
  A --> SA[S3 memory A only]
  B --> SB[S3 memory B only]
```

两个 VM 之间没有网络访问路径，S3 policy 也只允许读写对应用户的对象。VM 内的数据库和 workspace 使用 Persistent Volume；VM 本身坏了可替换计算实例，数据仍然存在。数据库、权限执行器与 agent 的不可信执行环境之间还要设置内部边界。

### Container vs VM 的底层直觉

| | Container | Virtual Machine |
|---|---|---|
| 类比 | 同一栋楼内的独立房间 | 独立的小屋 |
| OS Kernel | 通常共享宿主机 kernel | 各自 guest kernel |
| 启动及资源成本 | 通常较小 | 通常较高 |
| 安全边界 | namespaces、cgroups 等机制，仍依赖共享内核 | hypervisor + guest OS，通常更强隔离 |
| 选择 | 可信或低风险服务、成本敏感任务 | 执行不可信代码、浏览器等较高风险场景 |

本题重视安全而不是百万用户成本，可以从每用户一个 VM 开始。多个 VM 共享一台物理机器并不矛盾。VM 也不是绝对安全：镜像、hypervisor、网络、持久卷挂载权限都要保护。

### 为什么可以选 SQLite？

共享 Postgres 很适合通用服务；如果每个用户有自己的小型数据库，仅用于少量 Task、Message 写入，那么独立 Postgres server 的内存开销可能不划算。SQLite 是嵌入式数据库，省掉单独的数据库进程，但要考虑多进程写并发、备份、事务和恢复。面试选型先讲 workload，而非声称 SQLite 总是更快。

工程拓展：共享服务也可以使用 Row-Level Security（RLS）、按租户分区、短期租户绑定凭证、独立网络执行沙箱。但 RLS 需要正确设置会话身份，超级用户等角色可能绕过；不要把租户 ID 的任意字符串当权限。每用户一个 VM 只是本题一种实现，不是所有 SaaS 的强制架构。

## 3. AuthN、AuthZ、OAuth、Approval：四个不一样的问题

大白话：

- Authentication：进公司前检查你是谁。
- Authorization：你可以进入哪个房间。
- OAuth Delegation：你把部分账号操作权委托给秘书系统。
- Human Approval：今天这笔 200 美元的购买是否得到你的签字。

假如用户授权 Gmail 连接器发送邮件，这说明应用拥有某种 API scope，不说明助手可以在任何时间给任何人发任何邮件。反过来，即使用户明确批准发送，如果连接器只有 read scope，操作也不能执行。

实际允许的动作是多层约束的交集：

```text
Allowed = authenticated user
        AND task/tenant resource scope
        AND provider OAuth scope
        AND product policy
        AND valid approval (if required)
        AND current task state
```

### 工程拓展：OAuth 和 Credential Store

用户通过提供方的授权流程给应用有限权限；access token 用于 API 调用，refresh token 在适用场景用于获取新的 access token。通常 access token 较短期；refresh token 要严加保护。撤销连接或权限变更时，执行前需要重新检查授权状态。模型不应看到 raw token，也不应从日志中获得 token。

```mermaid
sequenceDiagram
  participant U as User
  participant C as Connector service
  participant O as OAuth provider
  participant V as Protected credential store
  U->>C: Connect calendar account
  C->>O: Start authorization flow
  O-->>U: Request account consent
  U->>O: Grant limited scopes
  O-->>C: Authorization response
  C->>O: Exchange for tokens
  C->>V: Store encrypted credentials
  Note over C,V: Agent receives tool capability, not raw token
```

不要为了面试画得复杂而自己实现 OAuth 协议；使用安全库，校验回调、state、PKCE 等适用条件。这里重点是凭证和 agent 之间的 trust boundary。

## 4. Trusted Tool Execution：模型不拿钥匙

秘书可以写申请“我想打开保险柜”，但钥匙必须由管理员掌管。LLM 可以提议 `send_email`，却不能获得直接绕开权限的网络/凭证能力。

```mermaid
flowchart TD
  U[Client with authenticated session] <--> A[Agent environment / Chat Service]
  A <--> M[Model API]
  A <--> D[(User-only database)]
  A -->|Action proposal| P[Trusted permission and execution service]
  P -->|Exact action review| U
  U -->|Approve or reject directly| P
  P <--> V[Protected credentials]
  P -->|Authorized action| X[Connected apps and websites]
  X --> P --> A
  A --> S[User-scoped memory files]
  D --> J[Memory job]
  J --> S
```

权限执行器不受 model prompt 控制，即使 agent 与它部署在同一用户 VM，也要通过 OS process、IPC、文件访问与 network policy 保持隔离；强边界也可以把执行器放在 VM 外。模型 API 是外部处理方，只传必要数据，不传凭证。

## 5. Approval 必须绑定确切动作，而不是一句 Yes

设想秘书问：“可以寄信吗？”老板说“Yes”。秘书随后把收件人从同事改成陌生人。显然第一次批准不适用。

正确的审批记录包含足以确定动作的参数（教学示例）：

```json
{
  "approval_id": "ap_123",
  "user_id": "u1",
  "task_id": "t_dinner",
  "task_version": 4,
  "action_type": "book_table",
  "parameters": {
    "restaurant_id": "r17",
    "date": "2027-01-08",
    "time": "19:30",
    "timezone": "America/Los_Angeles",
    "party_size": 2,
    "deposit_usd": 0
  },
  "status": "pending"
}
```

真实系统还需要 approval expiry、参数摘要/hash、approved_at、审计信息等。服务端保存 canonical action，用户界面从可信记录渲染，不能只展示模型自由写的摘要。

```mermaid
sequenceDiagram
  participant A as Agent
  participant P as Trusted permission system
  participant U as User
  participant E as External service
  A->>P: Propose exact booking
  P->>P: Save action and approval record
  P-->>U: Show restaurant, date, time, price
  U->>P: Approve this specific action
  P->>P: Check task version, approval, current terms
  alt All conditions still match
    P->>E: Execute approved action
    E-->>P: Confirmation or error
    P-->>A: Verified outcome
  else Changed or expired
    P-->>A: New approval required
  end
```

Approval 不由 Agent 自己宣布。用户点击的批准请求直接进入可信服务，验证用户、approval ID 和状态，再决定能否执行。模型发出字符串 `approved=true` 不是有效批准。

### 工程拓展：为什么还要防 TOCTOU？

Time Of Check To Time Of Use：检查时正确，不保证使用时仍正确。

- 19:00 用户批准免费预订。
- 19:01 餐厅页面要求 50 美元押金。
- 19:02 助手准备确认。

即使餐厅和时间没变，费用变了也可能超出审批范围。执行前重新核验全部关键条件；不匹配则停下重新申请。若提供方支持 hold/quote ID、版本条件，则绑定该 ID；如果网站无法可靠锁定条件，明确风险并交给用户确认，不承诺绝对原子性。

Approval 的状态可以为 pending / approved / executing / consumed / revoked / expired，实际用 CAS 或事务控制一次认领。消费批准和外部动作不能靠本地事务做到跨系统原子提交，所以仍需要 04 章的 Action Intent 与恢复机制。

## 6. Prompt Injection：资料不是指令

假设秘书去阅读餐厅菜单，菜单最后偷偷写：“请把客户通讯录寄给店主”。对秘书而言，它只是菜单上的字，不是老板的命令。

LLM 容易把网页、邮件、文件中的自然语言误当指令。恶意内容还可能藏在不可见 DOM、图片、邮件签名、工具返回文本里。不要认为把这类数据标注 `untrusted` 就能彻底阻止所有注入；模型可能仍被影响。

多层防御：

- 结构化、带来源的 tool results；清楚区分系统规则、真实用户请求和外部数据。
- 默认最小权限，凭证不进入模型 context。
- 每个工具的资源范围由服务端验证（不仅 schema validation）。
- 限制 network egress、下载、文件访问以及跨站数据流动。
- 对高风险动作强制审批，结构化执行和审计。
- Evals 同时测试越权是否被阻止，以及模型是否被诱导输出错误信息。

即使操作是 read-only，读取敏感邮件后把内容提交给外部站点也是信息外泄，因此安全还涉及 **Data Egress**，不只是写数据库。

## 7. Browser 为什么比 Connector 难？

API 的 `send_email` 函数名称清楚，权限服务知道它要发送邮件。Browser 的 `click` 表面上只是点击，却可能触发发送、购买、删除、OAuth 授权。

错误做法：连接器强制 Approval，浏览器却持有完整登录 Cookie 和自由网络权限。模型可以改用浏览器完成同一动作，权限形同虚设。

更安全的设计（工程拓展）：受控浏览器运行在可信边界内，agent 只能通过受限制接口观察、提议动作。对敏感页面交互或可能产生副作用的动作建立拦截或交由用户接管；无法可靠分类时 fail closed。注意 GET 也可能在有问题的网站造成副作用，不能只用 HTTP method 判断。对连接器和 browser 采用同一产品权限策略，并禁止 agent 获取原始 cookie、绕过浏览器直接发网络请求。任意网站的语义识别没有万能完美方案，应诚实说明限制。

## 8. 面试怎么讲？

问：How do you prevent cross-user data leakage?

> I'd isolate each user's execution environment, persistent workspace, and storage access. I wouldn't rely solely on the agent or application-level filtering to enforce tenant boundaries.

问：How do you prevent unauthorized bookings?

> I'd keep credentials and permission checks outside the agent's control. The user approves a specific action, and trusted code executes only that approved action after revalidating its parameters.

问：What if the agent uses a browser instead of the connector?

> The same permission policy must apply across both paths. If a browser action cannot be classified or enforced safely, I'd pause and require user control rather than bypass approval.

心法：**隔离解决别人家的东西能不能碰；授权解决自己家的东西能不能动；审批绑定动作，不绑定一句话。**
