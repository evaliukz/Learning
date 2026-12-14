# Verification 与 Sandbox：怎样证明根因而不是猜根因？

## 1. Correlation is not Causation（相关不等于因果）

假设每天早晨你一打开冰箱，外面公交车就到站了。两件事时间接近，并不意味着冰箱控制了公交车。可能只是每天都在同一个时间起床。

线上事故也是一样：最近有一个 Deployment，随后 Error Rate 增加。这个时间上的相关性只能产生 hypothesis，不能直接证明是这次部署造成的。

特别危险的是：如果 AI 在 Slack 自信地说「根因是最近的 deployment」，工程师可能因此浪费几分钟追查错误方向，甚至选择不必要的回滚。

## 2. Evidence、Hypothesis、Diagnosis、Verdict

| 概念 | 示例 |
|---|---|
| Observation | 14:00 UTC 开始出现 Checkout Timeout |
| Evidence | Prometheus 查询、Sentry exception、配置变更记录 |
| Hypothesis | Checkout timeout 从2s改成200ms可能导致错误 |
| Diagnosis | 结合时间、生效范围、失败请求等证据支持的可能原因 |
| Verdict | supported / contradicted / unresolved |

证据记录是调查事实的来源，诊断是对证据的解释。两者分开保存，即使诊断被推翻，证据还可以供下一次假设使用。

## 3. 单独的 Verifier：让 Agent 尝试证明自己错了

```mermaid
flowchart TD
    I[Lead Investigator] -->|Proposed cause and evidence IDs| V[Verifier with fresh focused context]
    V <-->|Inspect cited evidence and ask follow-up| T[Read-only tools and Evidence Store]
    V --> R{Verdict}
    R -->|Supported| S[Summarizer: evidence-backed diagnosis]
    R -->|Contradicted| I
    R -->|Unresolved| U[Report uncertainty or investigate if budget remains]
    S --> P[Trusted Slack Publisher]
    U --> P
```

Verifier 不是让同一个模型重复「你确定吗？」而是重新给它明确的质疑任务：检查证据、寻找反证、判断所提原因能否解释观察到的时间线和机制。它可以调用同样的只读工具补充数据。

可以使用相同 LLM、不同 prompt 和独立 context，也可以测试不同 model tier。不同模型并不能保证独立、无偏，更不能代替证据核查。

### 3.1 先做 Deterministic Validation

Harness 可直接检查：

- JSON 是否符合 schema？
- Evidence IDs 是否真实存在，并属于当前 tenant 和 investigation？
- 引用是否指向匹配的 service 和环境？时间窗、单位是否可比较？
- 是否出现未授权的操作请求？

这些是确定性代码擅长的工作，不必让 LLM 裁决。

### 3.2 再做 Semantic Verification

例如 Investigator 提出「新部署引起事故」。Verifier 查询发现：

| 事件 | 时间 |
|---|---|
| Checkout 错误开始 | 13:54 |
| 新部署开始 | 14:02 |

新部署比错误晚8分钟。若时间可信，它不能解释最初的错误。需要 reconsider。

注意例外：发布记录可能是结束时间而非生效时间，或者发生在不同 region，或者时钟不同步。Verifier 应验证时间语义，而不是机械做字符串比较。

### 3.3 结构化 verdict

```json
{
  "verdict": "contradicted",
  "claim": "The latest deployment initiated the incident",
  "supporting_evidence_ids": [],
  "contradicting_evidence_ids": ["e1", "e2"],
  "reason": "Observed failures predate the recorded rollout start",
  "open_questions": ["Check actual config activation and clock alignment"],
  "next_checks": ["Inspect connection pool wait metrics around first errors"]
}
```

Supported 不意味着数学证明了唯一根因；它表示在给定证据和评价标准下，解释获得充分支持。Unresolved 允许提供有用线索，但不能被 Summarizer 改写成 confirmed cause。

## 4. 更进一步：Focused Experiment / Sandbox

有时我们有一个很合理的解释，却需要证明代码行为确实可能如此。生产环境是不能随便做实验的病房，所以建立一个隔离实验室。

例子：Checkout 调用 Payments 的 timeout 以前2s，后来200ms。假设 Payments server 400ms 才返回一个成功响应。

先统一单位：2s = 2000ms。400ms = 0.4s。200ms = 0.2s。

| 相同测试请求 | 旧配置 2000ms | 新配置 200ms |
|---|---|---|
| Server 在400ms后成功返回 | 成功 | 客户端先超时 |

```mermaid
sequenceDiagram
    participant O as Old client timeout 2000ms
    participant N as New client timeout 200ms
    participant T as Isolated mock payments
    O->>T: Same test request
    Note over T: Delay 400ms
    T-->>O: Success before deadline
    N->>T: Same test request
    Note over N: Timeout after 200ms
    Note over T: Test response ready at 400ms
    T-->>N: Response arrives too late if connection remains
```

这项实验支持「配置变化能够造成 timeout」的机制，但还没有证明它就是生产事故的根因。生产中是否真的有请求耗时超过200ms？是否在受影响实例生效？错误是否与 rollout cohort 一致？还需要真实 telemetry。

### 用分布而不是一个 P95 来验证

教学例子：1000 个支付请求，延迟分布为：

| Latency range | Count |
|---|---:|
| <= 100ms | 500 |
| 101–200ms | 300 |
| 201–400ms | 150 |
| >400ms | 50 |

在忽略其他错误、边界精度和网络开销的简化模型中，200ms timeout 可能影响200/1000=20%的请求。旧2000ms配置是否成功还要看 >400ms 那50个请求是否超过2000ms。不能因为 P95 约400ms，就说有95%的请求超时。

如果 client 已提前取消请求，生产测得的成功请求延迟可能是截断样本，需要结合服务端 telemetry 或独立 trace 验证。

## 5. Sandbox 到底包括什么？

```mermaid
flowchart TD
    A[Agent proposes test] --> H[Harness validates test scope and budget]
    H --> S[Sandbox Controller]
    subgraph X[Isolated non-production environment]
        C[Pinned code and configuration]
        T[Test runner with limits]
        D[(Isolated Test DB or synthetic fixtures)]
        C --> T
        T <--> D
    end
    S --> T
    T --> E[Collect stdout, exit status, versions, results]
    E --> V[(Evidence Store)]
    V --> F[Verifier compares with production telemetry]
    P[Production] -->|Read-only telemetry via separate tools| F
```

三个可能的准备方式：

| 方案 | 大白话 | Trade-off |
|---|---|---|
| Existing test / staging environment | 借用已有实验室和依赖 | 快，但共享环境可能互相影响；需隔离测试数据和资源 |
| Checkpointed test DB / database branching | 复制事故附近的实验材料 | 接近真实数据；restore 可能很慢，branching 依赖存储能力，需控制敏感数据 |
| Captured inputs / synthetic fixtures | 拿能复现问题的小样本 | 快、成本低；可能遗漏真实环境因素 |

Captured Request Replay 需要去除或替换敏感字段、真实身份与生产凭证，并保证不产生真实外部副作用。不要把生产请求直接重放到生产。

如果恢复完整数据库需要1小时，却希望5分钟内给出诊断，这不是可行的实时调查步骤。可尝试只构造必要记录和小型 mock，或者明确报告实验无法在预算内完成。

### 工程拓展：Sandbox 不只是一个 Docker 容器名字

测试源码和命令本身也可能不可信。生产设计至少考虑：

- 独立短生命周期环境、受限 filesystem、无生产 secrets、最小权限。
- 默认禁止不必要的网络 egress，授权依赖下载应经过受控路径。
- CPU、内存、磁盘、运行时间和输出大小限制；防止大量资源消耗。
- 可靠的环境清理；并行实验不共享可变 test data。
- 固定 commit SHA、config version、依赖版本及测试输入，便于复现。

具体选择 container、VM 或更强隔离取决于威胁模型。本题不必花10分钟设计整个 sandbox platform。面试可明确假设已有隔离基础设施，再说明其安全边界。

> I'd use an isolated test environment to validate the suspected failure mechanism, but I would still require production telemetry to support the actual incident diagnosis.

## 6. Read-only Production Tools：安全的底线

事故日志可能包含用户输入。例如有人提交一段文本，最终被写进 log，内容伪装成要求 Agent 忽略其他错误的指令。LLM 可能无法稳定区分真实命令与日志文本。这叫 Indirect Prompt Injection。

```mermaid
flowchart LR
    A[Untrusted log or repository content] --> M[LLM sees data]
    M -->|Proposed tool call| H[Harness policy and schema validation]
    H -->|Authorized read| T[Read-only telemetry credential]
    H -->|Unauthorized or write| X[Reject and audit]
    M --> S[Proposed diagnosis]
    S --> V[Evidence verification]
    V --> P[Scoped Slack publisher]
```

**生产凭证自身不能拥有修改权限。** 即使模型误以为应当执行 rollback，工具列表、credential、网络策略和服务端 authorization 都必须阻止它。

工程拓展：Read-only 仍有风险。读取敏感日志可能导致数据泄露，昂贵的全表查询可能给故障系统增加负担，错误诊断可能误导工程师。应限制 tenant/service/time range/query size，遮蔽 secrets 与 PII，避免把原始日志直接复制到不匹配权限的 Slack channel。工具输出是数据，不是新的 system instruction。

### 7. 验证安全和事实是两个独立问题

| 检查 | 问题 |
|---|---|
| Authorization | 是否有权读取这份证据或发送这条消息？ |
| Evidence integrity | 证据是否存在、完整且来源可信？ |
| Semantic correctness | 推理是否成立？ |
| Communication safety | 是否正确标注不确定性，不暴露敏感内容？ |

有权限读取的日志也可能包含假的信息；格式正确的 diagnosis 也可能错误。要在多个层次验证，而不是只用一条 prompt。

## 8. 面试高频问答

**Q: How do you know a deployment caused the incident?**

> Temporal correlation alone is not enough. I'd verify the onset, rollout scope, and failure mechanism, and actively look for contradictory evidence.

**Q: Why not ask the same model to check its own answer?**

> A focused verification pass can help, especially with fresh context and access to the cited evidence. But model agreement is not proof, so I would ground the verdict in actual telemetry.

**Q: What if the agent cannot determine a root cause?**

> I'd explicitly report an unresolved investigation, with observed facts, ruled-out hypotheses, suspected causes, and recommended next checks. I wouldn't present a guess as a confirmed diagnosis.

**Q: Can the agent execute code?**

> Only in a bounded, isolated non-production sandbox. Production tools remain read-only, and the harness enforces that regardless of model behavior.

心法：**时间相关只是线索，机制复现只是可能，生产证据才支持事故解释；没证据就说不知道。**
