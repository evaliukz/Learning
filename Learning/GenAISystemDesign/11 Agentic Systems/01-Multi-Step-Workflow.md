# 01 ｜ 多步智能体工作流 · Multi-Step Agentic Workflow

> **一句话答题**　让模型提出计划，让编排器记住进度，让策略服务决定哪些动作要人批，最后由权限受限的工具执行。面试时先画清“谁有权按下发送键”。

## 四题导航与 20 分钟复习法

解压后保持 `images` 文件夹与四篇笔记在同一级，用支持 Mermaid 的 Markdown 预览打开。每篇都能独立读。第一次可以顺序学习，复习时用 2 分钟看下表，每题用 4 分钟画主图和练英文，最后用 2 分钟回答表中最后一列。

| 题型 | 一眼认题 | 最关键的决定 | 自测一道追问 |
|---|---|---|---|
| 01 多步工作流 | 会发信、订会议、花钱，还会暂停 | 批准绑定具体操作，进度可以恢复 | 发信成功却没收到回执，怎么办 |
| [02 智能客服](02-Agentic-Customer-Support.md) | 会查资料，也能退款和改账户 | 共享会话，分工处理，按风险转人工 | 用户说自己是户主，凭什么信 |
| [03 深度研究](03-Deep-Research-Agent.md) | 搜很多网页，再写有依据的报告 | 先分预算，再找证据，逐句核验 | 还剩十秒，继续搜还是收尾 |
| [04 合规约束生成](04-Compliance-Constrained-Generation.md) | 只能用获批材料，事后要能还原 | 先限定来源，再生成、核验和放行 | 已作废文件最相似，在哪一步拦 |

### 先把六个词翻译成人话

| 英文 | 日常理解 | 写系统时记住 |
|---|---|---|
| LLM，Large Language Model | 擅长读话、写话和提出办法的助手 | 它给出的内容需要验证 |
| Agent，智能体 | 拿到目标后能选下一步、提出工具调用的助手 | 给它明确任务、可用工具和停止条件 |
| Tool，工具 | 日历、邮件、订单等业务系统提供的操作 | 查空位与订会议要分开授权 |
| Side Effect，副作用 | 关掉聊天框后，现实里仍发生的变化 | 已经发出去的邮件还在客户手里 |
| Orchestrator，编排器 | 记工单进度、叫下一个人来干活的调度员 | 负责暂停、恢复、重试、取消 |
| Invariant，不变量 | 就算服务重启、消息重发也必须守住的承诺 | 未获授权不能发，同一笔操作不能重复生效 |

这四道题都能从同一句话出发。**先说清系统允许模型决定什么，再说清模型猜错时哪一层能拦住它。** 下面的阈值、吞吐和单价均为练习假设，面试时先和对方确认。

**四题共用的英文开场**　“I’d start by clarifying what the system can do on its own, what needs approval, and what we can safely return when a dependency fails.” 讲完这一句，马上落到具体业务。比如退款需要查账，研究报告需要验出处，合规回答需要限定资料版本。

## 1 ｜ 业务场景与选型

销售说“给重点客户发一轮跟进邮件，再约个时间和他们开会，预算别超过 5,000 美元”。想象你请实习生筹备活动。他可以写邀请函、列名单、查会议室。只要点一下群发，就可能把内部草稿寄给 500 个外部客户。**能写出计划和能执行计划，应该授予不同的权限。**

| 方案 | 优点 | 代价和风险 | 何时选 |
|---|---|---|---|
| 单个 Agent 自由循环并直接调工具 | 原型很快，临场调整灵活 | 审批依赖模型记得规则，崩溃后难确定已做了什么 | 仅用于只读探索或沙盒 |
| 固定工作流 Fixed Workflow | 顺序可测试，重放简单 | 不擅长理解模糊需求和变化的步骤 | 输入就是固定表单时首选 |
| 持久工作流 + 模型规划 + 受限执行 | 能读自然语言，动作受控，跨天可以恢复 | 要多维护状态、审批和工具协议 | **本题推荐**，同时有开放目标与真实写操作 |
| 只生成草稿，由人手动执行 | 风险范围小，容易先上线 | 慢，容易漏步骤，难自动追踪结果 | 高风险工具还不支持安全重试时可用 |

首版支持会议安排和营销活动两个模板。用户能提交、查进度、取消，审核人能批准、退回修改或拒绝。非功能目标是故障不丢进度、重复消息不重复操作、各工具互不拖累、事后说得清谁批准了什么。

## 2 ｜ 主图 · 先拆目标，再决定能不能做

```mermaid
flowchart TD
    A["请求与登录身份"] --> B["校验字段和租户"]
    B --> C["编排器创建任务"]
    C --> D["Planner 拟方案和证据"]
    E["获准读取的历史记录"] -.-> D
    D --> F{"策略引擎判定"}
    F -->|禁止| G["说明原因并终止"]
    F -->|需审批| H["保存进度并通知审核人"]
    H -->|批准当前版本| I["执行前复查条件"]
    F -->|允许自动处理| I
    I -->|条件改变| J["暂停并重新评估"]
    I -->|仍满足| K["受限工具执行"]
    K --> L["核对结果并登记回执"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class G,J,L outcome
```

**顺着箭头讲清每一步传什么。** 用户给目标，规划器给候选动作，策略引擎给允许、拒绝或需审批的决定，执行器交回真实的业务回执。

| 分工 | 主要组件 | 交付物与边界 |
|---|---|---|
| 控制面 Control Plane | 编排器、策略引擎、审批服务 | 当前步骤、风险、授权、截止时间。决定能否进入下一步 |
| 执行面 Data Plane | 执行器、凭证库、工具适配器 | 按批准的参数查日历、发邮件、更新客户关系管理系统 CRM |
| 运维面 Ops Plane | 审计记录、指标、链路追踪 | 谁在何时做了什么、等待多久、在哪失败。审计证据需可靠保存 |

### 一句模糊需求如何落成可审核的计划

1. **Intake 接单。** 从登录会话取得租户、请求人和可用角色。解析“重点客户”对应哪个 CRM 客群、时区、日期范围、渠道、金额和币种。若“下周”没说时区，先确认。入口网关负责认证、租户隔离和限流。解析器只接受模板允许的字段，识别提示注入 Prompt Injection 和未获支持的指令，禁止把用户文字直接当作工具命令。缓存可以复用解析模板，当前名单和批准状态必须重查。
2. **Planning 规划。** 小模型提取日期与实体，复杂活动可用较强模型起草理由和文案。独立的读取可以并行。提案中列出收件人快照、文案版本、费用上限、候选时间和涉及的工具。
3. **Policy 判定。** 服务端从真实收件人域名、人数、预算、会议规模和客户影响计算风险。禁止的行为直接挡住。文案另做敏感内容检查，邮件地址与文本都要过关。
4. **Execution 执行。** 审批通过后再检查资源是否变化，领短期最小权限凭证。工具只接受定义好的字段，例如 `book_slot`、`submit_campaign`。工具层拒绝计划外的参数或任意指令。
5. **Verification 验收。** 日历有事件编号才算订好，投递平台接收不代表客户已读。每个分支独立存结果，最终报告可以是部分完成。

```mermaid
flowchart TD
    A["已确认的活动目标"] --> B["查询客群与退订状态"]
    A --> C["读取参与人空闲时间"]
    B --> D["准备名单、文案与预算"]
    C --> E["给出候选时段和时区"]
    D --> F["汇总可审核提案"]
    E --> F
    F --> G{"对应步骤获准且仍有效？"}
    G -->|否| H["暂停该步骤"]
    G -->|是| I["分发获准动作"]
    I --> J["邮件平台提交活动"]
    I --> K["按条件预订日程"]
    J --> L["按实际结果更新 CRM"]
    K --> L
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class H,L outcome
```

这是假设邮件不写死会议时间时的并行方案。若邀请函里写着“周五三点见”，就要先订到周五三点，拿到会议链接后再发。**能否并行取决于前一步的结果会不会改变后一步。**

## 3 ｜ 审批要绑定哪一版计划

![Policy first 提醒](images/policy.png)

主管同意给名单 A 的 500 人发邮件，批准上限是 5,000 美元。等他开完会，销售把名单改成 800 人。如果系统只存 `approved = true`，就会把旧授权用在新计划上。

| 方案 | 省了什么 | 容易出什么错 | 判断 |
|---|---|---|---|
| 提示模型“高风险记得问” | 工程量少 | 模型可能误判，工具仍可直接调用 | 只作交互提示 |
| 每个动作都人工批 | 规则简单 | 人工积压，容易机械点同意 | 仅适合少量特别敏感的动作 |
| 独立策略 + 版本化审批 | 低风险走快路，批准范围可核查 | 要管理规则、版本和超时 | **推荐**，机器与人各有明确职责 |

审批记录至少绑定 `tenant_id、workflow_id、step_id、plan_version、action_digest、policy_version、reviewer、expires_at`。其中 `action_digest` 是对这次收件人快照、正文、金额和其他关键参数生成的内容标识，修改后标识会变化。用户提出要求、主管批准、工具可执行是三个独立条件。

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Ready: 低风险且获准
    Planning --> Waiting: 需要人审
    Planning --> Denied: 策略禁止
    Waiting --> Planning: 修改提案并升版本
    Waiting --> Backup: 首次超时
    Backup --> Denied: 最终超时或拒绝
    Backup --> Ready: 备审人批准
    Waiting --> Denied: 拒绝
    Waiting --> Ready: 当前版本获批
    Ready --> Planning: 前提条件有变化
    Ready --> Running: 执行前复核通过
    Running --> Done: 回执齐全
    Running --> Reconcile: 存在未知结果
    Reconcile --> Done: 核对或补救完毕
    Denied --> [*]
    Done --> [*]
```

**审批等待可以长达几小时。** 编排器在同一事务里保存 `Waiting`、审批单、到期时间和通知事件，释放工作进程。收到审批回调后校验来源、Webhook 签名、审核人权限、计划版本和截止时间，再用条件更新把状态从等待变为就绪。超时任务与审批回调同时到达时，只有符合当前状态和版本的一方能成功。最终超时默认不执行高风险动作，并通知申请人。

若审批时周五还空，执行时已被别人占用，应靠日历系统的条件创建或冲突检查阻止重复占用。原批准仅覆盖周五时，改到周六要回到提案阶段。**历史可以帮助拟计划，不能替今天的动作签字。**

## 4 ｜ 可靠执行 · 发出去以后，程序突然崩了

寄包裹时，柜员把包裹交给快递员后打印机卡纸了。你会先按运单号查状态。如果直接寄第二件，收件人可能收到两件。系统里最难的情况就是**没有回执，结果未知**。

| 保存在哪里 | 核心字段 | 崩溃后能回答什么 |
|---|---|---|
| Workflow 任务表 | 当前状态、版本、下一步、唤醒时间 | 应从哪里继续 |
| Step 及 Action Ledger 动作账本 | 逻辑动作号、参数摘要、尝试次数、外部回执、结果 | 这个操作是否已经生效 |
| Approval 审批表 | 被批版本、审核人、理由、时间、有效期 | 这次具体批准了什么 |
| Event History 事件历史 | 递增序号、事件类型、前后状态、策略和工具版本 | 为什么走到这里 |
| Outbox 待发事件 | 事件号、任务号、动作号、投递状态 | 提交后哪些工作还要派发 |

```mermaid
sequenceDiagram
    participant O as 编排器
    participant D as 状态库
    participant Q as 投递与队列
    participant W as 执行器
    participant M as 邮件平台
    O->>D: 同一事务写就绪状态与待发事件
    D-->>Q: Relay 取出事件并投递
    Q->>W: 分派动作 A17
    W->>M: 用 A17 提交获批批次
    M--xW: 已接收但回包丢失
    W->>D: 标记结果未知
    Q->>W: 再次分派 A17
    W->>M: 先按 A17 查状态
    M-->>W: 已接收，返回原回执
    W->>D: 保存回执并只推进一次
```

- **Transactional Outbox + Relay**　业务状态与待发事件一起提交。Relay 是负责把待发记录送去队列的后台程序。它可能投递两次，消费者用事件号去重。这个模式解决“数据库写了却忘记发消息”。
- **Idempotency Key 幂等键**　同一业务动作反复重试仍用 `A17`，重试次数只写进日志。外部平台也得认这个键，并在有效期内返回同一结果。同一键遇到不同参数要拒绝。逐封发送时可为批次内每个收件人分配稳定子动作号。
- **Reconciliation 对账**　如果进程连“未知”都没写就崩了，扫描器会捞出长时间停在执行中的记录。下游支持查单就查，支持幂等就用原键安全重试。两者都不支持时，暂停并人工核对。单靠本地去重无法对外承诺只执行一次。
- **Compensation 补偿**　订会成功、后续活动取消，可以新建一次取消会议的动作。已投递邮件可能无法追回，只能停发剩余批次、通知责任人，必要时按审批流程发更正。补偿自己也有权限、幂等和失败处理。

### 从异常决定下一步

```mermaid
flowchart TD
    A["一步未完成"] --> B{"外部结果确定吗？"}
    B -->|未知| C["查询业务回执或人工核对"]
    B -->|确定已成功| D["补记回执并继续"]
    B -->|确定未生效| E{"可恢复且预算足够？"}
    E -->|是| F["原动作号退避重试"]
    E -->|否| G{"前面有已生效的依赖步骤？"}
    G -->|有| H["按规则补偿或人工处理"]
    G -->|无| I["记录原因并停止"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,E,G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class C,D,F,H,I outcome
```

规划器与执行器使用独立身份。凭证库 Credential Vault 管理密钥轮换，执行器只能拿到对应步骤的短期权限。监控按任务号贯穿全程。

CRM 暂时故障可以先交付草案，把依赖客户状态的发送留在等待队列。每个连接器单独限流、熔断和退避重试，超过上限转死信队列 Dead-Letter Queue，修好后仍需重新核实授权。模板、工具参数结构和策略都记版本，规则升级后能解释昨天为什么放行，也能用今天的规则检查待执行任务。

## 5 ｜ 容量估算 · 一天只有 50 单，为什么也要排队

![Capacity Split 分开估算](images/capacity.png)

像餐馆一样，上午没人排队，不代表中午十二点不会堵。审核人一次点完十几张单，就能让执行层瞬间繁忙。以下计算按一次工具交互算一次 API 请求，区分整批提交和逐封发送。

| 工作单位 | 推导 | 真正要扩的地方 |
|---|---|---|
| 工作流和步骤 | 50 单/天 × 6 步 = 300 步/天 | 编排器写入和定时器。一步可能发生多次状态变更 |
| 模型调用 | 每步规划一次，约 300 次/天。若每步执行还调用一次模型，再加 300 次 | 规划、提取、生成可用不同模型 |
| 工具调用 | 300 步 × 2 = 600 次/天，不含重试 | 邮件、日历、CRM 各有各的配额 |
| 人审和恢复 | 50 × 30% = 15 单/天涉及人审 | 仅当每单一次审批时才等于 15 张审批单 |
| 审计增长 | 假设每单 40 条事件，每条 2 KB，则约 4 MB/天，30 天 120 MB | 另计提案、证据、外部回执与副本 |

```mermaid
flowchart TD
    A["新任务"] --> B["规划队列与模型池"]
    B --> C{"审批要求"}
    C -->|有| D["持久等待与定时器"]
    D --> E["审批事件处理器"]
    E -->|批准且复核通过| F["按工具分派"]
    C -->|自动通过| F
    F --> G["日历限流队列"]
    F --> H["邮件限流队列"]
    F --> I["CRM 限流队列"]
    G --> J["回执、指标和审计"]
    H --> J
    I --> J
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J outcome
```

**手算一次突发。** 15 单一起恢复，每单还要 4 次邮件接口调用，立即多出 60 次。接口每分钟允许 30 次，拿 20% 留给重试，常规流量每分钟可用 24 次。按平滑放行且无其他负载，消化这些请求约需 `60 ÷ 24 = 2.5 分钟`。多加十台执行器也改变不了对方的配额。

若一次活动按收件人逐个调用，单个 500 人活动就要 500 次请求，得重算上面的日均模型。附件放在受控对象存储，队列传引用。向邮件、聊天和审核台同时发通知，也要把通知次数和重试算进去。

## 6 ｜ 上线验收与面试速记

| 演练 | 希望观察到的结果 | 看哪个指标 |
|---|---|---|
| 审批中重启并恢复 | 原审批单仍在，未批准前无写入 | 恢复成功率、最老审批等待时长 |
| 同一批准回调发三次 | 状态只推进一次 | 重复回调数、重复业务动作数 |
| 发送成功后断网 | 原业务号可核对，未重复发送 | 未知结果占比、对账耗时 |
| 一个区域的 CRM 出故障 | 独立分支继续，相关写入等待 | 每个连接器的超时率、队列年龄 |
| 主管修改预算并拒绝旧版本 | 旧版本永远不能再次执行 | 未授权执行次数、审计完整率 |

用 `workflow_id` 把模型、策略、审批和外部调用串成一条 Trace。故障排查重点看耗时和错误，审计侧保留必要版本、身份与决定依据，敏感正文单独授权读取。衡量最终成功要看业务目标完成和回执，不能只看模型是否正常返回。

### 先做一道英文选择题

![500 名外部联系人和 5000 美元预算，由谁判定是否需要审批](images/approval-check.png)

**选 3，Policy Engine。** 规划器提供候选方案，外部策略根据结构化事实决定是否需要审批。审核人决定是否同意，执行器检查批准是否仍适用。用户偏好不能自行放宽组织控制。

> **速记 · 提案、判权、存进度、凭票做、拿回执。**  
> 等人就存状态，改内容就重审，超时先查账，做错看能否补偿。

## 7 ｜ English mock interview · Governed workflows

**Interviewer** — How would you design an agent that runs a campaign and books meetings?  
**Candidate** — I’d clarify which actions change external systems. The planner can draft emails and suggest slots. A durable orchestrator owns execution, and a separate policy engine decides when a reviewer is required.

**Interviewer** — What happens if the reviewer takes a day?  
**Candidate** — I’d persist the plan, its version and a deadline, then release the worker. The approval resumes only that version. If the final deadline expires, the risky step stops.

**Interviewer** — The email provider times out. Would you retry?  
**Candidate** — I’d look up the request by its operation ID. If the provider supports idempotent retries, I can reuse the same key. Otherwise I’d hold the step for reconciliation.

**Interviewer** — What if approvals all arrive at noon?  
**Candidate** — I’d buffer resumed work and enforce a separate rate limit per connector. I’d track the oldest queued job, outstanding approvals and duplicate business effects.
