# Evidence Discovery：让 Agent 知道去哪里找证据

## 1. 为什么有工具仍然可能调查得很慢？

你刚入职一家公司，老板说「去找 Checkout 的错误」。你不知道 Sentry 项目叫什么、Log Workspace 在哪里、GitHub Repo 是哪个、部署系统怎样查询。你可能花半小时只是找入口。老员工却能一分钟打开正确的 Dashboard。

模型也一样。给它一百个工具，不等于它知道用哪个工具、查哪个 service name。

例如：

| 系统 | Checkout 对应的名字 |
|---|---|
| Alerting | checkout-api |
| Sentry | storefront |
| GitHub | commerce-backend |
| Logs | service.name=checkout-api, env=prod |
| CI/CD | checkout-production-pipeline |

如果模型直接用 checkout-api 搜 Sentry 可能查不到结果。查不到不表示没有错误，可能只是使用了错误的 identifier。

## 2. Good Solution：Service Mapping / Service Catalog

维护服务到各个调查入口的映射。类似公司的通讯录，知道财务经理的名字，就能找到他的部门、邮箱、办公室和电话。

```mermaid
flowchart LR
    L[Investigation Loop] <-->|get_service_context| T[Service Context Tool]
    T <-->|Lookup checkout-api| D[(ServiceMapping in Postgres)]
    D -.-> M[Sentry storefront]
    D -.-> R[Repository commerce-backend]
    D -.-> P[Deployment Pipeline]
    D -.-> G[Log Filters]
```

简单表结构（工程拓展，教学 SQL）：

```sql
CREATE TABLE service_mapping (
    tenant_id TEXT NOT NULL,
    service_id TEXT NOT NULL,
    environment TEXT NOT NULL,
    sentry_project TEXT,
    log_filter TEXT,
    repository TEXT,
    pipeline TEXT,
    updated_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, service_id, environment)
);
```

字段里的配置是受信任服务目录生成的，不是模型写的。Harness 用它解析工具参数、限制查询范围。若存在多个 region 或 account，可扩展 key 或建立映射子表。

因为 Alert 已包含 service_id，第一次 Model Call 可以直接加入对应映射，不必先花一次工具轮次才知道查询哪个项目。

### 来源与刷新

- 从已有 Service Catalog 或 onboarding 配置导入。
- 部署完成时更新相关映射。
- 定期校验目标资源是否存在并修复漏更新。
- 保存版本与 last_updated；不知道的映射显式标成 unknown，而不是凭空补一个。

这样做减少的是重复寻找入口的时间，不是保证 Agent 一定找到了根因。

## 3. Great Solution：Dependency Graph

Service Mapping 回答「这个服务去哪里查」；Dependency Graph 回答「这个服务和谁有关系」。

你住在一栋楼，厨房没有水，可能是厨房水龙头坏了，也可能整栋楼的水管坏了。你需要沿着管线查，而不是只换厨房水龙头。

```mermaid
flowchart LR
    C[Checkout] -->|calls| P[Payments]
    P -->|uses| D[(Payments DB)]
    C -->|calls| I[Inventory]
    I -->|uses| R[(Inventory DB)]
```

Nodes = 服务、数据库等；Edges = calls、uses 等有方向的关系。

如果 Checkout 报警，Agent 可以先查 `get_dependencies(checkout)`，看到 Payments，再查 Payments 的指标和日志。不需要把所有服务的所有关系塞进 Prompt。

### Upstream 和 Downstream

Checkout 调 Payments：从 Checkout 看，Payments 是 downstream dependency；从 Payments 看，Checkout 是 upstream caller。

- 查 downstream：为什么我的调用失败？
- 查 upstream：我的失败影响了谁？

两种方向都可能需要。依赖边不是因果边，它只提示可能的传播路径。

## 4. 为什么不一定需要 Graph Database？

一个 Graph 本质是点和边。边也可以用一张关系表存。

```sql
CREATE TABLE relationship (
    tenant_id TEXT NOT NULL,
    environment TEXT NOT NULL,
    from_id TEXT NOT NULL,
    to_id TEXT NOT NULL,
    relation_type TEXT NOT NULL,
    last_seen_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, environment, from_id, to_id, relation_type)
);
CREATE INDEX relationship_reverse_idx
ON relationship (tenant_id, environment, to_id, from_id);
```

举例：

| from_id | to_id | type |
|---|---|---|
| checkout | payments | calls |
| payments | payments-db | uses |
| checkout | inventory | calls |

```sql
SELECT to_id, relation_type, last_seen_at
FROM relationship
WHERE tenant_id = :tenant
  AND environment = :env
  AND from_id = :service;
```

`:tenant` 等是参数占位符（由所用数据库客户端绑定）。主键前缀覆盖此方向的查询，反向查询有单独索引。

```mermaid
flowchart TD
    G[Dependency relationships] --> D[(Postgres Relationship table)]
    T[get_dependencies checkout] -->|Query by from_id| D
    D --> P[Payments and Inventory]
    P --> N[Fetch service mappings and telemetry as needed]
```

一两跳的邻居查找很简单，Postgres 足够作为起点。如果以后需要大规模多跳 traversal、复杂路径查询、实时拓扑分析，再考虑专门图存储。不要因为看到 Graph 就条件反射上 Neo4j。

工程拓展：有环依赖 A→B→A 时需要 visited set；限制 depth、fanout 和查询预算。大规模服务图不能无限 BFS。对时效敏感的事故优先按实际失败路径和 evidence 排序，而不是平铺所有邻居。

## 5. Graph 怎么自动构建？

```mermaid
flowchart TD
    C[Service Catalog] --> J[Topology Sync Job]
    P[Deployment and Config Events] --> J
    T[Recent Distributed Traces] --> J
    O[Existing Observability Service Map] --> J
    J --> V[Normalize IDs and validate scope]
    V --> D[(Mapping and Relationship Store)]
    D --> A[Investigation Context Tools]
```

### Distributed Trace 是什么？

想象包裹从你家到仓库、分拣中心、最后到快递站，每次交接都有一个 tracking ID。Trace ID 把一次请求的多个步骤串联。每一段工作叫 Span。

```mermaid
sequenceDiagram
    participant C as Checkout
    participant P as Payments
    participant D as Payments DB
    C->>P: Request with trace context
    P->>D: Database request
    D-->>P: Query result
    P-->>C: Payment response
```

OpenTelemetry instrumentation 可以记录 service.name、span 关系等信息，配合服务图构建逻辑识别调用关系。部署配置更适合发现数据库、队列等静态连接；trace 更适合发现实际被调用的关系。两者互补。

### Graph 可能错在哪里？

- 低频调用没被采样到（sampling bias）。
- 新部署刚切换依赖，映射还没刷新。
- 同一个 service ID 在不同 region 对应不同实例或依赖。
- 老关系已经不用了，却仍在图里。
- Trace propagation 不完整，链路断裂。

所以 Graph 是导航地图，不是绝对完整的真相。即使图上没有 Payments，如果当前错误日志明确指向 Payments，仍应允许在授权范围内直接调查。不要把 graph 的存在当成访问授权。

## 6. Memory：记住以前怎样解决问题

老员工记得三个月前 Checkout Timeout 是怎么查出来的：比较 Payments 延迟与 Checkout 的 timeout。他下一次可以直接跑那条查询，省掉很多探索。

Agent 可以通过 Investigation Memory 保存有用的方法。注意，不是把所有旧事故的最终根因直接告诉模型，也不是让模型自己无限写长期记忆。

```mermaid
flowchart LR
    I[Resolved Investigation] --> H[Engineer confirms outcome]
    H --> J[Background memory extraction]
    J --> N[(Investigation Notes)]
    A[New Alert] --> R[Retrieve by service and symptoms]
    N --> R
    R --> M[Initial Context]
    M --> T[Run suggested query on current evidence]
```

记录示例：

```json
{
  "service_id": "checkout",
  "symptoms": ["payments_timeout", "elevated_5xx"],
  "useful_check": "Compare actual downstream latency distribution with client timeout configuration",
  "why": "Helps distinguish downstream degradation from client-side timeout reduction",
  "validated_by": "incident_review",
  "source_investigation_id": "inv_previous"
}
```

记住「查哪条路」比记住「上次是什么根因」更有用。同样的症状这次可能来自不同原因。

简单方案用 Postgres 查询 service、symptom 标签、时间；数据量大、描述差异大时，才考虑全文检索或向量检索，并始终过滤 tenant 和环境权限。

### 工程拓展：Memory 与 Evals 的时间边界

历史回放测试2026年11月9日的事故时，不能让 Agent 检索11月10日才从该事故生成的经验笔记。否则就像让学生看了答案再考试。Memory、service graph、部署映射同样需要按评估 cutoff 版本化。详细见第07章。

## 7. 面试英文句型

> I'd precompute service-to-source mappings so the agent doesn't waste model calls discovering identifiers during an outage.

> A dependency graph lets the investigator follow evidence beyond the alerted service. I'd start with an indexed relationship table in Postgres.

> Historical investigations provide useful starting points, not proof of the current cause. The agent must validate those leads against current telemetry.

记忆口诀：**通讯录找入口，地图找邻居，经验找方法，实时证据定结论。**
