# High-Level Design：从告警到证据支持的报告

## 1. 先画不含 AI 的接单系统

事故调查可能耗时数分钟，但告警系统的 HTTP 请求不能等几分钟。好比洗衣店收到衣服就给你取衣单，而不是让你等到衣服洗完才承认收到了。

```mermaid
flowchart LR
    A[Alerting System] -->|Webhook| S[Investigation Service]
    S -->|Save Alert and Investigation| D[(Postgres)]
    S -->|Enqueue investigation ID| Q[Durable Queue]
    S -->|202 Accepted after durable acceptance| A
    Q -->|Deliver job| W[Investigation Worker]
    W <-->|Load state and save progress| D
    W -->|ACK after durable outcome| Q
```

这张图最重要的不是选 Kafka 还是 SQS，而是两个 ACK 的不同含义：

| ACK | 谁发给谁 | 承诺什么 |
|---|---|---|
| Webhook HTTP 202 | Service 给 Alerting | 任务可靠接收，不代表调查完成 |
| Queue ACK | Worker 给 Queue | 该消息已处理，结果已可靠落地 |

若 Service 刚收到告警就返回 202，然后机器宕机，告警可能永久丢失。若 Worker 先 ACK 再写结果，任务也可能永久丢失。顺序决定可靠性。

## 2. Core Entities：不要把所有东西都塞在聊天记录里

用医院比喻，Alert 是挂号单，Investigation 是病历，Evidence 是每份化验报告。即使模型忘记了某次化验结果，医生仍然能查阅原件。

```mermaid
erDiagram
    INVESTIGATION ||--o{ ALERT : groups
    INVESTIGATION ||--o{ EVIDENCE : collects
    INVESTIGATION ||--o{ PROGRESS_UPDATE : publishes
    INVESTIGATION ||--o{ CHECKPOINT : saves
```

核心三个实体：

| Entity | 字段示例 | 为什么 |
|---|---|---|
| Alert | id, service, triggered_at, summary, source_url | 记录是什么触发了调查；alert_id 去重 |
| Investigation | id, status, working_summary, conclusion, slack_channel_id, thread_id | 持久化一项工作和输出目的地 |
| Evidence | id, investigation_id, source, time_range, query, result | 保存事实来源和证据内容，供复核 |

Progress Update 和 Checkpoint 是工程拓展实体。另可添加 tenant_id、source_namespace、observed_at、collected_at、result_uri、truncated、query_status、预算、state_version。用明确的字段保存事实，不要只把所有状态写进一篇自然语言摘要。

### 为什么 Evidence 要保存 Query 和 Time Range？

两个人都说「错误率是10%」，一个查昨天，一个查今天。两个数字都可能正确，但不能直接比较。调查必须能回答：谁的数据？哪个环境？哪段时间？什么聚合口径？来自哪次查询？

例如：

```json
{
  "id": "e12",
  "investigation_id": "inv_42",
  "source": "prometheus",
  "service": "payments",
  "environment": "production",
  "time_range": {"start": "2026-11-09T13:55:00Z", "end": "2026-11-09T14:05:00Z"},
  "query": "payments latency histogram summary",
  "status": "ok",
  "result": {"p95_ms": 400, "sample_count": 10000},
  "truncated": false
}
```

这是教学数据。生产中需要保存精确查询、单位、region、聚合方式、时间语义、链接和原始结果（或不可变引用）。查询 API 返回 0 条与 API 请求失败必须区分。

## 3. API / System Interface

```http
POST /webhooks/alerts
Content-Type: application/json
```

```json
{
  "alert_id": "alert_123",
  "service": "checkout",
  "triggered_at": "2026-11-09T14:02:00Z",
  "summary": "Checkout error rate exceeded 5%",
  "source_url": "https://monitoring.example.invalid/alerts/123",
  "slack_channel_id": "incident_channel_42"
}
```

响应：

```http
HTTP/1.1 202 Accepted
```

```json
{"investigation_id": "inv_42", "status": "queued"}
```

真实接口按上游系统格式适配。校验 webhook 签名和来源、tenant、service mapping、已授权的 Slack channel；不能相信请求体里任意 channel 或随意访问 source_url。Slack 是本题的用户界面，不必额外设计查询进度的 HTTP API。

### 工程拓展：数据库和队列之间的 Dual-write Problem

如果先写 DB，再发 Queue，DB 成功但 Queue 失败，任务就卡在 queued。简单方案是重试并扫描卡住的任务，更稳健的方案是 Transactional Outbox。

```mermaid
sequenceDiagram
    participant A as Alerting
    participant S as Service
    participant D as Postgres
    participant R as Outbox Relay
    participant Q as Queue
    A->>S: Alert alert_123
    S->>D: Transaction: alert + investigation + outbox
    D-->>S: Commit
    S-->>A: 202 Accepted
    R->>D: Read unsent outbox
    R->>Q: Publish investigation ID
    Q-->>R: Durable acknowledgement
    R->>D: Mark outbox sent
```

基线方案是实际入队后才 ACK webhook；采用 outbox 时可以在持久化派发意图后返回 202，前提是 relay 可靠重试并监控积压。这是另一种明确的接收协议，不是把两种 ACK 随便混在一起。

`UNIQUE(tenant_id, alert_source, alert_id)` 保护重复投递。队列仍可能重复发送同一个 investigation_id，Worker 需要检查任务状态和 ownership。

## 4. 加上真正的 Agent

```mermaid
flowchart TD
    A[Alert Webhook] --> S[Investigation Service]
    S --> Q[Durable Queue]
    S --> DB[(Postgres: Alert Investigation Evidence)]
    Q --> W
    subgraph W[Investigation Worker / Harness]
        L[Investigation Loop]
        T[Read-only Tools]
        L -->|Validated tool arguments| T
        T -->|Tool results| L
    end
    L <-->|Context and tool requests| M[Model API]
    L <-->|Checkpoint and evidence| DB
    T --> P[Prometheus]
    T --> E[Sentry]
    T --> G[Centralized Logs]
    T --> C[CI/CD Config Feature Flags]
    T --> R[GitHub]
```

Agent Loop 是交互过程，而不是一个产品名字。你不需要先决定 LangGraph、Temporal、某个框架才能解释它。Worker 可以只是一个 Python 程序管理状态、调用模型、执行工具。

### Tool Definition 是什么？

像给新员工一本电话簿，不仅写电话号码，还写清楚每个部门能处理什么事情，以及打电话前需要提供什么信息。

```json
{
  "name": "query_metrics",
  "description": "Read a bounded metric summary for an authorized service and time range.",
  "parameters": {
    "type": "object",
    "properties": {
      "service_id": {"type": "string"},
      "metric": {"type": "string", "enum": ["error_rate", "latency", "request_count"]},
      "start": {"type": "string"},
      "end": {"type": "string"}
    },
    "required": ["service_id", "metric", "start", "end"],
    "additionalProperties": false
  }
}
```

除了 `query_metrics`，可以提供 `search_logs`、`get_exceptions`、`get_recent_deployments`、`get_config_changes`、`get_commit_diff`。Harness 根据真实授权和目录映射选择连接器和凭证。不要让模型随意拼接生产 API URL 或传入凭证。

## 5. 逐步演示：一次 Checkout 超时调查

以下是用于教学的虚构事故，不是实际线上事故。

| 时刻 | 已知或观察到的事实 | 下一步 |
|---|---|---|
| 14:02 | Checkout error rate 超过5% | 查询错误率时间线和异常类型 |
| 14:02:15 | 错误主要是 PaymentsTimeout | 查 Payments 请求延迟及变化 |
| 14:02:30 | Payments p95 约400ms | 对照 Checkout client timeout |
| 14:02:40 | 最近 timeout 从2s 改为200ms | 查生效时间、对应配置与 cohort |
| 14:03 | 部分请求超过200ms，错误随配置生效增加 | 验证假设与反证 |
| 后续 | 支持 timeout 改动与部分失败机制相关 | 发布带证据诊断或标记未解决 |

上面每一步都可能需要一次或多次工具调用。重要的是明确「观察」与「解释」的差别。P95 为400ms 不代表每个请求都超过200ms，也不能直接推出 80% 的请求会失败。需要查延迟分布、具体超时日志、配置生效范围和异常开始时间。

```mermaid
sequenceDiagram
    participant W as Worker
    participant M as Model
    participant T as Telemetry Tools
    participant D as Evidence Store
    W->>M: Alert + instructions + tool schemas
    M-->>W: Query checkout errors
    W->>T: Authorized bounded lookup
    T-->>W: PaymentsTimeout exceptions
    W->>D: Save evidence e1
    W->>M: e1 + result
    M-->>W: Query payment latency and config history
    W->>T: Parallel independent queries
    T-->>W: latency and timeout config
    W->>D: Save evidence e2, e3
    W->>M: e2, e3 + history
    M-->>W: Candidate cause and evidence IDs
    W->>D: Save proposed diagnosis
```

## 6. Agent Loop 伪代码（教学版）

```python
async def investigate(job):
    state = load_checkpoint(job.id)
    while not state.finished:
        if not budget.can_start_model_call(state):
            return finish_incomplete(state)
        reply = await call_model(build_context(state))
        persist_model_result_and_usage(state, reply)
        if reply.kind == "tool_calls":
            # Only independent calls may run concurrently.
            calls = validate_and_authorize(reply.calls, job.scope)
            results = await execute_bounded(calls, budget)
            evidence = persist_evidence(job.id, results)
            state.add_tool_exchange(reply, evidence)
            save_checkpoint(state)
        elif reply.kind == "conclusion":
            proposal = validate_schema_and_evidence_ids(reply, job.id)
            state.proposal = proposal
            save_checkpoint(state)
            return verify_and_finalize(state)
        else:
            handle_invalid_response_with_bounded_retry(state)
```

这是简化控制流，不是完整可运行 SDK。实际并行调用必须先预留预算，模型请求和 tool response 的 ID 需匹配，失败或中断要能恢复，不能无限重试。`validate_schema_and_evidence_ids` 只证明引用有效，不证明推理正确。Verifier 在后续章节展开。

结构化输出示例：

```json
{
  "status": "proposed",
  "likely_cause": "Client timeout reduction may be rejecting otherwise successful payment responses",
  "evidence_ids": ["e1", "e2", "e3"],
  "unresolved_questions": ["Verify rollout timing and affected cohort"],
  "next_checks": ["Compare timeouts by config version"]
}
```

## 7. 增加 Slack 汇报而不阻塞调查

```mermaid
flowchart LR
    I[Investigator] -->|Save evidence and working summary| D[(Postgres)]
    D -->|Read versioned snapshot| S[Summarizer]
    S <-->|Summary prompt and structured update| M[Model API]
    S --> P[Trusted Publisher]
    P -->|Thread updates| K[Slack]
    P -->|Save delivery result| D
    I <-->|Read-only queries| T[Source Systems]
```

调查员继续查数据，汇报员并行写摘要。二者可以使用同一模型，也可以使用不同模型。不是必须部署成两个微服务；在基线中，它们是 Worker 内两个不同逻辑角色。详细定时、去重见第06章。

## 8. 面试过渡句

> I'll separate alert acceptance from investigation execution, so the webhook can return quickly.

> Inside the worker, the model proposes the next query, and the harness validates and executes read-only tools. Every result is saved as evidence.

> The baseline covers the functional requirements. I'd now like to improve evidence discovery, parallel investigation, and diagnosis verification.

核心心法：**先接单，再查案；模型提出问题，工具寻找答案；原始证据和推理结论分开保存。**
