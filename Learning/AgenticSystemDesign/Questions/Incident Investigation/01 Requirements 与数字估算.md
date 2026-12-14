# Requirements 与 Back-of-the-envelope Estimation

## 1. 面试开场：不要急着画图

题目：Design an Incident Investigation Agent。

想象你的老板说「做个能处理事故的 AI」。你不能马上决定让它自动回滚，因为老板可能只想要一个调查助手。先确定责任边界，才知道系统需要什么权限。

开场直接说：

> Before jumping into the design, I'd like to clarify the scope and the response-time budget.

| 你想知道什么 | 英文怎么问 | 为什么要问 |
|---|---|---|
| 调查还是修复？ | Is the agent read-only, or should it also remediate incidents? | 决定 Tool、Approval 和风险 |
| 触发方式？ | What triggers an investigation? | 已有 Alerting，不重新设计检测 |
| 数据源？ | What telemetry and change-history systems are available? | 决定 Context 和工具 |
| 输出到哪？ | Where should on-call engineers receive updates? | Slack Thread，不必造新 UI |
| 最早什么时候有用？ | How soon do responders need the first useful update? | 决定 Queue、快速初查 |
| 如何衡量正确？ | How do we define a successful diagnosis? | Evals 与 Verification |
| 平均和最大费用？ | Do we have an average and a hard cost limit per investigation? | 决定模型和预算分配 |
| 有多少告警？ | How many alerts do we expect, especially during an outage? Are related alerts already grouped? | 并发、Alert Storm、Correlation |

不需要一次背完所有问题。面试官已提供的内容直接复述确认，不要重复提问。优先问 read-only、数据源、响应时间、告警规模。

## 2. Functional Requirements（系统要做什么）

| In scope | 解释 |
|---|---|
| Automatically investigate incoming alerts | 告警一来就启动调查，收集 Metrics、Logs、Exceptions 和 Changes |
| Identify a likely cause with evidence | 形成可能根因，附可核验 Evidence；不能解决时说明还有什么未知 |
| Notify responders | Slack 初步分析、调查进展、最终报告；给下一步方向 |

Below the line: detecting incidents, paging, production changes, follow-up chat, postmortems。暂不设计完整的数据保留合规系统和上游告警检测优化，但基本的权限、安全处理仍不可省略。

> I'll focus on read-only investigation and evidence-backed reporting. I'll leave remediation and alert detection out of scope.

## 3. Non-functional Requirements（如何定义做好了）

| 指标 | 本题练习目标 | 意义 |
|---|---|---|
| Precision | >= 70% | 报出的受支持原因中有多少是正确的 |
| Recall | >= 50% | 已知原因的事故中正确诊断了多少 |
| Initial assessment | 60 seconds 内 | 先提供真实而有用的初查，不必已知根因 |
| Progress updates | 至少每 3 minutes（持续调查期间） | 没新发现也说明调查状态和阻塞 |
| Supported diagnosis | 可解决事故在 5 minutes 内 | 是目标不是每次都保证成功 |
| Cost | 平均 $5 / investigation；$20 hard cap | 平均值和单次硬上限是两件事 |

工程拓展：面试中最好明确 latency 从什么时候开始计时。这里采用 alert 被接收时起算，包括 queue wait。生产环境还可明确 P95 达标率、不可解决事故的最大运行时间。五分钟目标不必等同于严格硬截止；若选择硬截止，要明说并安排停止与部分结果发布。

### 为什么 Precision 不是越高越好？

你考试有100道题，只做有把握的5道，全对。你做过的题的正确率是100%，但覆盖率只有5%。

以 100 起已知根因事故为例，每起最多一个主要诊断：

| 结果 | 数量 |
|---|---:|
| 正确诊断（TP） | 55 |
| 错误诊断（FP） | 20 |
| 未给出受支持诊断 | 25 |
| 未正确诊断的事故（FN，含错误诊断） | 45 |

Precision = 55 / (55 + 20) = 73.3%。Recall = 55 / 100 = 55%。达到两个示例目标。

如果 Agent 报告一个错误原因，该事件既产生一个错误报告，也遗漏了正确原因，所以同时贡献 FP 与 FN（在这套单主因计分定义下）。不要把 TP + FP + FN 当作事故总数。

若没有任何受支持诊断，Precision 的分母为零，应记为 N/A，不是 100%。实际还应单独衡量 partial lead usefulness 和对不确定性的表达。

> I would optimize for both precision and recall. A wrong diagnosis can mislead responders, but an agent that never reports a cause is not very useful either.

## 4. 从最简单的数字开始：多少 Worker？

以下数字都是额外的教学假设，不是实际平台数据。

一天约 100K 秒（精确 86,400）。假设：

- 平均每天 10K 个告警，且每个告警启动一次调查。
- 平均每次调查占用一个逻辑执行槽 300 秒（5 分钟）。
- 高峰到达速率暂估为平均的 5 倍。

### Step 1: Average arrival rate

10K / 100K = 0.1 investigations/sec。

也就是平均 10 秒进来一个调查任务。不要被小数吓到：0.1/s 不代表一秒真的进来 0.1 个任务，它只是平均速率。

### Step 2: 同时有多少任务？

假设你开一家洗衣店，每 10 秒送进一件衣服，每件衣服洗 300 秒。第一件还没洗好，已经来了许多件。

Little's Law 的稳定系统形式：L = λ × W。

平均执行中的任务数 ≈ 0.1 jobs/s × 300 s/job = 30 jobs。

这里用的是 active execution time，得到的是执行中的平均并发，而不是整个系统（包含排队）的任务数。若计算整个系统的 L，W 要包含等待。

### Step 3: 峰值容量

0.1 × 5 = 0.5 jobs/s。

如果这一速率持续足够长，预计约 0.5 × 300 = 150 个活跃调查。

如果以 60% 作为示例目标利用率：150 / 0.6 = 250 个逻辑执行槽。假设每个 Worker 实例经压测可安全运行 5 个异步调查：250 / 5 = 50 个实例。

实际精确计算：10,000 / 86,400 × 5 × 300 / 0.6 ≈ 289.4 个槽，需要约58个实例。面试心算用 50 台数量级，容量规划采用精确值及压测。

逻辑执行槽不等于 CPU Core。Worker 大部分时间可能在等待外部 API。CPU、内存、连接池、模型配额、Source API 限流都可能成为瓶颈。

```mermaid
flowchart LR
    A[10K alerts per day] --> B[About 0.1 jobs per second]
    B --> C[5x peak: 0.5 jobs per second]
    C --> D[300 seconds per job]
    D --> E[150 active jobs at sustained peak]
    E --> F[250 slots at 60 percent utilization]
```

### Step 4: 告警风暴不是普通 Peak

如果数据库突然故障，10秒内来了1000个告警。它们也许属于同一事故。这与一天平均10K的流量完全不同。

若一次性到达1000个任务、只有250槽、每个任务300秒、没有新任务，则第一批立即运行，最后一批要等约900秒才能开始。60秒初查目标已经无法满足。不能只是说「加 Queue 就解决了」，应该考虑关联告警、优先级、快速初查资源预留。

> Assuming ten thousand alerts per day and five minutes per investigation, I'd estimate about thirty concurrent investigations on average. I'd separately size for alert storms because correlated alerts can create a much larger burst.

## 5. Model QPS 和 Token Throughput

假设每次调查平均20次模型调用（含 Lead、Subagents、Verifier、Summarizer）：

- 每天 10K × 20 = 200K model calls。
- 平均 200K / 100K = 2 model calls/s。
- 高峰假设 5 倍，约 10 calls/s。
- 如果每次输入 20K tokens，峰值输入速率约 200K tokens/s = 12M tokens/min（TPM）。
- 若每次输出 1K tokens，峰值输出速率约 10K tokens/s = 600K tokens/min。

这说明 QPS 小不代表模型资源消耗小。API 配额可能同时限制 RPM 和 TPM。若同时有很多 Subagent 开始调用，短周期峰值还会比粗略平均更高。

## 6. Data Size 与 Bandwidth 小学应用题

教学假设：一个日志查询匹配 100K 条日志，每条 1 KB。

100K × 1 KB = 100 MB。若100次查询并发，各自带回100 MB，一轮数据就有 10 GB。若想在10秒内传完，平均吞吐量 1 GB/s = 8 Gbps（不含开销）。

日志不应全部交给模型。让工具按 error signature 分组，返回10个错误类型、各自 count、代表样本、时间区间与原查询链接。假设精简结果10 KB，相比100 MB减少约10,000倍的返回字节数。聚合仍需要源系统完成计算；不要把返回变小等同于源查询成本也同比下降。

如果每次调查留存 1 MB 证据，10K/day × 1 MB = 10 GB/day，30天=300 GB（不含索引和副本）。大体量结果可放对象存储，数据库保存摘要和位置。不要直接把 Byte 换算成 Token：Tokenizer 依赖语言、代码和内容。

## 7. 面试时算哪些数字？

优先算影响架构的数字：

- First update deadline → Queue wait 能占多少？
- Investigation duration × arrival rate → 执行槽。
- Calls × tokens × price → 每任务成本。
- 并行 Subagents × 每支预算 → 全局资源上限。
- 日志结果大小 × 查询数 → 工具返回量和上下文压力。

如果面试只有45分钟，不需要先花10分钟推算数据库 Shard 数。本题质量、时延、安全、Evals 更重要。

> I'll use rough estimates to guide the design, and validate the assumptions with production traces and benchmarks.

## 8. 小练习（先自己算，再看答案）

1. 100K alerts/day，平均每个调查180秒：平均活跃任务多少？约 1 × 180 = 180。
2. 1000 条 1 KB 日志有多大？1 MB。
3. 100 个任务，每个花 $5，总成本？$500。
4. 60 秒初查，Queue wait 已经45秒，还有多少秒？15秒，所以需要控制排队。
5. 100个事故，报出40个原因，30个正确：Precision 75%，Recall 30%，质量目标未同时达成。
