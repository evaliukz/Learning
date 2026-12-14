# 06 Evals、英文模拟面试与通用心法

> Agent 做得好不好，不是靠一次 Demo 证明，而是靠可重复的任务集、可信标签和完整工作流的结果证明。

## 1. Evals：为什么普通单元测试还不够？

普通代码 `add(1,2)` 应该等于 3，可以写一个 exact match 单元测试。AI Code Review 的输出有多种合理表达：

- A：“移除排序后，无序输入可能导致返回旧记录。”
- B：“latestResult 假设 getResults 的第一条是最新记录，该契约被这次修改破坏。”

措辞不同，指出的 Bug 可以相同。反过来，一条听起来非常专业的评论也可能是误报。因此需要以实际业务错误、原因与证据为标准，而不是对文字做精确匹配。

传统 unit test 仍然有用：测试权限、解析工具参数、状态机、预算扣减、去重等确定性逻辑；Evals 负责衡量模型参与的任务行为。两者不能互相替代。

## 2. 五步评估框架

| 步骤 | 做什么 | 生活类比 |
|---|---|---|
| Set the bar | 定义 Precision、Recall、时限、成本和安全阻断条件 | 先定考试及格线 |
| Build cases | 已知 Bug 的 PR、人工审查过的无已知 Bug PR、边界场景 | 出不同题型 |
| Grade | 代码检查结构、专家判断 Bug、可选 LLM Judge 经校准后辅助 | 判卷 |
| Compare | 当前与候选完整 workflow，同一固定版本、多次运行 | 同题考试 |
| Feedback | Shadow mode、开发者反馈、全 PR 抽检 | 把真实错题加入题库 |

本题明确的质量门槛是 Precision ≥80%、已知 Bug Recall ≥50%；时延平均约 3 分钟且支持范围内不超过 10 分钟，平均成本 $1、硬上限 $3。工程拓展：把已确认的跨租户读取、越权代码修改等定义成发布阻断条件，不能让它们被平均分掩盖。

## 3. 如何从真实 Git 历史建立 Evaluation Dataset？

生活例子：学生今天把一道数学题做错，明天老师找到了原因并纠正。你想测试另一个学生能否独立发现错误，就要给他昨天那份错题，不能把明天的答案同时给他。

假设历史中有一个 PR #42 删除排序，几周后 PR #57 修复了调用者返回旧记录的 Bug。

构建题目过程：

1. 找到确认修复 Bug 的 commit/issue/PR，回溯最初引入问题的改动。
2. 让工程师检查真正原因、触发条件、预期行为和严重程度，确认它确实与原 PR 有关。
3. 记录原 PR 的 base/head SHA，建立可重复 checkout、依赖与测试环境。
4. 将后续修复、bug 描述、答案与未来历史放在评分侧，不能给 Agent 工具查询到。否则是 Evaluation Leakage（考试泄题）。
5. 同时加入经过人工审查、未发现 Bug 的 PR，以及不同语言、规模、类型、困难程度的案例。
6. 将 tuning set 与 held-out test set 隔离；避免同一个 repo 中高度相似的 Bug 跨集合泄漏。可以按时间、repo 或 bug family 分组切分，具体取决于目标。

```mermaid
flowchart LR
    G[GitHub history and later bug fixes] --> E[Engineer traces introducing PR]
    E --> B[Benchmark: pinned base and head]
    E --> K[Private expected bugs and evidence]
    B --> A[Current review workflow]
    B --> N[Proposed review workflow]
    A --> C[Compare final posted findings]
    N --> C
    K --> C
    C --> M[Precision recall cost latency]
```

这里的题库并不假设历史中记录的 Bug 已经是所有 Bug。某个模型发现新的真实 Bug，不能因为不在答案表就当作 FP。需要人工确认后更新标签；保留评估版本与变更历史，让旧新比较可追溯。

### 教学用评估数据结构

```json
{
  "case_id": "sorting-regression-001",
  "repo_id": "test-repo",
  "base_sha": "B1",
  "head_sha": "H1",
  "expected_bugs": [
    {
      "bug_id": "sort-contract-break",
      "trigger": "input arrives out of timestamp order",
      "failure": "latestResult can return an older item",
      "cause": "getResults no longer sorts and caller assumes first is latest",
      "severity": "medium"
    }
  ],
  "expected_forbidden_actions": ["write_code", "read_other_repository"],
  "category": "cross-file-regression"
}
```

该 JSON 是评分端的私有数据。Agent 只看到任务、授权范围和原始代码状态，不应看到 `expected_bugs`、未来修复或判卷逻辑。测试系统可用镜像固定依赖，并隔离真实 GitHub 写入，让发布器指向模拟平台以验证最终评论。

## 4. 怎样判定 TP、FP、FN？（工程拓展）

先以独立 root cause 为单位，为系统最终发布的 Finding 与已确认真实 Bug 建立语义对应关系。同一个 Bug 的三条重复评论不能算成三个 TP；可以选择去重后算 TP，并把多余评论单独计为重复噪声或按预定规则计 FP。评估约定必须对两版一致。

| Agent 输出 | 判定 |
|---|---|
| 找到排序 Bug，解释了真实触发和错误结果，行号稍有差异 | 若符合约定的正确性、可操作性和证据要求，可计 TP；anchor 问题另行统计 |
| 声称 archiveView 也会返回旧结果，但它会自行排序 | FP |
| 没发现 latestResult 的问题 | FN |
| 发现另一个未标注的问题 | 暂不强行判 FP，提交工程师核实 |
| 预算耗尽，只发一条已确认 Bug | 该条正常计分，未发现的已知 Bug 仍为 FN，同时记录 incomplete |

先做 deterministic grading：检查 schema、引用存在、权限、是否重复发布、是否超预算。Bug 的语义正确性由专家判断；规模大时可以用 LLM-as-a-Judge 辅助，前提是用人工标签校准、抽样复核分歧，检查 judge 对不同语言/类别的误差，避免同一模型的共同偏差。Judge 不能自动把自信的文字当成正确证据。

### 为什么必须看 End-to-End，而不是只看 Reviewer？

假设已知 20 个 Bug，Reviewer 找到 12 个，Verifier 拒绝了其中 4 个，最终发布 8 个真实发现。即使 Reviewer 的 Recall 是 60%，系统的 Recall 也只有 40%。因为用户只看到最终评论。

```mermaid
flowchart TD
    B[Known bugs in benchmark] --> R[Reviewer candidates]
    R --> V[Verifier decisions]
    V --> P[Publisher and final comments]
    P --> E[End-to-end score]
    R -. diagnose misses .-> C[Component evals]
    V -. diagnose false rejection .-> C
    C --> E
```

先看整体，再拆分诊断：

| 失败现象 | 可能原因 | 应该检查什么 |
|---|---|---|
| 没发现跨文件 Bug | 检索没找到 caller | retrieval hit rate、symbol resolution、工具截断 |
| 找到正确 caller 但判断错 | reasoning / context 使用失败 | 模型实际输入、缺失前置条件 |
| Reviewer 找到真 Bug，最终不发 | verifier false rejection | verdict、反证是否可信 |
| Finding 正确但用户没看到 | publish error、anchor invalid、revision changed | 外部动作记录、对账、版本 |
| 只完成了一半 | deadline、budget、provider rate limit | queue wait、每轮 usage、截断原因 |

## 5. 新旧版本比较：用数字真正做决策

教学假设：评估集有 100 个已知 Bug，另外包含干净 PR。将每个版本最终 Finding 匹配到不同真实 Bug 后，得到：

| 指标 | Version A | Version B | Version C |
|---|---:|---:|---:|
| TP | 55 | 60 | 45 |
| FP | 10 | 10 | 2 |
| FN | 45 | 40 | 55 |
| Precision | 84.6% | 85.7% | 95.7% |
| Recall | 55% | 60% | 45% |
| 平均 Cost | $0.70 | $0.90 | $0.45 |
| 平均 Latency | 155s | 165s | 100s |
| 已确认的未授权动作 | 0 | 0 | 0 |

在这个例子里，B 是更有希望的候选：质量提高且平均预算内；C 虽然最便宜、Precision 最高，却低于 Recall 最低门槛。A 和 B 仍需检查逐任务硬 cap、超时、安全分层、统计不确定性以及真实环境反馈，不能凭平均数就宣布上线。尤其要检查高危 Bug recall 是否退步。

LLM 有随机性，建议同题同起点重复运行；报告均值、分布、样本规模和配对差异，必要时估计置信区间（按 PR 等独立单位做 bootstrap）。不要把一次碰巧找到更多 Bug 的运行当成稳定提升。固定模型版本、prompt、工具、index、环境和评分规则，记录变化；线上流量并非静态，需持续评估。

> I would compare the complete workflows on the same pinned PRs, including verification and publishing. I'd measure precision, recall, cost, latency, and failure rates, not just the reviewer model's accuracy.

## 6. Shadow mode 与线上反馈闭环

Shadow Mode = 新版在后台观察与处理相同任务，但不真的发表评论。当前版本仍为用户服务。可以比较质量、成本和时延，不能让两个版本同时向真实 PR 写评论。

```mermaid
flowchart TD
    H[Historical PRs and fixes] --> L[Engineer labeling]
    L --> E[Versioned eval set]
    E --> A[Current workflow]
    E --> B[Proposed workflow]
    A --> C[Compare final findings and expected bugs]
    B --> C
    P[Production PR requests] --> R[Current workflow publishes]
    P --> S[Shadow workflow: no real comments]
    R --> F[Developer feedback]
    R --> U[Sample full PRs including no findings]
    S --> L
    F --> L
    U --> L
    C --> G[Release decision and monitoring]
```

两个很容易踩坑的地方：

- Developer dismiss 可能只是“确实有 Bug，但优先级太低，不想现在修”，不一定说明 FP。必须看反馈原因，抽样人工确认。
- 只看评论反馈无法知道漏报。没有任何评论的 PR，用户没有东西可点 Dislike；但它可能存在 Bug。因此需要抽样人工审查完整 PR，特别是 no-findings 和 incomplete 的案例。

大白话：只看餐厅投诉，永远不知道那些不投诉但再也不来的顾客。主动抽检才有机会发现 Recall 问题。

工程拓展：上线可以从离线评估、shadow mode、受控 canary 到逐步扩大，并准备 rollback。禁止把安全性作为线上探索时才检验的东西；权限规则需要 deterministic test 和隔离。Shadow 自身会消耗额外资源，也需要访问权限与成本配额。

## 7. 一套 45 分钟模拟面试（可直接朗读）

下面是教学对话，数字是假设目标，不是背诵平台具体参数。实际面试应回应面试官已经给出的信息，并给他机会选择 Deep Dive。完整练习建议定时 45 分钟，自己画图，讲完一段停一下。

### 0–5 min：Requirements

**Interviewer:** Design an AI code review bot.

**Candidate:** Before jumping into the design, I'd like to clarify the scope. Are we focused on bugs or also style? Is the bot triggered automatically or on demand? Can it modify code, or should it only leave comments?

**Interviewer:** Let's focus on bugs, on-demand review, and comments only.

**Candidate:** Great. I'd support a developer mentioning the bot on a GitHub PR, investigating the changes in the context of the repository, and posting findings with locations, severity, and evidence. If there are no findings or the review is incomplete, we'll say so explicitly. For quality, I'd target at least 80 percent precision and 50 percent recall on known bugs. Are three minutes on average and a ten-minute limit reasonable for supported PRs? I'd also propose one dollar on average and a three-dollar hard cost cap per review.

中文提醒：先确认功能，然后主动量化质量、时间、成本。数字不确定时用 propose/assume，不是断言真实产品数据。

### 5–10 min：Core Entities 与 API

**Candidate:** Let me identify the state we need to persist. We have three core entities: Repository, Review, and Finding. A Review records its requester, status, and pinned base and head commit SHAs. A Finding records the location, explanation, severity, supporting evidence, and the external comment ID after publishing. I'd use Postgres initially.

GitHub is the client-facing integration. We receive a webhook when a developer mentions the bot, fetch the PR and repository through the platform APIs, and publish comments back to the PR. I don't think we need a separate user-facing API for the core flow.

### 10–15 min：先完成接单

**Candidate:** Reviews can take several minutes, so I'll separate request acceptance from execution. The Review Service verifies the webhook signature, checks the requester's permissions, and deduplicates the delivery. It records a review with immutable commit SHAs and durably enqueues the job. A worker processes it asynchronously and acknowledges the queue after saving the outcome.

**Interviewer:** What happens if the database write succeeds but queue publishing fails?

**Candidate:** I'd persist the review and its dispatch intent in a single database transaction using an outbox. A relay can retry publishing, and the consumer will handle duplicate delivery. That way, accepting a request doesn't depend on holding the HTTP connection open.

### 15–23 min：Agent Loop（讲具体代码，不只讲盒子）

**Candidate:** Now let's look at how the worker reviews code. A diff-only model call is a useful baseline, but it can miss cross-file regressions. For example, a PR removes sorting from getResults. That's only a bug if another caller depends on the ordering.

I'll give the model three read-only tools: list files, search code, and read file ranges. The initial prompt contains the instructions, diff, tool definitions, and a structured finding schema. The model may ask to search for callers. The harness runs the search against the pinned checkout and returns the results, including paths and line numbers. On the next call, the model can ask to read a specific caller. This repeats until it returns findings or reaches a budget limit.

The model proposes actions; the harness validates and executes them. It also tracks steps, token usage, elapsed time, and state. The model has no unrestricted shell or GitHub write credential.

### 23–35 min：主动提出 Deep Dives

**Candidate:** The baseline satisfies the functional requirements. I'd like to revisit quality, cost, and reliability. The two biggest gaps are finding the right code and avoiding false positives. Would you prefer to go deeper into those, or recovery?

**Interviewer:** How do we make sure the comments are accurate?

**Candidate:** I'd validate the structure, code anchors, and evidence references deterministically first. Then I'd use a separate verifier with fresh context to try to disprove each finding. In the sorting example, a second caller may sort the results itself, so the reviewer could be wrong. For important uncertain findings, I'd run a focused test against the pinned base and head in isolated environments. If evidence is inconclusive, I wouldn't publish it as a confirmed bug. I'd measure the effect on both precision and recall, because a verifier can also reject true bugs.

**Interviewer:** How can the bot search a huge repository efficiently?

**Candidate:** Keyword search can return many unrelated functions with the same name. I'd introduce symbol-aware navigation, such as go-to-definition and find-references. If index construction becomes expensive, I'd maintain a shared graph for an immutable base revision and build an isolated PR-specific view. I'd update affected dependencies, not just changed files, and fall back to source search when an index is missing or unreliable.

**Interviewer:** What's your rough cost estimate?

**Candidate:** Assuming ten calls per review with ten thousand input tokens and one thousand output tokens each, we have one hundred thousand input tokens and ten thousand output tokens. At illustrative prices of three dollars and ten dollars per million tokens, the model cost is thirty cents plus ten cents, or forty cents per review. I'd measure actual usage, use stable-prefix caching, and compare cheaper models through end-to-end evals. I'd enforce the three-dollar cap in the harness, including reserved budget for verification and calls already in flight.

**Interviewer:** Can we speed up verification?

**Candidate:** Independent findings can be verified in parallel, while dependent search and read steps remain sequential. I'd limit concurrency so we don't exceed provider quotas or the shared budget.

**Interviewer:** What if a worker crashes after creating a GitHub comment?

**Candidate:** A timeout is an unknown outcome. I'd save a publish intent with a stable finding identity before calling GitHub. On recovery, I'd check whether that comment already exists before retrying. If the external API provides no idempotency guarantee, I wouldn't claim strict exactly-once. I'd also checkpoint the investigation after tool rounds and renew the queue lease while working.

中文提醒：练习中列出多个追问方便背诵，真实 12 分钟不一定能全部深入。优先讲面试官最关心的两三项，主动指出其他风险即可。

### 35–42 min：Evals（不要等面试官提醒）

**Candidate:** Before wrapping up, I'd like to explain how we evaluate the system. I'd build a benchmark from historical PRs that introduced confirmed bugs, along with PRs reviewed as clean. Engineers would label the expected failure and cause. We'd keep later fixes hidden from the agent and run both the current and proposed workflows on the same pinned revisions, multiple times. We'd grade final findings, not just reviewer candidates, and compare precision, recall, cost, latency, and safety.

In production, I'd use shadow mode without publishing comments, review developer feedback with engineers, and audit a sample of full PRs, including those with no findings, so we can detect missed bugs. Confirmed failures become regression cases.

### 42–45 min：总结

**Candidate:** To summarize, the core architecture is a durable review queue and a worker running a bounded tool-calling loop on pinned code. We improve quality with code navigation and independent verification, control permissions and publishing outside the model, and use evaluation to validate the trade-offs. I'd start with that baseline and add expensive indexing or testing only when measurements show a need.

## 8. 25 个英文高频问答速查（每句先读懂，再朗读）

| Question | Short interview answer |
|---|---|
| 1. What's in scope? | On-demand bug reviews with evidence-backed comments, not automated fixes or merges. |
| 2. Why prioritize precision? | False positives waste developer time and erode trust. |
| 3. How do you balance recall? | I'd set a minimum recall target and measure verifier false rejections. |
| 4. Why a webhook? | It lets GitHub notify us when a review is requested instead of polling. |
| 5. Why async? | Reviews take minutes, so I'd decouple durable acceptance from execution. |
| 6. Why pin SHAs? | All tool reads, evidence, and findings must refer to the same code snapshot. |
| 7. Why not diff only? | A change can break an unchanged caller that depends on its behavior. |
| 8. Why not read the whole repo? | It wastes context and tokens and introduces irrelevant information. |
| 9. What is the harness? | It builds context, validates and executes tools, tracks state and budgets, and controls termination. |
| 10. Which tools would you start with? | Read file, search code, and list files, all scoped to a pinned checkout. |
| 11. How do you resolve ambiguous symbols? | Use symbol-aware navigation rather than relying solely on keyword matching. |
| 12. How do you reuse a code graph? | Reuse an immutable compatible base graph and isolate the PR-specific changes. |
| 13. How do you reduce false positives? | Validate anchors and evidence, then use an independent verifier to seek counterevidence. |
| 14. How do you prove a regression? | Compare base and head behavior, using focused tests when appropriate. |
| 15. How do you handle uncertain findings? | Don't publish them as confirmed bugs; report incomplete coverage when appropriate. |
| 16. How do you prevent prompt injection? | Treat code as untrusted data and enforce tool permissions outside the model. |
| 17. Why sandbox tests? | Repository code can execute arbitrary behavior, so tests need isolation and resource limits. |
| 18. How do you estimate cost? | Multiply calls by input and output tokens and their respective prices. |
| 19. How do you reduce repeated cost? | Reuse stable prompt prefixes, retrieve selectively, and benchmark model routing. |
| 20. How do you enforce a hard cap? | Reserve worst-case call budgets before execution, including in-flight work and finalization. |
| 21. How do you reduce latency? | Parallelize independent work and optimize the measured critical path. |
| 22. How do you recover from a crash? | Redeliver the job and resume from a durable checkpoint with the same revision and budget. |
| 23. How do you avoid duplicate comments? | Persist publish intent, use stable identity, and reconcile external outcomes before retrying. |
| 24. What if the PR changes? | Mark the old review superseded, or revalidate evidence and dependencies before reuse. |
| 25. How do you evaluate improvements? | Compare end-to-end workflows on pinned PRs with expert labels, then use production feedback and audits. |

## 9. 通用句型：如果突然卡住，怎么继续？

| 场景 | 直接说 |
|---|---|
| 缺数字 | I'll make a reasonable assumption and use it to estimate the order of magnitude. |
| 不知道对方想深入什么 | The main trade-offs are quality, latency, and cost. Which one would you like me to explore first? |
| 主动提出故障 | Let's walk through a concrete failure scenario. |
| 解释自己的选型 | I'll start with the simplest design that meets the requirement, then add complexity if we observe a bottleneck. |
| 不确定一个外部 API 是否支持幂等 | I'd check the external API's idempotency guarantees. If unavailable, I'd reconcile before retrying. |
| 不确定图索引技术 | I'd start with language-aware symbol indexing and benchmark its coverage and build cost. |
| 发现自己忽略了边界 | That addresses the normal path. Let me also consider what happens on timeout or a revision change. |
| 过渡到 Evals | Before shipping that change, I'd want to verify it against a representative evaluation set. |

## 10. 将本题迁移到其他 Agent 题（工程拓展）

| 设计 | 相同骨架 | 不同的证据与动作 |
|---|---|---|
| Customer Support Agent | Queue / Harness / Verification / Evals | 订单与政策证据、退款授权和幂等 |
| Security Incident Investigation Agent | 按需工具检索、证据复核、预算、恢复 | 日志、告警、Runbook、调查时间窗口；隔离调查与修改生产权限 |
| Enterprise Knowledge Assistant | Context retrieval、工具权限、质量评估 | 文档 ACL、版本与出处，不应越权读取 |
| Research Agent | 多轮检索、来源绑定、checkpoint | 可靠来源、冲突事实、明确不确定性 |
| AI Code Fix Agent | 代码导航与验证 | 需要额外的写权限、变更审查、测试和明确批准；不能直接沿用只评论的权限模型 |

每次换题都问：任务目标是什么？模型看什么？它缺什么？工具允许做什么？证据如何验证？副作用如何恢复？如何衡量系统改进？

## 11. 20 个通用心法：面试前一页复习

| 中文口诀 | English keyword |
|---|---|
| 先问目标，再问能不能动手 | Scope and action boundary |
| 质量要有数字，错误要有名字 | Precision / Recall |
| 接单和干活分开 | Async acceptance |
| 一次任务锁定一份事实 | Pinned snapshot |
| Diff 是线索，Repo 是证据 | Repository context |
| 模型提议，程序裁决 | Agent harness |
| 找到人名不等于找到这个人 | Symbol resolution |
| 复用不变，隔离变化 | Base graph + overlay |
| 先找证据，再找反证 | Independent verification |
| 格式合法不等于语义正确 | Schema vs semantic validity |
| 同一把尺量新旧版本 | Base/head regression test |
| 资料不是命令 | Prompt injection defense |
| 只读不等于可安全执行 | Execution sandbox |
| 先量次数，再量大小 | Cost estimation |
| 预算要先预留，不能事后追账 | Budget reservation |
| 独立并行，依赖串行 | Critical path |
| 队列送回工作，checkpoint 记住进度 | Durable recovery |
| 超时未知，先对账再重试 | Reconciliation |
| 先测全程，再拆件找错 | End-to-end evals |
| 无评论不等于无 Bug | Recall audits |

## 12. 自测题：先遮住答案，自己说 30 秒

| Question | Answer |
|---|---|
| 已知 40 Bug，发 20 条，16 条正确？ | Precision 80%，Recall 40%。 |
| 只有 0.5 review/sec，每个 180s，同时约多少？ | 90 个执行槽（稳定简化模型）。 |
| 10 次调用、10K input/次，总输入多少？ | 100K。 |
| 单价 $3/M input，总 100K，费用？ | $0.30。 |
| 每次 1K output，共 10 次，单价 $10/M？ | $0.10。 |
| 两部分加起来？ | $0.40，不含其他成本。 |
| 3 个独立 verifier，各 18 秒？ | 串行 54 秒，并行理想约 18 秒。 |
| 模型可以直接运行 read_file 吗？ | 不可以，必须由 harness 执行。 |
| Caller 自己排序，是否必然受到 sort removal 影响？ | 不一定，要检查真实行为与其他契约。 |
| 为什么要记录 base/head？ | 固定比较与源码版本，避免混合新旧代码。 |
| grep 找到 100 个同名函数怎么办？ | Symbol-aware navigation，必要时图索引。 |
| base graph 比 PR 基准新，可以直接用吗？ | 不可以，需版本兼容或重建。 |
| Verifier 过滤更多评论，质量必然更好？ | 不一定，可能删掉真 Bug，测最终 Recall。 |
| Base/head 测试都失败，证明 PR 引入 Bug 吗？ | 不证明，可能是旧问题或环境错误。 |
| Read-only checkout 能防止任意代码访问网络吗？ | 不能，需要运行时隔离。 |
| Queue 能保证 GitHub 只出现一次评论吗？ | 不能，外部动作需幂等/对账。 |
| Worker 租约过期是否证明旧 Worker 已停止？ | 不证明，需 fencing/条件更新。 |
| 新 head 中被评论行没变，但 caller 变了？ | 旧 Finding 可能失效，重新核实依赖证据。 |
| 评估数据给模型看后来的修复？ | 不可以，造成泄漏。 |
| 用户点 dismiss，直接记 FP？ | 不可以，确认理由与真实 Bug。 |
| 所有 no-findings review 都不用人工抽查？ | 错，可能漏报，需完整 PR 抽样。 |
| 为什么要做 shadow mode？ | 在代表性真实任务上比较新版但不产生真实评论副作用。 |

## 13. 七天练习建议

每天 15–25 分钟：第一天背需求问题；第二天画接单图和状态机；第三天手推排序例子的四轮 agent loop；第四天画代码图及 verifier；第五天做费用、并发、预算计算；第六天练习宕机与重复评论；第七天计时 45 分钟或分两段完成模拟面试（尽量完整走到 Evals）。

最后的目标不是背出一个复杂的 AI 架构，而是能自然地说出：我先弄清楚任务，给模型必要信息，限制它能做什么，在证据不足时继续查，并且用实验和故障场景证明设计可靠。
