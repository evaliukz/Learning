# 05 Cost、Latency、可靠性：把 Agent 做成生产服务

> 口诀：先量调用次数，再量每次大小；独立工作并行，依赖工作串行；超时是未知，先对账再重试。

## 1. 先学会算模型费用，不背具体型号和价格

假设一次审查需要 10 次模型调用（包括调查和验证），平均每次输入 10K tokens，输出 1K tokens；假设价格是 $3 / 1M input tokens 和 $10 / 1M output tokens。全部为教学假设，非现行报价。

### 小学应用题解法

```text
10 calls × 10K input  = 100K input tokens
10 calls × 1K output  = 10K output tokens

100K / 1M = 0.1
10K / 1M = 0.01

Input cost  = 0.1 × $3 = $0.30
Output cost = 0.01 × $10 = $0.10
Total model cost = $0.40 per review
```

这没有算 Worker、checkout、图索引、测试、日志、存储、网络及额外重试。某些模型的 reasoning tokens 也可能计入输出或另有计价。实际要依据 usage 与 provider billing 统计。

| 平均调用次数（每次大小不变） | 输入 | 输出 | 模型费用 |
|---:|---:|---:|---:|
| 5 | 50K | 5K | $0.20 |
| 10 | 100K | 10K | $0.40 |
| 25 | 250K | 25K | $1.00 |
| 75 | 750K | 75K | $3.00 |

如果一轮平均成本 4 cents，75 轮已经用光 $3 模型预算，尚未算其他费用。实际轮数不是固定，因为输入上下文往往持续增长。

> Assuming ten model calls per review, each with ten thousand input tokens and one thousand output tokens, the illustrative model cost is about forty cents. That's under our one-dollar average target, before infrastructure and retries.

## 2. 为什么 Agent Loop 会不断变贵？

每次工具调用返回的代码，会附加进历史。下一次模型需要看到之前的信息，相当于把文件重新交给秘书。

假设第一轮输入 4K tokens，此后每轮增加 2K：

| Call | 输入 tokens | 累计输入 tokens |
|---|---:|---:|
| 1 | 4K | 4K |
| 2 | 6K | 10K |
| 3 | 8K | 18K |
| 4 | 10K | 28K |
| 5 | 12K | 40K |

虽然最终 Context 只有 12K，但整个任务累计输入已经 40K。假设每轮固定增加 d、总 n 轮，累计输入约 `n × initial + d × n(n-1)/2`，可能呈二次增长。实际有工具结果大小变化、缓存及上下文压缩，不能一概认为所有 Agent 都 O(n²) 成本。

## 3. Prompt Caching：复用没有变化的开头

想象老师每天批改同一本作业，教材和评分标准相同，不需要每次从头阅读。模型 provider 如果支持 prefix caching，可以复用稳定前缀的计算（通常涉及缓存预填充结果），减少重复处理时间与计费；不是直接复用上一次回答。

```mermaid
flowchart TD
    P[Stable prefix: instructions + tool definitions + output schema + diff] --> A[Call 1: prefix + new context]
    P --> B[Call 2: prefix + history 1 + new result]
    P --> C[Call 3: prefix + history 1 and 2 + new result]
    A -. reusable prefix .-> B
    B -. reusable prefix .-> C
```

把不变的 instructions、tools、schema 放前面，diff 随后，后续 history 追加。不要每轮把时间戳或随机字段放在 prompt 开头造成 prefix 变化。具体命中条件、最短前缀、TTL、价格与隔离策略依 provider 而异；实际用 cache hit tokens、latency、billing 验证。

### Prompt Caching vs Context Compaction

- Prompt Caching：减少重复计算/计费，不一定减少发送的 token 数，也不一定缩小 context window 占用。
- Context Compaction：删除/总结旧信息，减少输入长度，但可能破坏此前缓存前缀，且可能丢掉证明 Bug 的关键条件。

假设 12K 输入中 10K 命中缓存。教学定价：正常 $3/M、缓存 $0.3/M。

```text
不压缩且命中：10K × 0.3 / 1M + 2K × 3 / 1M = $0.009
压缩为 6K，但全部 miss：6K × 3 / 1M = $0.018
```

这个例子说明：Token 变少不一定更便宜。真实优化同时看缓存命中、费用、延迟、证据完整性。

## 4. Model Routing：用贵模型还是便宜模型？

基线选择在预算内代码推理可靠、支持 tool calling 与结构化输出的模型，先建立 eval benchmark。之后才尝试更便宜模型。

| 任务 | 候选策略 | 风险 |
|---|---|---|
| 跨多个文件的复杂调查 | 较强模型 | 成本与延迟 |
| 确定性 JSON/anchor 检查 | 普通代码 | 不需 LLM |
| 范围狭窄且证据清楚的复核 | 可尝试较便宜模型 | 可能错误否决真正 Bug |
| 安全关键、高风险 PR | 更深调查与测试、必要时人工 | 审查时间增加 |

小模型如果产生更多重试、漏掉 Bug 或让强模型重新做任务，总系统未必更省钱。要对比整个 workflow 的 precision、recall、latency、cost，不只对比一次 model call 单价。

## 5. 平均目标与 Hard Cap 是两回事

$1 average：10 次审查费用可以是 8 次 $0.5 和 2 次 $3，总费用 $10，平均 $1。单次超过 $1 不代表违反平均目标。

$3 hard cap：单次不能无条件超过，不能只告诉模型“请节省费用”。Harness 才能管钱包。

### 工程拓展：预算预留（Budget Reservation）

```mermaid
flowchart TD
    C[Next model or test request] --> E[Estimate worst allowed cost and time]
    E --> B{Fits remaining budget including finish reserve?}
    B -->|Yes| R[Atomically reserve budget]
    R --> X[Execute with output and time limits]
    X --> U[Reconcile actual usage and release unused reserve]
    U --> C
    B -->|No| F[Finish existing verified findings or mark incomplete]
```

示例：已花 $2.40，剩 $0.60，预留最后验证和发布 $0.20。下一次调用的上限预计 $0.50，则不能启动；即使平均估计只花 $0.10，也不能用平均成本保证硬上限。

并行 verifier 启动前也要统一预留。假设剩 $0.60，三个 verifier 各需要最多 $0.30，不能都独立读到剩 $0.60 然后同时启动。用原子预算扣减或中央调度，确保所有已用 + 在途预留 + 收尾预留 ≤ cap。

Provider 若无法提供明确费用上限、超时后的计费不确定或隐藏 reasoning 预算不可控，需要保守 margin 与限制、对账；严格财务硬上限必须建立在可执行的 provider 限制与可靠用量记录上。不能保证的地方要说明。

时间也一样：统一 deadline 覆盖排队、checkout、index、model、tools、verification、test、publish。预算剩 20s，不应启动预计 60s 的测试。

## 6. Latency：总时间与 Critical Path

假设一轮完整工作各阶段：

| 阶段 | 教学用时间 |
|---|---:|
| Queue wait | 10s |
| Checkout / navigation setup | 20s |
| 7 轮依赖模型调用与工具（每轮约 12s） | 84s |
| 3 个独立 Finding 验证（各 18s） | 串行 54s / 并行约 18s |
| 发布与状态保存 | 6s |

串行约 174s，接近 3 分钟。并行验证约 138s，节省 36s。模型调用总工作量与计费未必下降；同时增加瞬时配额压力。

```mermaid
flowchart LR
    Q[Queue wait] --> C[Checkout and index]
    C --> M1[Model: search]
    M1 --> T1[Search result]
    T1 --> M2[Model: read caller]
    M2 --> T2[Read result]
    T2 --> F[Candidate findings]
    F --> V1[Verify A]
    F --> V2[Verify B]
    F --> V3[Verify C]
    V1 --> J[Join verified results]
    V2 --> J
    V3 --> J
    J --> P[Publish]
```

依赖链无法直接并行：不知道 caller path，无法提前读取正确 caller。独立候选验证可有界并行，仍需 budget reservation、provider rate limit 和 per-repo fairness。对一个超大 PR 可以按文件或变更簇拆分调查（工程拓展），但跨模块 Bug 可能被漏掉，需共享必要依赖信息、全局合并和去重。不是越多 Agent 越好。

> I'd parallelize independent verification tasks, while keeping dependent search and read steps sequential. This shortens the critical path without assuming the total work is cheaper.

## 7. 容量估算：10K reviews/day 到底多少模型流量？

沿用每天 10K reviews、平均 10 calls/review 的教学规模。

```text
100K model calls/day ÷ 100K sec/day ≈ 1 model call/sec average
5× peak ≈ 5 model calls/sec（稳定分布近似）
100K input tokens/review × 10K = 1B input tokens/day
10K output tokens/review × 10K = 100M output tokens/day
Average input ≈ 10K tokens/sec; peak ≈ 50K tokens/sec
Average output ≈ 1K tokens/sec; peak ≈ 5K tokens/sec
Model bill ≈ 10K × $0.40 = $4,000/day
30 days at same load ≈ $120K model cost
```

1B = 1,000M。这里是总输入 token 处理量，不是网络 bytes，也不是 GPU TPS 精确要求。Hosted Model API 通常还有限制 RPM（requests per minute）、TPM（tokens per minute）和并发。用 provider 实际限制与实际到达时间测算；模型调用峰值不一定等于 review 到达峰值，因为任务耗时与并行度会改变流量形态。

### 网络与存储直觉（工程拓展）

假设一次 checkout 下载 20 MB，峰值每秒启动 0.5 个 review，且无缓存：

`20 MB × 0.5/s = 10 MB/s = 80 Mbps`（8 bits = 1 Byte）。

实际 Git pack、checkout 缓存和并发会改变数据量。若每 review 保存 200 KB trace（教学假设），每天 10K 就是 2 GB，30 天 60 GB（不含副本和索引）。Trace 里可能包含私有代码，存储成本不是唯一考虑，访问、删除与保留时间更重要。

> I'll estimate review arrivals, model calls and tokens separately. User QPS alone doesn't describe model capacity or spend.

## 8. 故障恢复：Queue 能重新送任务，却不能记得模型学到了什么

想象一个工程师审查到第 8 个文件突然电脑坏了。老板记得任务没有完成，但如果工程师没写工作笔记，新人只能重新读前面 8 个文件。

Queue 负责 redelivery，Checkpoint 负责进度。

```mermaid
sequenceDiagram
    participant Q as Queue
    participant A as Worker A
    participant D as Review DB and checkpoint store
    participant B as Worker B
    Q->>A: Deliver review_id with lease
    A->>D: Claim attempt 1
    A->>D: Save completed tool round and usage
    A->>Q: Renew visibility or lease
    Note over A: Crash
    Note over Q: Lease expires
    Q->>B: Redeliver review_id
    B->>D: Claim attempt 2 and load checkpoint
    D-->>B: SHAs, history, findings, budget, state
    B->>B: Continue from saved state
    B->>D: Persist terminal outcome
    B->>Q: ACK
```

保存内容：review id、pinned SHAs、模型/工具版本、history 或摘要与证据引用、最后完成的 tool call、候选和已验证 findings、actual/reserved spend、deadline、publish state。Checkpoint 应原子提交一致的一组状态。

- 续租 Heartbeat 表示持有者仍在运行，不证明审查有进展；独立监测 deadline 和 progress。
- Lease 超时不代表旧 Worker 真正停止。使用 DB attempt epoch、条件更新或 fencing，防止旧 Worker 写入新任务状态。
- 每轮保存不代表绝对没有重算：模型调用成功但 checkpoint 前崩溃可能丢失最后一轮；若 provider 无可查询的请求记录，重试可能重复花钱。预算按不确定费用保守预留和对账。
- Queue at-least-once，执行完成前检查 terminal state；完成后再 ACK。不要声称 Queue 提供跨外部 API exactly-once。

Temporal 是可选的 Durable Execution 框架。Workflow 负责可恢复控制逻辑，模型/工具调用作为 Activity，保存结果以便 replay；外部评论 Activity 仍需要幂等和对账。简单 Queue + checkpoint 已足够时无需上 Temporal。

## 9. GitHub 评论成功，但 Worker 没记录 ID 就宕机（重要 Senior Deep Dive）

这是外部 Side Effect 的 unknown outcome 问题。不要以为 DB 唯一键能阻止 GitHub 重复接收请求。

```mermaid
sequenceDiagram
    participant A as Worker A
    participant D as Review DB
    participant G as GitHub
    participant B as Worker B
    A->>D: Save finding + stable publish marker
    A->>G: Create comment with marker
    G-->>A: Comment created
    Note over A: Crash before saving comment ID
    B->>D: Read PUBLISH_PENDING intent
    B->>G: List or locate own comments by marker
    G-->>B: Existing comment ID
    B->>D: Mark PUBLISHED with external ID
    Note over B: Do not create another comment
```

工程展开：

1. 为同一 finding 在本次 review 中产生稳定 publish identity，例如 `review_id + canonical_finding_id`，并写 publish intent；不用模型文本完整哈希作为唯一身份，因为表达可能随重试改变。
2. 如果外部接口支持 Idempotency Key，使用相同 key 重试并遵守其有效期。不能假设所有 GitHub comment APIs 都有这个保证。
3. 若无外部幂等 API，可在 Bot 自己的评论附带稳定且可查的 marker（例如支持的隐藏 metadata，或 HTML comment 形式的教学示例）；根据 app identity、repo、PR、marker 验证。需要确认平台确实保存且允许检索该标记。
4. 重试前核对是否已存在；若已存在，保存外部 comment id；若确认不存在，且当前仍有权限、版本有效且没有其他在途发布，可重试。
5. 如果外部查询延迟、网络未知或另一个 Worker 可能仍在提交，不盲目重试。延迟对账、人工处理或者可接受的失败状态；使用 per-review 单发布者/lease 和 fencing 降低竞争。

**先查再写也不是跨系统原子操作**：查询后旧请求仍可能到达，没有外部唯一约束时，无法绝对承诺 exactly-once。设计目标是尽量避免重复、有审计、有补救，并明确不可保证的边界。必要时可用一个可更新的总结评论减少多个外部副作用，但可能牺牲 inline UX，首次创建仍存在同类问题。

> A timeout doesn't tell us whether GitHub created the comment. I'd persist a stable publish intent and reconcile with GitHub before retrying. Without an external idempotency guarantee, I wouldn't claim strict exactly-once publishing.

## 10. 新提交如何处理？

Baseline：固定 H1，发布前 head 已变成 H2，就标记旧 review superseded，请开发者重新请求。简单可靠，缺点是长任务可能浪费。

工程拓展：利用 Code Graph 和 evidence dependency set 进行增量复用。

```mermaid
flowchart TD
    H[New head H2 arrives] --> D[Compare H1 to H2]
    D --> I[Find changed symbols and impacted dependencies]
    I --> E{Any finding evidence or assumptions affected?}
    E -->|Yes or unknown| R[Re-investigate or invalidate finding]
    E -->|No, verified| U[Re-anchor and revalidate against H2]
    R --> P[Publish only for valid revision]
    U --> P
```

如果只看评论所在 `results.ts` 的 42 行没变，就复用 Finding，会错：H2 的 `latest-result.ts` 已经自己排序，原 Bug 可能消失。需要检查证据、契约、调用关系和其他影响条件；不确定就重跑。PR force push、base 变化、删除符号等都可能使旧图和行号失效。复用必须通过新版本验证。

## 11. 完整架构（把前面所有内容串起来）

```mermaid
flowchart TD
    G[GitHub] -->|Verified webhook| S[Review Service]
    S --> D[(Postgres: repositories reviews findings)]
    S -->|Durably accepted review ID| Q[Review Queue]
    Q --> W[Review Worker and Harness]
    W <-->|State and checkpoints| D
    W -->|Fetch pinned diff and checkout| G
    W <-->|Context and tool proposals| M[Model API]
    W --> R[Review Agent]
    R --> T[Repository Tools]
    T --> C[Read-only pinned base and head checkout]
    G -->|Repository installation or merged code| I[Background Indexer]
    I --> B[(Shared graph at base revision)]
    B --> O[Isolated PR graph]
    C -->|PR changes and affected relations| O
    T -->|Definition and reference queries| O
    R -->|Finding + diff + cited code| V[Verifier: fresh context]
    V <-->|Model calls| M
    V <-->|Read requests and results| T
    V -->|Focused test| X[Isolated Test Sandbox: base and head]
    X -->|Test result| V
    V -->|Verdict| W
    W --> P[Trusted Publisher]
    P <-->|Publish supported findings and reconcile| G
    P --> D
    W -->|ACK after outcome saved| Q
```

面试不一定要一次画出全部。先画最小五组件接单，再加 agent loop；只对你和面试官选定的 deep dive 添加 code graph、verifier、sandbox 和 recovery。预算管理可画在 Worker 内，Evals 单独画离线架构。

## 12. 可观测性（工程拓展）

记录 Trace ID / Review ID、model/prompt/tool/index 版本、每轮 token、cached tokens、model latency、tool latency、queue wait、test duration、finding verdict、retry/timeout、publish unknown outcomes。避免记录完整秘密或不必要的私有源码；受限样本用于调试与 eval。

关键指标：

- Quality：precision/recall（有可信标签）、误报原因、开发者审查反馈。
- Latency：queue wait、P50/P95/超 deadline 比例，按 PR 大小切片。
- Cost：每 review 的总成本及分布，cached token 比例，预算截断率。
- Reliability：accepted-to-terminal ratio、oldest queue age、重复评论、恢复成功率。
- Safety：被拒绝的越权工具调用、隔离策略违反、敏感数据泄露事件。

先定位最慢/最贵的阶段再优化：如果 90% 时间在 index build，换便宜模型不会解决 latency；如果成本集中在重复 context，就先考虑缓存与 retrieval。

## 13. 本章速记与自测

1. 10 次调用，每次 10K input、1K output，教学价格 $3/$10 per M，费用？答案 $0.40。
2. 三个独立 verifier 各 20s，并行时约多久？答案约 20s 加调度开销；总工作仍约 60s。
3. 已花 $2.5，收尾预留 $0.2，新调用最多 $0.4，能开始吗？答案不能，最坏 $3.1。
4. Worker 崩溃重投时 Queue 会恢复模型历史吗？答案不会，要 checkpoint。
5. 为什么检查 head SHA 不够保证永远没有旧评论？答案检查与外部提交之间有竞态，需要版本绑定与核对。

**心法：省计算先找重复；并行要看依赖；平均与硬上限分别管理；重试之前先查事实；外部副作用要单独记账。**
