# Context Compaction 与 Multi-Agent：多条线索如何同时查？

## 1. 单个 Agent 的问题不是不会推理，而是桌面越来越乱

假设你是 On-call，桌面上有最新部署的 30 页 diff、数据库指标曲线、500 条日志、之前查过的三个 dashboard。你发现数据库有异常，现在想研究数据库连接池，却必须先在大量旧资料里找出哪些假设已经排除。

LLM 的 Context Window 就是桌面。每轮调用模型时，Harness 通常需要提供 Instructions、Tool Definitions、Alert、调查历史、Tool Results 和相关 Evidence。工具不断产生结果，桌面越来越满，模型费用也随之增加。

假设一开始有 4K tokens，每轮加 3K（教学例子）：

| Model Call | Input tokens | 累计输入 |
|---|---:|---:|
| 1 | 4K | 4K |
| 2 | 7K | 11K |
| 3 | 10K | 21K |
| 4 | 13K | 34K |
| 5 | 16K | 50K |

只看最后一次 16K 会低估全部费用：累计已经 50K。若继续完整保留固定增量的历史，累计输入会呈二次增长。缓存可以减少部分重复计算和费用，但不能无限扩大 Context Window。

## 2. Good Solution：Context Compaction

Compaction（上下文压缩）是把较早的详细调查过程换成一份结构清晰的摘要。就像搬家时不用把每份档案放在手边，只带目录，原件依然在仓库，随时可以取。

```mermaid
flowchart LR
    subgraph B[Before compaction]
        I1[Stable instructions]
        H1[Older steps and tool results]
        R1[Recent steps]
    end
    H1 -->|Summarize with evidence IDs| S[Working Summary]
    H1 -->|Preserve raw evidence| D[(Postgres or Evidence Storage)]
    subgraph A[Next model call]
        I2[Stable instructions]
        S2[Compact summary with evidence IDs]
        R2[Recent steps]
    end
    I1 --> I2
    S --> S2
    R1 --> R2
    S2 <-->|get_evidence ID| D
```

### 什么时候 compact？

例如上下文接近设定的 Token Threshold，或剩余窗口不够容纳下一轮工具结果和输出。工程拓展：可使用实测 token counter，设置 soft limit、hard limit 与输出预留，避免到了上限才尝试生成摘要。没有必要每轮都压缩。

### 摘要不是随便概括成一句话

坏摘要：

> Database caused the outage. Deployment is fine.

问题：原本只是怀疑数据库，却写成已确认；也丢掉了部署为什么被排除。

较好的 Working Summary（教学例子）：

```json
{
  "observations": [
    {"text": "Checkout errors started at 13:54 UTC", "evidence_ids": ["e1"]},
    {"text": "Latest deployment started at 14:02 UTC", "evidence_ids": ["e2"]}
  ],
  "hypotheses": [
    {"id": "h1", "claim": "Latest deployment initiated the outage", "status": "contradicted", "evidence_ids": ["e1", "e2"]},
    {"id": "h2", "claim": "Connection pool exhaustion contributed", "status": "suspected", "evidence_ids": ["e3"]}
  ],
  "open_questions": ["Which requests are holding database connections?"],
  "next_steps": ["Inspect connection wait time and slow queries"]
}
```

旧部署不可能解释早于它的初始错误（前提是时钟、实际生效时间与异常定义可靠）；但它仍可能加重后续故障。摘要要保留这种限定条件，不能只写 `ruled out deployment`。

### Working Summary、Checkpoint、Memory 是三件事

| 概念 | 用途 | 生命周期 |
|---|---|---|
| Working Summary | 给当前模型和 Summarizer 的简洁调查状态 | 一次调查 |
| Checkpoint | 机器重启后恢复已完成步骤、模型状态、预算 | 一次调查，持久化 |
| Long-term Memory | 未来调查可复用的已验证方法 | 跨事故 |

Working Summary 是对模型有用的压缩视图，并不一定包含恢复运行所需的完整信息。Checkpoint 要记录工具请求 ID、完成状态、Evidence references 和已花费金额，不能用一段自然语言摘要代替所有机器状态。

## 3. Compaction 与 Prompt Caching 有什么不同？

| 技术 | 大白话 | 作用 |
|---|---|---|
| Prompt Caching | 老师已经读过前几页，下次不用重复读 | 重用稳定前缀的计算（提供商支持时） |
| Context Compaction | 把旧笔记压缩成索引，保留重要内容 | 减小实际输入长度 |
| Retrieval | 去档案室取有用的原件 | 按需补回细节 |

Compaction 会改变输入前缀，所以可能使旧 prefix cache 失效；后续请求可在新摘要稳定时再次利用缓存。不要为了追求 cache hit 而把所有历史无限塞进窗口，也不要仅看 token 数就断言 compaction 一定更便宜。第06章有价格对比例题。

## 4. Great Solution：Lead Investigator + Focused Subagents

你收到 Checkout Alert，同时有两个值得查的线索：最近发布、数据库连接异常。让一个工程师先花三分钟查部署，再花三分钟查数据库，很可能超出五分钟目标。可以派两个人同时调查。

```mermaid
flowchart TD
    Q[Alert and investigation job] --> L[Lead Investigator]
    L -->|Question A: deployment explains errors?| A[Deployment Subagent]
    L -->|Question B: database contention?| B[Database Subagent]
    A <-->|Own context and tool loop| T[Authorized read-only tools]
    B <-->|Own context and tool loop| T
    T --> D[(Shared Evidence Store)]
    A -->|Findings with IDs and uncertainty| L
    B -->|Findings with IDs and uncertainty| L
    L <-->|Retrieve cited raw evidence| D
    L -->|Synthesize and resolve conflict| V[Verifier]
    L -->|Working summary| S[Summarizer]
    S --> K[Slack]
```

重点：每个 Subagent 有自己的 Model Conversation。它们可以使用同一个 LLM endpoint、同一个 Worker Runtime 和同一组受控工具，不一定是两个独立微服务或两种模型。

### 两个 Subagent 应该收到什么？

- A：调查最近 deployment 是否能解释错误。给它 service、incident time window、已知异常开始时间、授权的 GitHub/CI/CD 查询和最多的调用预算。
- B：调查连接等待、连接池、数据库延迟是否异常。给它相同的 service/time window、相关依赖图和可用 telemetry tools。
- 两者均将结果保存到同一 Investigation 的 Evidence Store，但各自保留独立的上下文与 checkpoint。

```json
{
  "subtask_id": "dep_1",
  "investigation_id": "inv_42",
  "question": "Can the latest deployment explain the onset of checkout errors?",
  "scope": {"service_id": "checkout", "window_minutes": 30},
  "max_model_calls": 6,
  "budget_usd": 3,
  "deadline_seconds": 120
}
```

这些数字仅为教学例子；真实 deadline 是绝对时间并且不得超过父任务的剩余 deadline。授权由 Harness 继承并收窄，不能由模型通过这个 JSON 自己扩大。

返回示例：

```json
{
  "subtask_id": "dep_1",
  "verdict": "contradicted",
  "claim": "Latest deployment explains initial failures",
  "evidence_ids": ["e1", "e2"],
  "reason": "Failures started before the deployment began",
  "unresolved": ["Deployment may have affected later errors"]
}
```

Lead 不需要把 A 的所有日志和 B 的所有指标复制到自己的 prompt。收到结构化短结果和引用就行，需要时再查原件。

## 5. Parallel Tool Calls 和 Multi-Agent 有什么区别？

这是面试重点。

| 方式 | 生活比喻 | 适合 |
|---|---|---|
| Parallel tools in one loop | 同一个人同时打两个电话，回来综合答案 | 一轮需要几个独立查询 |
| Parallel subagents | 两名调查员分别负责两项问题，每人可以多轮调查 | 独立的复杂假设、长上下文 |
| Sequential steps | 先得到房间号码，再去该房间查资料 | 存在数据依赖的步骤 |

```mermaid
flowchart LR
    A[Identify deployed commit] --> B[Read commit diff]
    B --> C[Design focused experiment]
    D[Read error rate] --> E[Compare incident timeline]
    F[Read deployment history] --> E
```

上方三步依赖，不能全部并行；下方两次查询可以并行。不需要为每个简单 API lookup 都创建一个 Agent。

### 小学应用题：串行和并行

部署调查 90 秒，数据库调查 110 秒，Lead 汇总 20 秒。

- 串行：90 + 110 + 20 = 220 秒。
- 并行：max(90,110) + 20 = 130 秒（忽略调度开销）。

节省 90 秒，但是两个调查做的工作仍然都要付费。如果两支调查各花 $3，加 Lead $1，总成本仍约 $7。并行并不会免费减少总计算量；若两边重复查同一证据，甚至更贵。

## 6. Lead 如何处理冲突，而不是投票？

假设 A 说部署导致错误，B 说数据库慢。两者不一定互斥：部署可能导致数据库连接泄漏，数据库慢是故障传播机制。也可能是两个独立问题。

Lead 要：

1. 核对两个分支是否使用同一时间窗、region、服务版本。
2. 拉取被引用的 Evidence，比较时间和实际作用机制。
3. 寻找区分两个假设的查询，比如按部署 cohort 比较错误率。
4. 允许结论含多个贡献因素，或暂时 unresolved。

**两个 LLM 给出相同结论不等于两个独立证据。** 它们可能共享相同错误假设、相同不完整日志或同一个模型偏差。

## 7. Multi-Agent 的工程边界

工程拓展：

- 限制最大活跃子任务数，例如2–3条独立且高价值的线索，避免无边界递归 delegation。
- Shared budget 由可信程序管理。每支任务先原子预留额度，完成时结算；不能让三个 Agent 各自认为还有全部剩余预算。
- 同一授权范围、同一查询、同一时间窗且可接受相同数据版本时，工具层可以进行 request coalescing；正在变化的实时指标需要明确 freshness。
- 子任务失败时返回 incomplete、已有证据及失败原因，Lead 不必阻塞直到全部任务成功。
- 并行任务对 Source API、模型 RPM/TPM 和 sandbox 的资源需求都要有全局及每事故上限。

```mermaid
flowchart TD
    L[Lead scheduler] --> B{Independent valuable lead and budget available?}
    B -->|Yes| A[Reserve time and cost allowance]
    A --> S[Run bounded subagent]
    S --> D[Persist evidence and result]
    D --> R[Reconcile actual usage]
    R --> L
    B -->|No| F[Verify existing findings or finish incomplete]
```

## 8. 什么时候不应该使用 Multi-Agent？

例如只有一个明确 Stack Trace 指向某次配置变更，所需工具查询很少。单 Agent + compact state 更简单，少一次 coordination、少一次 synthesis，也更容易恢复。

面试时不要说「Multi-agent 更先进，所以默认使用」。要说具体独立的子问题是什么、延迟收益是什么、成本和协调开销是什么，以及用 Evals 检查收益是否真的存在。

> I'd start with a single investigator and compact its context when needed. For independent, promising hypotheses, I'd delegate bounded tasks to focused subagents. They share durable evidence, not their entire conversation histories.

> Parallelism reduces wall-clock time, but may increase total work. I'd cap concurrency and evaluate whether it improves diagnosis quality within the deadline.

心法：**资料共享，脑子分开；独立并行，依赖串行；Lead 负责综合，不负责投票。**
