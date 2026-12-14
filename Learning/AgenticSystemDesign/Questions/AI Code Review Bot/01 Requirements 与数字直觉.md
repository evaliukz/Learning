# 01 Requirements：先问目标，再决定架构

## 1. 面试官说 Design an AI Code Review Bot，第一句话说什么？

> Before choosing an architecture, I'd like to clarify what the bot should review and what actions it is allowed to take.

接下来选最影响设计的三个问题，不要像问卷一样全部问完。

| 需求 | 英文问法 | 为什么重要 |
|---|---|---|
| 检查 Bug 还是风格？ | Are we focused on bugs, or should we also cover style and maintainability? | 风格通常可由 Linter 解决，Bug 需要跨文件证据 |
| 如何触发？ | Is the review triggered automatically or only when a developer requests it? | 每次 push 都运行会显著增加任务量和重复工作 |
| 能不能改代码？ | Can the bot modify code, or should it only leave comments? | 修改、批准和合并需要更严格授权和验证 |
| 多大 PR？ | What's the largest PR we need to support? | 决定上下文预算、索引与并行策略 |
| 质量标准？ | What precision and recall would be acceptable? | 决定复核成本和报告阈值 |
| 等多久、花多少钱？ | What's the turnaround and cost budget per review? | 决定模型档位、步数、测试范围 |
| 仓库访问范围？ | Should the bot be limited to the repository it is reviewing? | 决定租户隔离和凭证 Scope |

如果没有明确数字：

> I'll propose a few concrete targets so we can make engineering trade-offs. We can adjust them if needed.

## 2. Functional Requirements：只做最重要的事

本练习选择 GitHub PR 上按需触发的 Bot，使用已有模型 API。

| In scope | Out of scope |
|---|---|
| 开发者通过 @review-bot 请求审查 | 每次 push 自动审查 |
| 分析 PR 引入的真实 Bug，考虑整个 Repo 的相关调用关系 | Style、Formatting、Lint |
| 发布带位置、解释、Severity 和 Evidence 的评论 | 自动修复、提交代码、Approve 或 Merge |
| 明确报告未发现问题或未完成 | 设计 GitHub 自身、模型训练 |

“只发表评论”并不意味着完全 Read-only。读取代码是 read-only；向 GitHub 写评论是外部 Side Effect。没有写仓库或合并权限，仍要限制评论权限、处理重复评论与越权。

## 3. Non-functional Requirements：质量是第一位的

这里使用具体教学目标，不是所有代码审查产品都必须达到这些数字。

| Priority | Target | 意味着什么 |
|---|---|---|
| Quality | Precision ≥ 80%；已知 Bug 的 Recall ≥ 50% | 大部分评论可信，同时不能漏掉绝大多数 Bug |
| Turnaround | 平均约 3 分钟，支持范围内最多 10 分钟 | 有时间检索与验证，但不能无休止探索 |
| Supported size | ≤50 个文件且 ≤5,000 changed lines（面试先明确边界） | 更大 PR 要明确拒绝、拆分或部分审查策略 |
| Cost | 平均 $1/review；硬上限 $3/review | 偶尔超过 $1 可以，硬上限要由代码执行 |
| 工程拓展：Safety | 不读别的仓库，不执行未经授权的写操作 | Prompt 不是权限边界 |
| 工程拓展：Durability | 已接收任务不因单 Worker 崩溃而丢失，尽量不重复评论 | Queue + Checkpoint + Reconciliation |

Data residency、合规细节不展开，但不能因为不讨论合规就允许跨租户泄露。先和面试官对齐优先级。

## 4. Precision 和 Recall：用捡苹果建立直觉

假设一筐苹果里有 20 个坏苹果。你挑出了 10 个，里面 8 个确实坏了，2 个是好苹果；剩下 12 个坏苹果没有挑出来。

| 名词 | 数量 | 意义 |
|---|---:|---|
| TP (True Positive) | 8 | 正确发现的问题 |
| FP (False Positive) | 2 | 误报 |
| FN (False Negative) | 12 | 漏报 |

```text
Precision = TP / (TP + FP) = 8 / 10 = 80%
Recall    = TP / (TP + FN) = 8 / 20 = 40%
```

这说明这个 Bot 发出的评论多数正确，但没有达到 50% Recall 的目标。

```mermaid
flowchart TD
    A[20 known real bugs] --> B[8 found: TP]
    A --> C[12 missed: FN]
    D[10 posted findings] --> B
    D --> E[2 incorrect: FP]
    B --> F[Precision 8 of 10; Recall 8 of 20]
```

### 两个极端帮助记忆

- 如果 Bot 对所有代码都喊 Bug，可能找到很多真实 Bug，Recall 很高，但 Precision 很差。
- 如果 Bot 一条评论也不发，就没有误报，但对有 Bug 的题目 Recall 为 0。没有任何预测时 Precision 分母为 0，应按评估约定单独报告或记为 N/A，不应自称 100% Precision。

不要把 Accuracy 当作主要指标。假设 1,000 行只有 10 行存在 Bug，全部回答“没 Bug”就可能获得 99% 的逐行 Accuracy，但对实际审查毫无价值。实际评估应以独立 Bug/Finding 匹配，而不是以每行代码为单位。

### 为什么本题优先 Precision？

开发者每收到一个错误评论，就要花时间证明它错了。假设每个误报花 5 分钟，100 条误报就是 500 分钟，超过 8 个工程师小时。这是组织成本，不仅是模型费用。团队最终会忽略 Bot，真实 Bug 也可能得不到重视。

但不能为了高 Precision 永远不报 Bug，所以必须同时约束 Recall。特别高危的授权或数据丢失 Bug 还应单独切片评估。

> False positives consume developer time and erode trust. I'd prioritize precision while maintaining a minimum recall target.

## 5. 复核会怎样改变 Precision / Recall？

候选 Reviewer 找到 12 个真实 Bug 和 8 个误报，共 20 条；题库总共有 20 个真实 Bug。

| 阶段 | TP | FP | FN | Precision | Recall |
|---|---:|---:|---:|---:|---:|
| Reviewer | 12 | 8 | 8 | 60% | 60% |
| Verifier A 后 | 10 | 2 | 10 | 83.3% | 50% |
| Verifier B 后 | 6 | 0 | 14 | 100% | 30% |

Verifier B 不是最佳方案：虽然发出来的都是真的，但漏了太多。选择 Verifier A 作为更有希望的候选，还要验证成本、延迟以及不同类别表现。

补充指标 F1 = 2PR/(P+R)，但业务可以直接约束 Precision 与 Recall，不必为了最大化 F1 忽略安全或开发者体验。

## 6. 数字估算从业务规模开始（工程拓展）

假设面试官没有给流量，我们暂定每天 10K reviews。一天约 100K 秒（实际 86,400 秒）。

```text
Average review arrival ≈ 10,000 / 100,000 = 0.1 review/sec
Peak multiplier = 5（教学假设）
Peak arrival ≈ 0.5 review/sec
平均实际处理时间 = 180 seconds
峰值持续足够长时执行中的任务 ≈ 0.5 × 180 = 90
```

这里 0.5 QPS 并不小！因为每个任务做 3 分钟。需要大约 90 个同时执行的槽位（稳态简化模型），不是 90 台服务器。如果一台 Worker 进程能安全并发 5 个任务，目标利用率 60%，则约 90 / 5 / 0.6 = 30 台等效 Worker 实例。真实结果取决于 I/O、CPU、内存、模型配额、测试沙箱和峰值持续时间。

不一定按峰值长期配置；允许排队时要计算 Queue Wait 是否符合 10 分钟截止时间。后面还会估算 Token 价格和模型吞吐。**日总量算平均，峰值算资源，耗时算并发。**

> A low request rate doesn't necessarily mean low concurrency. Each review lasts a few minutes, so I'd estimate the number of in-flight reviews using arrival rate times service time.

## 7. Scope 是如何推导出组件的？

```mermaid
flowchart LR
    A[On-demand review] --> B[Webhook]
    C[Minutes per task] --> D[Durable queue and worker]
    E[Cross-file bug reasoning] --> F[Agent loop and tools]
    G[High precision] --> H[Verification]
    I[Cost and deadline] --> J[Budget enforcement]
    K[PR may change] --> L[Pinned revisions]
    M[Changing models] --> N[Evals]
```

每个组件都应该能回到一个需求。面试官追问“为什么要 Queue？”时，你可以说因为 Review 超过普通 HTTP 请求的时间范围且需要恢复，不是因为大家都用 Queue。

## 8. 本章自测

1. 50 个已知 Bug，Bot 发布 20 条评论，15 条真实。Precision 和 Recall 是多少？答案：75%、30%。
2. 为什么 0.5 QPS 也可能有 90 个并发任务？答案：任务耗时约 180 秒，前面的任务未完成后面的已经到达。
3. Bot 只写评论，是否需要 Authorization？答案：需要。评论本身是外部写操作，而且读取私有代码也需要授权。
4. 用户希望每次 push 都自动运行，架构受什么影响？答案：任务到达速率、去重、取消过时任务、成本、配额和触发权限都需重新设计。

**心法：先定好坏，再选工具；准确率不能只说 Accurate，要说清误报和漏报。**
