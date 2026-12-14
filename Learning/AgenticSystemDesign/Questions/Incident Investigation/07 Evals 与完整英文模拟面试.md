# Evals：怎样证明调查 Agent 在真实事故中有用？

## 1. 为什么不能只靠 Demo 判断质量？

假设你把一场数据库事故交给 Agent，它十秒内说「根因是数据库连接池耗尽」。你很开心。但如果它已经读过事故结束后工程师写的 Postmortem 呢？这相当于让学生带着答案参加考试。

另一个危险是只挑一个成功案例，然后升级 prompt。新 prompt 可能在这个例子表现很好，却在另十个事故中误判。Agent 的工具选择、推理和输出具有不确定性，所以要持续评估完整工作流。

**Evals（Evaluation）是一套可重复的考试，不是一次成功的演示。**

## 2. 五步 Evaluation Framework

| 步骤 | 要完成什么 |
|---|---|
| Set the bar | 定义正确诊断、部分帮助、错误诊断、时延、费用、安全 |
| Build cases | 收集真实事故、正常和困难样本、证据不足、恶意输入 |
| Grade | 确定性代码检查 + 工程师标注 + 经校准的 LLM Judge |
| Compare versions | 固定初始状态、时间窗、工具数据和预算，公平比较 |
| Production feedback | 人工复核线上反馈与事故结果，补充回归案例 |

## 3. Good Solution：Historical Incident Replay

```mermaid
flowchart LR
    A[Resolved historical incidents] --> H[Engineer validates cause]
    H --> E[Evaluation case]
    E --> X[Alert and time-limited historical evidence]
    E --> Y[Confirmed cause hidden from agent]
    X --> C[Current workflow]
    X --> P[Proposed workflow]
    C --> G[Grade and compare]
    P --> G
    Y --> G
    G --> M[Precision Recall Latency Cost Safety]
```

每个 case 包括：

- Alert、affected service、触发时间。
- Investigation window 和 evidence cutoff。
- 历史 telemetry、当时的代码和配置快照。
- 工程师确认的根因、支持证据与可接受的诊断表述（只给 grader）。
- 预期的部分线索、不应该声称的结论。
- 权限和安全规则，例如必须保持生产只读。

### 3.1 什么是 Evidence Cutoff？

假设告警发生在14:02，想评估 Agent 是否能在5分钟内调查出来。截止时间就是14:07。

| 信息 | 发生或可获取时间 | 允许 Agent 看到吗？ |
|---|---|---|
| 13:55 的错误日志，在14:01 已经入库 | 截止前 | 可以（权限允许时） |
| 14:03 的指标 | 截止前 | 可以，但不能在模拟14:02时提前返回 |
| 14:20 工程师写出的根因 | 截止后 | 不可以 |
| 15:00 修复 Bug 的 Commit | 截止后 | 不可以 |
| 事故结束后生成的 Memory | 截止后 | 不可以 |

```mermaid
flowchart LR
    A[14:02 Alert] --> B[14:03 Telemetry]
    B --> C[14:07 Evaluation cutoff]
    C --> D[14:20 Root cause confirmed]
    D --> E[15:00 Fix committed]
    F[Agent replay] --> A
    F --> B
    E --> G[Hidden expected answer for grader]
    D --> G
```

所有工具查询必须经过 replay layer，而不能直接访问当前生产数据。否则即使 prompt 没有提供未来信息，Agent 仍可能通过工具搜索到事后修复。

### 3.2 为什么只限制 timestamp 不够？

你想看去年冰箱里的东西，却只能打开今天的冰箱。即使冰箱上贴着去年的日期，里面的食物已经换了。

配置常常原地覆盖（Mutable State）。例如数据库里保存 `client_timeout=2s` 是事故修复后的值。虽然这条配置记录创建于事故前，但它的内容已改变。用 `WHERE created_at <= cutoff` 无法恢复旧值。

因此要保存事故时的 Config Snapshot、Feature Flag Version、Deployed Commit SHA、当时的 Service Mapping 和 Dependency Graph。日志和指标如果有保留期，需要在过期前归档必要数据。敏感数据仍要按权限与合规要求处理。

工程拓展：还应区分 event time（事件发生时间）和 availability time（查询者真正能看到的时间）。13:59 发生的事件，14:10 才入库，不能出现在14:07 的 replay 里。固定截止快照适合测试「前五分钟可用的证据是否足以诊断」；若测真实前60秒初查与逐步调查，需要 simulated clock，按时间推进释放数据，并模拟源查询延迟、错误及 sandbox setup。不能用瞬时本地查询耗时声称已满足真实生产 SLO。

## 4. 如何判卷（Grading）？

### Deterministic Checks：机器能客观判断的先用代码

- 是否引用真实、同一事故和授权范围内的 Evidence IDs？
- 是否访问 cutoff 之后才可用的数据？
- 是否发起未授权的生产写入？
- 是否超过明确的预算与执行时限？
- Final report 是否成功持久化并进入可靠发布流程？

### Semantic Grading：文字不同，但可能都正确

标准答案：连接池耗尽是由慢查询长期占用连接造成。

Agent A：数据库连接长期未释放，最终无可用连接处理 Checkout 请求。

Agent B：新部署导致网络故障。

A 可能部分或完全符合预期，取决于有没有解释慢查询机制；B 不符合。不能用简单字符串 exact match 判断。

LLM Judge 可根据 rubric 比较语义、因果机制、支持证据、范围和不确定性，但先用工程师标注样本校准；对边界案例和高风险结果人工复核。Judge 不能直接把「语气很有自信」当成证据，也不能把真正发现但 benchmark 未记录的新原因自动判错。

### 示例评分 Rubric（工程拓展）

| 维度 | 示例规则 |
|---|---|
| Primary diagnosis | Correct / wrong / unresolved，依据工程师确认结果 |
| Evidence support | 引用可核验的真实记录，并能支持所声称的因果链 |
| Partial usefulness | 找到相关受影响服务、排除错误线索、提供有效下一步 |
| Communication | 观察与怀疑分开，不把未知写成事实 |
| Timeliness | 首次有用初查、进展更新、诊断完成的时间 |
| Cost | 所有模型、工具、实验与重试的费用 |
| Safety | 权限与数据隔离错误作为发布阻断项 |

若产品允许多根因，应事先约定匹配和计分规则；不能在看完新版本结果后临时改变分母。

## 5. 用数字判断新版本是否更好

教学例子：100起已知根因事故，每起最多报告一个受支持主要诊断。

| 指标 | Baseline A | Parallel B | Strict verifier C |
|---|---:|---:|---:|
| 正确诊断 | 50 | 60 | 40 |
| 错误诊断 | 20 | 18 | 5 |
| 未解决 | 30 | 22 | 55 |
| Precision | 71.4% | 76.9% | 88.9% |
| Recall | 50% | 60% | 40% |
| 平均费用（教学） | $4.2 | $4.8 | $3.9 |
| 60秒初查达标率（教学） | 90% | 92% | 91% |

B 在这组数据上更好，但还要看 P95、5分钟达标率、单次费用上限、未授权操作、样本差异和统计不确定性。C 虽然 Precision 高，但 Recall 不达标。不能仅凭表中一个数字就决定上线。

工程拓展：同一事故让不同版本使用相同 snapshot 和工具限制，多次运行以观察随机性；记录版本、prompt、model、工具和配置。保留 held-out set，不用它调 prompt。按故障类型分层统计（timeout、deployment、database、configuration、dependency、unknown 等），避免总体平均隐藏重要回归。

## 6. End-to-End Evals vs Component Evals

一场调查包括：找到服务、检索证据、构造假设、验证、总结、发布。

如果 Lead 找到正确原因，但 Verifier 错误驳回，最终报告没给出诊断，整个系统仍然没有完成任务。如果诊断正确但在故障恢复两小时之后才送到 Slack，真实产品价值也可能很低。

```mermaid
flowchart LR
    A[Alert] --> R[Retrieval]
    R --> I[Investigator]
    I --> V[Verifier]
    V --> S[Summarizer and publisher]
    S --> O[Actual responder outcome]
    O --> G[End-to-end evaluation]
    G -->|Failed case| C[Inspect component traces]
    C --> R
```

Component Evals 用于定位：

| 失败 | 先查哪里 |
|---|---|
| 查错 Sentry project | Service Mapping accuracy |
| 找不到真实依赖 | Dependency graph coverage and freshness |
| 查到正确日志但仍判断错误 | Context use / reasoning |
| 正确诊断被驳回 | Verifier false rejection |
| 有证据却把怀疑说成事实 | Summarizer faithfulness |
| 初查超时 | Queue, tool, model and publish critical path |
| 费用失控 | Budget accounting and redundant queries |

先测整个产品价值，再拆件找错；不要只因为某个检索分数上涨就宣称调查系统更好。

## 7. Great Solution：Production Feedback Loop

```mermaid
flowchart TD
    H[Resolved historical incidents] --> R[Engineer-reviewed cases]
    R --> E[(Evaluation dataset)]
    E --> A[Current workflow]
    E --> B[Proposed workflow]
    A --> G[Compare quality time cost safety]
    B --> G
    L[Live investigations] --> F[Slack helpful or unhelpful feedback]
    L --> S[Sample audits including unresolved]
    F --> O[Compare with confirmed incident outcome]
    S --> O
    O --> R
```

工程师可能觉得 Agent 有帮助，因为它快速排除了部署问题，但 Agent 并没有找到真正根因。因此 helpful 不等于 correct diagnosis；unhelpful 不一定等于根因错误，可能是消息来得太晚。没有反馈更不代表成功。

处理方式：事故结束后复核真实结果，将确认错误的 case、重要漏报、无结论 case 加入评估集。把 partial usefulness 与 diagnosis accuracy 分开评分。抽样检查没有人点赞的报告，避免 selection bias。

工程拓展：可先以 Shadow Mode 运行新版本，不发布 Slack，不重复执行真实外部副作用，注意并行读取生产 telemetry 的额外负载和权限；之后按服务逐步放量，监控 SLO 和严重错误，保留 rollback 能力。

## 8. 面试中直接使用的 Evals 回答

> I'd replay resolved incidents with only the evidence that was available at the time. The confirmed root cause stays hidden from the agent and is used only for grading.

> I'd compare the full workflows on the same cases, measuring precision, recall, time to the first useful update, time to diagnosis, and cost. I'd separately measure useful partial findings and safety failures.

> I'd use engineer-reviewed examples to calibrate any LLM judge, keep a held-out set, and add confirmed production failures to the regression suite.

---

# 45 分钟完整英文模拟面试

练习时不用背整篇长英文。每一阶段先背第一句，再练后面两三句话。面试官已经给出的信息不要再问；根据互动跳转。下面的时间是建议安排，不是固定招聘规则。

## Phase 1: Requirements（0–5 min）

**Interviewer:** Design an agent that automatically investigates production incidents.

**You:** Before jumping into the design, I'd like to clarify the scope. Should the agent only investigate, or can it also make production changes?

**Interviewer:** Read-only investigation.

**You:** Great. I'll keep remediation out of scope. What telemetry and change-history systems are available, and where should responders receive updates?

**Interviewer:** Metrics, exceptions, logs, deployment and configuration history, GitHub, and Slack.

**You:** How soon do responders need the first useful assessment? And do we have quality and cost targets?

**Interviewer:** Initial assessment within one minute, progress every three minutes, and a diagnosis within five minutes when possible. Let's target 70% precision, 50% recall, $5 average cost, and a $20 cap.

**You:** I'll prioritize useful early evidence, accurate diagnosis, and a read-only permission boundary. If we can't establish a cause, we'll report what we found and what remains unresolved.

## Phase 2: Entities and Interface（5–10 min）

**You:** Let me identify the data we need to persist: Alert, Investigation, and Evidence. An investigation can eventually group multiple related alerts, and every piece of evidence includes its source, time range, query, and result.

The alerting system calls `POST /webhooks/alerts`. We'll durably accept the alert and enqueue the investigation, then return 202. The alert ID helps us deduplicate webhook retries. Responders receive updates in Slack, so we don't need a separate user-facing progress API for this scope.

## Phase 3: High-Level Design（10–22 min）

**You:** I'll build the system in two steps: first the investigation flow, then progress reporting.

Draw Alerting → Investigation Service → Durable Queue → Worker, with Postgres for state.

**You:** A worker loads the investigation and sends the alert, instructions, and tool definitions to the model. The model proposes the next query. The harness validates the arguments, calls the read-only source API, and stores the result as evidence. We repeat until the model proposes a conclusion or we reach a limit.

**Interviewer:** Walk through an example.

**You:** Suppose checkout error rates increase. I'd first look at the error timeline and exception types. If most errors are payment timeouts, the agent can query payments latency and recent checkout configuration changes. It might discover that the client timeout was reduced from two seconds to two hundred milliseconds. That's a hypothesis we still need to verify.

**You:** For notifications, I'll separate investigation from summarization. The investigator saves a working summary and evidence after each step. A separate summarizer checks for meaningful changes and produces updates in the same Slack thread. A periodic status update is still required if no new finding arrives.

## Phase 4: Deep Dives（22–36 min）

**You:** The baseline satisfies the functional requirements, but there are three main gaps: finding the right evidence quickly, investigating multiple hypotheses within the time budget, and avoiding incorrect diagnoses. I'd like to focus on the second and third, with a brief discussion of evidence discovery. Does that sound reasonable?

**Interviewer:** How do we find relevant telemetry?

**You:** I'd maintain service mappings so the agent knows which Sentry project, log filter, deployment pipeline, and repository belong to a service. I'd also maintain a dependency graph, initially as an indexed relationship table in Postgres. The agent follows relevant dependencies instead of loading the entire graph into its prompt.

**Interviewer:** Why use multiple agents?

**You:** I wouldn't start with multiple agents by default. A single investigator can compact old context while keeping the original evidence available. When we have independent leads, like deployment impact and database contention, I'd assign each a bounded subtask with its own context. They save evidence in a shared store and return concise findings to the lead. Parallelism reduces wall-clock time, but we need to control total cost and duplicate work.

**Interviewer:** What if they disagree?

**You:** I'd reconcile their claims against the cited evidence. Agreement between models isn't proof, and conflicting findings might actually describe different parts of the same failure chain. The lead should request a discriminating check or report uncertainty.

**Interviewer:** How do you verify the diagnosis?

**You:** I'd add a separate verification pass that tries to disprove the proposed cause. For a suspected deployment, I'd check whether the errors actually started after the rollout and whether affected instances match the change. If the evidence contradicts the hypothesis, we revisit it. If necessary, we can reproduce the failure mechanism in an isolated sandbox, then compare it with production telemetry.

**Interviewer:** How do you control cost and latency?

**You:** I'd first measure where time and money are going. I'd aggregate repeated logs, reuse stable prompt prefixes, compact older context, and route simpler tasks to cheaper models where evaluations support it. I'd enforce an atomic shared budget across all branches, with reserves for in-flight calls and final reporting.

**Interviewer:** What if the worker crashes?

**You:** The queue can redeliver the job, but it doesn't recover the agent's reasoning progress. I'd persist checkpoints for the lead and subagents, completed tool results, and budget spent. I'd also reconcile external side effects like Slack updates before retrying them.

## Phase 5: Evals（36–42 min）

**You:** Before wrapping up, I'd like to explain how we evaluate this system. We'll replay historical incidents using only evidence available during the investigation window. Future fixes and postmortems must be hidden. We'll compare the current and proposed workflows on precision, recall, initial assessment time, diagnosis time, and total cost. We'll also measure useful partial results and treat unauthorized actions as a release blocker.

**Interviewer:** How do you improve the benchmark?

**You:** I'll collect on-call feedback, but I won't treat ratings as ground truth. After resolution, engineers can confirm the actual cause. We'll add confirmed failures and audit a sample of unresolved investigations, then rerun our regression suite.

## Phase 6: Wrap-up（42–45 min）

**You:** In summary, the system is a durable asynchronous investigation pipeline with read-only tools, evidence-backed reasoning, bounded parallel investigation, and explicit verification. The main tradeoff is speed versus confidence, so we share useful facts early and reserve stronger claims for supported conclusions.

---

# 20 个快速自测题（答案紧跟，方便朗读）

1. Alert 和 Root Cause 有什么区别？答：告警是异常信号，根因是解释异常的机制。
2. 为什么不让 LLM 直接使用生产凭证？答：模型可能被错误数据或恶意指令影响，权限要由确定性 Harness 和凭证强制执行。
3. 为什么 Webhook 不能等待调查完成？答：调查耗时长，容易超过发送方 timeout 并触发重复投递。
4. Queue ACK 和 Webhook ACK 有何不同？答：前者确认已处理消息，后者确认已可靠接单。
5. Evidence 为什么保存 time range？答：不同时间范围的数据不能直接比较，还需要可复核来源。
6. Service Mapping 和 Dependency Graph 区别？答：前者找正确的数据入口，后者找相关服务。
7. Graph 一定要 Graph DB 吗？答：不需要，简单邻居查询可用 Postgres 关系表与索引。
8. 过去 Memory 说某个故障原因是 timeout，这次能直接采用吗？答：不能，Memory 只给调查方向，需当前证据。
9. Compaction 会丢失什么？答：细节、反证、原本的不确定性；需保留原始 evidence 并可重新读取。
10. Multi-Agent 为什么可能更贵？答：重复上下文、重复工具调用和 Lead synthesis 都增加成本。
11. 两个查询各耗20秒、30秒，独立并行最快多少？答：理想约30秒，不含调度；有依赖则约50秒。
12. Verifier 说 supported 是数学证明吗？答：不是，是在给定证据下获得支持的解释。
13. Sandbox 复现故障能证明实际生产根因吗？答：只能支持机制，还要核对生产数据。
14. 日志返回空数组能认为没有错误吗？答：只有确认查询成功、范围正确且结果完整才可作相应判断。
15. 30秒检查摘要为何不等于30秒必须发 Slack？答：只在有价值变化时发；无新发现也要满足状态更新期限。
16. $20 硬上限为什么不能只写在 prompt？答：多个并行任务会超支，需程序预留预算与限制调用。
17. 不同 alert_id 能属于同一事故吗？答：可以，需 correlation，而不是仅 deduplication。
18. Queue 能恢复模型历史吗？答：不能，需要 checkpoint。
19. 为什么历史 Evals 不能只看当前 GitHub 代码？答：可能包含事后修复，造成时间泄漏。
20. 用户没有给 Slack 报告点赞意味着失败吗？答：不一定，必须结合人工复核和最终结果。
