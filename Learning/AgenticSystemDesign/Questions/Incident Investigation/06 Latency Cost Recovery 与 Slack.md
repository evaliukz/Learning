# Latency、Cost、Recovery 与 Slack：在事故现场真正有用

## 1. 为什么要把三种时间分开？

想象消防队接到电话，十秒钟回复「已接单」，一分钟后告诉你「消防员已经到达」，五分钟后才知道起火原因。三个时间点的意义完全不同。

- Webhook ACK：已经可靠接单，通常应很快完成。
- Initial Assessment：60秒内提供真正有用的初查，包括告警、受影响服务、已确认事实与正在做的查询；不要凭空编造根因。
- Supported Diagnosis：可解决事故目标5分钟内得到受证据支持的诊断；调查期间至少每3分钟更新一次。

工程拓展：如果队列等待已经超过60秒，后面的模型再快也不能追回已经错过的初查截止时间。需要端到端跟踪 elapsed time，并为初查提供独立资源或高优先级执行槽。

## 2. Investigator 与 Summarizer 分开

调查员正在研究数据库连接泄漏，如果每完成一步都停下来写一段漂亮的 Slack 消息，会分散精力。另设一位汇报员，让调查员继续查案。

```mermaid
flowchart TD
    I[Investigator tool loop] -->|Save every completed step| D[(Evidence and Working Summary)]
    T[30-second periodic check] --> C{New meaningful progress?}
    D --> C
    C -->|Yes| S[Summarizer with summary and evidence]
    C -->|No| H{3-minute update deadline approaching?}
    H -->|Yes| P[Template-based status update]
    H -->|No| W[Wait for next check]
    S --> J{Should post?}
    J -->|Yes| V[Validate evidence and wording]
    J -->|No| W
    V --> U[Trusted Slack Publisher]
    P --> U
    U --> D
    U --> K[Incident thread]
    I -->|Completed outcome| F[Final report based on verified conclusion]
    F --> U
```

每30秒检查一次工作摘要变化，不代表每30秒必须发消息。若有新发现，Summarizer 使用最新 summary、相关 evidence 和上一条 Slack 消息生成增量更新。如果3分钟没有新发现，发送简短状态，例如「仍在比较数据库连接等待与错误时间线，目前未确认原因」。

首次60秒和后续3分钟需要独立 deadline，不能仅依靠30秒轮询再启动一个耗时模型调用。工程实现可提前调度，预留发布时间，并在模型不及时返回时用可信模板输出已保存的事实。若只有告警信息，就明确「初查仍在进行，暂未得到更多证据」；这是降级，不应把它算成完成了有用初查。

### 一个事故使用一个 Slack Thread

保存 `slack_channel_id` 和第一条消息的 `thread_id`，后续更新发到相同 Thread，而不是每条发现开新会话。

示例时间轴（教学）：

| 时间 | 消息 |
|---|---|
| 14:02:00 | 收到告警，Webhook 快速 ACK（不是 Slack 消息） |
| 14:02:45 | Initial: Checkout 5xx 增加，主要为 payments timeout；正在比较配置和依赖延迟 |
| 14:03:30 | Progress: 已发现 timeout 配置变化，尚未确认它是否解释故障 |
| 14:05:30 | Progress: 已完成时间线核查，正在检查受影响实例 |
| 14:06:40 | Final: 受支持的诊断、证据链接、未解决问题和建议 |

两个 progress 间隔小于3分钟；示例 final 距接收4分40秒。实际进展不固定。避免在每次工具查询时刷屏。

### Structured Slack Update

```json
{
  "should_post": true,
  "observations": ["Checkout timeout errors increased after 14:00 UTC"],
  "suspected_causes": ["The client timeout reduction may contribute"],
  "unresolved": ["Rollout scope has not been confirmed"],
  "evidence_ids": ["e12", "e18"]
}
```

Publisher 验证 evidence 属于该调查并生成授权范围内的链接，过滤敏感数据，把 observed facts、suspected causes、supported diagnosis 分开显示。不允许 Summarizer 把 tentative finding 升级为 confirmed root cause。

工程拓展：Working Summary 带 `state_version`，通知使用单调 `update_seq`；当较早的摘要调用晚于最终报告返回时，应丢弃旧结果，防止覆盖更新。Final report 需要可靠的 publish intent 与重试策略。

## 3. Latency Breakdown：先知道时间花在哪

一次调查可能慢在：

| 阶段 | 可能的瓶颈 |
|---|---|
| Queue wait | 告警风暴、Worker 满载 |
| Model calls | 输入太长、生成太多、API 配额、请求排队 |
| Tool calls | 慢日志查询、指标源过载、连接池限制 |
| Sandbox | 冷启动、构建依赖、恢复测试数据库 |
| Verification | 反证调查和额外模型轮次 |
| Slack publish | API 限流、网络重试 |

用 Tracing 为每个 Model Call、Tool Call、Subagent、Verifier 和 Publisher 记录 latency、tokens、错误、状态、budget reservation。不要把 model latency 与整个任务 latency 混为一谈。

### 工程拓展：一个五分钟预算怎么分？

教学假设：总目标300秒。

| 阶段 | 示例预算 |
|---|---:|
| 接单与排队 | 10s |
| 快速初查 | 40s |
| 深入调查（含并行分支） | 160s |
| 验证与最终综合 | 70s |
| 发布与余量 | 20s |
| 总计 | 300s |

这只是计划，不是硬性阶段划分；许多步骤可重叠，例如 summarizer 与深入调查并行。若排队或数据源查询时间增加，应减少低价值探索，保留验证和汇报资源。

## 4. Keep Tool Results Manageable

你要找一份错误原因，不需要读一万份几乎相同的报纸。让 Log Tool 先进行 grouping、count、representative samples，再允许按组 drill down。

```mermaid
flowchart LR
    A[Thousands of raw logs] --> G[Group by error signature and service]
    G --> S[Counts + representative samples + time range]
    S --> M[Model selects useful groups]
    M -->|Drill down| T[Bounded detail lookup]
    T --> E[(Evidence Store)]
```

教学响应：

```json
{
  "status": "ok",
  "total_matches": 100000,
  "groups": [
    {"signature": "PaymentsTimeout", "count": 90000, "sample_ids": ["s1", "s2"]},
    {"signature": "OtherError", "count": 10000, "sample_ids": ["s3"]}
  ],
  "truncated": true,
  "detail_cursor": "opaque_cursor_42"
}
```

`truncated=true` 不能省略。否则模型会把代表性样本当成全量结果。还需区分数据源只返回部分区间、sampling、聚合前后口径、query timeout 和真实无结果。

对 Metrics 也类似：工具可计算异常开始时间、变化幅度、baseline、分位数，保留原查询和聚合窗口。常用分析代码预先实现或审核复用，不要每次告警都让模型重新写同一个统计脚本。

注意：分组可能掩盖低频但重要的错误，必要时查看 rare groups、按版本和 region 切片。聚合结果应该帮助选择下一步，而不是阻止访问细节。

## 5. Prompt Caching vs Compaction：用数字建立直觉

模型提供商支持 prefix caching 时，稳定的 Instructions、Tool Definitions、Alert 和已完成历史可以复用计算。把变化较大的信息追加在后面，避免每轮随机重排工具定义或历史。

教学假设（不对应任何实际模型价格）：普通 input $5/1M tokens，cache-hit input $1/1M tokens。

下一轮有两种方案：

| 方案 | Input tokens | 费用 |
|---|---|---:|
| 保留20K稳定缓存前缀 + 2K新内容 | 22K | 20K × $1/M + 2K × $5/M = $0.03 |
| Compaction 后8K，但全是未命中输入 | 8K | 8K × $5/M = $0.04 |

这一次 compaction 的输入费反而更高；还未计生成摘要本身的成本。但未来多轮若8K新前缀可以复用，compaction 可能更有价值，并减少上下文噪声。实际价格、缓存资格和命中取决于 provider。不能仅比较原始 token 数量。

## 6. Match the Model to the Task（Model Routing）

| 工作 | 优先选择 |
|---|---|
| 综合跨服务证据、形成和修正假设 | 推理能力强的模型 |
| 根据已知事实生成短 Slack 更新 | 可测试较便宜的模型或模板 |
| 窄范围日志识别、明确字段提取 | 可测试小模型或确定性代码 |
| 验证复杂诊断 | 足够强的模型，必要时运行工具或实验 |

小模型单次便宜，不代表任务总成本便宜。如果它需要两倍调用、更多重复查询、错误导致重新调查，可能总成本更高。用 End-to-End Evals 比较全工作流，而不是比较单次 API 报价。

## 7. Cost Estimation：一步一步算

教学假设：每次调查共20次 Model Call（所有角色合计），平均 input 20K tokens，平均 output 2K tokens。

Step 1：总输入 = 20 × 20K = 400K tokens。

Step 2：总输出 = 20 × 2K = 40K tokens。

Step 3：假设未缓存 input $5/1M，output $15/1M。

Input cost = 400K/1M × $5 = $2。

Output cost = 40K/1M × $15 = $0.60。

模型总成本 = $2.60。若工具、Worker、Sandbox 等分摊成本再加 $1.20，总成本示例为 $3.80/investigation。真实费用取决于实际 provider pricing、reasoning tokens、缓存、测试、基础设施和失败重试。

平均 $5 目标意味着有些事故可以花 $10，只要总体平均达标。单次 $20 cap 则要求停止进一步消耗，不能因为问题难就无限调用。

如果每天10K次调查，平均总成本 $5，那么每天 $50K，每30天约 $1.5M。这个故意设得较大的教学规模提醒我们：告警数量、重复调查和单次成本都非常重要。

## 8. Shared Budget：硬限制必须靠代码

想象家庭旅游还有 $100，夫妻两人都看到「还剩 $100」，各自订了 $80 的酒店。最终花了 $160。两个 Subagent 并行也会发生同样的问题。

```mermaid
flowchart TD
    A[Agent requests model call or experiment] --> B[Compute conservative maximum cost]
    B --> R{Atomic reservation fits remaining budget and deadline?}
    R -->|Yes| T[Start bounded operation]
    T --> U[Record actual usage and settle reservation]
    U --> A
    R -->|No| F[Stop opening new leads]
    F --> V{Enough reserved budget to verify and report?}
    V -->|Yes| S[Finalize supported findings]
    V -->|No| P[Publish saved summary as incomplete]
```

工程拓展：`available = cap - spent - reserved`，必须原子检查并修改。按最大允许输出、输入估算、工具资源上限、并行在途操作、取消后仍可能计费等因素保守预留，保留最终报告与验证额度。账单滞后时不能立即释放不确定的预留。严格 hard cap 还取决于外部供应商是否能限制费用；若无法界定最大费用，就不能承诺绝对不超支，应限制调用方式、设置保守 margin。

- Soft limit：不再开新线索，可让有价值的正在进行的实验完成。
- Hard limit：停止/取消剩余工作，记录 incomplete，使用已保存 summary 和模板发布，不额外消耗模型调用。
- Max steps：防止模型重复同一查询，无限循环。

五分钟是可解决事故的目标，是否同时作为硬截止需要产品明确。实际运行应有绝对 deadline，避免任务无限悬挂。

## 9. Correlating Alerts：去重与合并不是一回事

同一个 alert_123 因 webhook retry 到达三次：这是 Delivery Deduplication，按 ID 去重。

数据库故障触发 Checkout、Orders、Payments 三个不同 ID 的 alert：这是 Alert Correlation，可能要合并成一个事故调查。

```mermaid
flowchart TD
    A[Incoming alert] --> D{Same alert identity?}
    D -->|Yes| E[Return existing investigation]
    D -->|No| C[Compare with active investigations]
    C --> G{Time, scope and dependency evidence suggest same incident?}
    G -->|Yes| J[Attach alert to existing investigation]
    G -->|No or unclear| N[Start separate investigation]
    J --> R[Reassess relationships as evidence arrives]
    R -->|Different causes discovered| S[Split investigations]
```

不要只按「同一分钟发生」就合并。两个服务可能同时独立故障。可以采用时间窗、service dependency、region、共同错误签名和已有证据做候选关联，再允许拆分。并发关联时可用事务和唯一约束避免重复创建同一关联；关联逻辑不是全局串行锁。

## 10. Worker Crash、Checkpoint 与 Slack 重复消息

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Investigating
    Investigating --> Verifying
    Verifying --> Investigating: contradicted
    Verifying --> Completed: supported
    Investigating --> Incomplete: budget or unresolved
    Verifying --> Incomplete: deadline or insufficient evidence
    Investigating --> Queued: lease expired
    Verifying --> Queued: lease expired
    Completed --> [*]
    Incomplete --> [*]
```

Queue 的 lease 过期后让另一 Worker 领取任务，但 Queue 不知道模型已经查过哪些证据。Checkpoint 保存：

- Lead conversation 或 compact state；各 subagent 的状态。
- Tool requests、results、evidence IDs、已完成的实验。
- 已用与预留预算、截止时间、state_version。
- Slack thread_id、publish intent、已确认的 message IDs。

Worker 运行时续租，完成后先持久化 outcome 和必要发布意图，再 ACK。工程拓展：Lease 超时不保证旧 Worker 已停止；数据库使用 ownership epoch / fencing 条件拒绝旧持有者提交过期状态。

### Slack 成功但 ACK 丢了怎么办？

```mermaid
sequenceDiagram
    participant W as Worker A
    participant D as Postgres
    participant S as Slack
    participant B as Worker B
    W->>D: Save update intent with stable update key
    W->>S: Post progress message
    S-->>W: Message accepted
    Note over W: Crash before recording message ID
    B->>D: Load pending intent after takeover
    B->>S: Reconcile existing thread messages if supported
    S-->>B: Existing message or uncertain result
    B->>D: Record confirmed delivery or mark uncertain
```

不要默认外部 API 提供 exactly-once。若可使用 provider idempotency 或稳定 marker，结合查询已有消息对账，尽可能减少重复。若仍无法确认，采用有限重试、明确未知状态和可观测性，不能凭本地数据库保证外部操作只发生一次。Slack 发布动作本身还需要权限限制，避免旧 Worker 发出错误的新消息。

### Telemetry API 挂了怎么办？

返回结构化状态 `timeout`、`permission_denied`、`unavailable`、`truncated`；允许 bounded retry 和替代证据查询。绝不把异常吞掉并返回空数组当成「没有错误」。必要时使用 Circuit Breaker、查询超时、指数退避和 Jitter；不要对已经过载的生产数据源进行重试风暴。

## 11. 面试句型

> I'd decouple investigation from progress reporting, so the investigator can keep working while a separate summarizer generates updates.

> I'd measure queue wait, model latency, tool latency, and sandbox setup separately before optimizing the critical path.

> I'd enforce a shared budget in the harness, including in-flight calls, verification, and sandbox execution. When we hit the limit, I'd report verified partial results and mark the investigation incomplete.

> The queue recovers the job, while the checkpoint recovers the investigation state. I'd reconcile external side effects before retrying them.

心法：**接单快不等于查案快；先减少无用工作，再并行有用工作；预算是共享余额，不是各自钱包；无数据不等于无异常。**
