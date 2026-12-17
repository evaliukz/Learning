# 01 任务生命周期与 API Design

## 1. 把任务当成有自己身份证的业务对象

想象你在餐厅点了三份饭。店员给你一个号码 A123。你不必知道是谁做饭，只要问 A123 好了没有。

同理，一个 Job 是可以独立查询、重新执行、取消或审计的业务对象，而不只是内存中的一个线程。

### 提交任务

```http
POST /jobs
Idempotency-Key: report-request-abc
Content-Type: application/json

{"type":"annual_report","year":2025}
```

服务器快速校验身份、权限、参数、配额，然后可靠登记任务。

```http
HTTP/1.1 202 Accepted
Location: /jobs/j123
Content-Type: application/json

{"job_id":"j123","status":"PENDING","status_url":"/jobs/j123"}
```

`202 Accepted` 表示接受处理，不表示报告已经生成。也可以按 API 语义使用创建资源的 `201 Created`，但要明确状态仍未完成。

### 查进度

```http
GET /jobs/j123
```

```json
{
  "job_id": "j123",
  "status": "PROCESSING",
  "stage": "rendering_pdf",
  "progress": 65,
  "updated_at": "2026-12-09T12:00:00Z"
}
```

65% 只有在有可靠工作量分母时才有意义。无法估算时展示当前阶段、已运行时间、队列等待状态，比虚假的百分比好。

完成时：

```json
{
  "job_id": "j123",
  "status": "COMPLETED",
  "result_url": "/jobs/j123/result"
}
```

结果 API 应验证用户是否拥有任务，然后返回文件或短期签名下载 URL（Presigned URL）。不要把内部存储凭证放进响应。

### 取消任务（工程拓展）

```http
POST /jobs/j123/cancel
```

尚未执行的任务可标记取消，Worker 取到旧消息时检查状态并跳过。正在执行的任务需要协作式取消（Cooperative Cancellation），例如在每个安全检查点检查取消标志。已发出的邮件不可能凭空撤回，已扣款需要单独的补偿动作。

## 2. Job State Machine（状态机）

大白话：取衣单不能从「还没收衣服」直接变成「已被领走」。每一种合法的状态变化要先定义好。

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING: Claim job
    PROCESSING --> COMPLETED: Result committed
    PROCESSING --> RETRY_WAIT: Transient failure
    RETRY_WAIT --> PENDING: Retry scheduled
    PROCESSING --> FAILED: Permanent failure or attempts exhausted
    PENDING --> CANCELLED: Cancel before start
    RETRY_WAIT --> CANCELLED: Cancel before retry
    PROCESSING --> CANCEL_REQUESTED: Request cancellation
    CANCEL_REQUESTED --> CANCELLED: Work stopped safely
    CANCEL_REQUESTED --> COMPLETED: Already committed
    CANCEL_REQUESTED --> FAILED: Terminal failure
    COMPLETED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

这是教学版状态机，产品可根据是否支持取消和超时增加状态。不要把 FAILED 和 RETRY_WAIT 混成一个状态，否则用户看见失败后任务又突然开始执行，会很困惑。

| 状态 | 对用户意味着什么 |
|---|---|
| PENDING | 已接单，等待处理 |
| PROCESSING | 正在执行 |
| RETRY_WAIT | 遇到可恢复错误，等待再次尝试 |
| COMPLETED | 结果已可靠保存并可访问 |
| FAILED | 达到失败终点，需要人工处理或重新提交 |
| CANCELLED | 不再执行；不保证已发生的副作用消失 |

### Job DB 的最小 Schema

```sql
CREATE TABLE jobs (
    job_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    user_id UUID NOT NULL,
    job_type TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash TEXT NOT NULL,
    status TEXT NOT NULL,
    input_ref TEXT,
    result_ref TEXT,
    attempt_count INTEGER NOT NULL DEFAULT 0,
    lease_epoch BIGINT NOT NULL DEFAULT 0,
    lease_until TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    error_code TEXT,
    UNIQUE (tenant_id, user_id, idempotency_key)
);
CREATE INDEX jobs_owner_created
    ON jobs (tenant_id, user_id, created_at DESC);
```

这是 PostgreSQL 教学示例。`request_hash` 用于判断同一个 key 是否被用于不同参数；`lease_epoch` 后面解释。状态更新使用条件更新而不是无条件覆盖。`input_ref` 和 `result_ref` 保存对象存储地址或数据库记录标识。

## 3. Queue、Job DB 和 Object Storage 各放什么？

```mermaid
flowchart TD
    A[Job j123] --> D[(Job DB: status and metadata)]
    A --> Q[Queue: job ID and routing info]
    A --> S[(Object Storage: input CSV and output PDF)]
```

- DB：订单本，长期查询状态的权威来源（System of Record）。
- Queue：待办任务的交接工具，不适合给每个用户查询历史详情。
- Object Storage：仓库，存放体积大的文件。

### 数字直觉：为什么 Queue 不应该装整部电影？

假设有 100K 个视频转码任务，每条消息如果直接塞 100 MB 视频：

`100K × 100 MB = 10 TB`

如果每条队列消息只放 1 KB 的 job ID、对象地址和类型：

`100K × 1 KB = 100 MB`

两者相差 100,000 倍。视频仍然需要保存在 Object Storage，但 Queue 不必再存一份巨大的内容，也不必在每次重投递时重复传输整个视频。实际消息大小限制因队列而异，传引用是一种通用策略。

对于大文件，API 可以授权客户端直接上传到对象存储，再提交处理任务；服务端确认上传完成、权限和对象版本后才允许任务读取。

## 4. 独立扩展 API 和 Worker（Independent Scaling）

```mermaid
flowchart LR
    C[Client] --> A[Lightweight CPU API Servers]
    A --> D[(Job DB)]
    A --> Q[Video Job Queue]
    Q --> W1[GPU Worker 1]
    Q --> W2[GPU Worker 2]
    Q --> W3[GPU Worker 3]
    W1 --> S[(Output Object Storage)]
    W2 --> S
    W3 --> S
```

餐厅的收银台只需要一台便宜电脑，厨房才需要昂贵的烤箱。没有必要每个收银台都配一套烤箱。

同样，登录、查询状态、提交任务不需要 GPU；视频编码或 LLM inference 可能需要 GPU。让它们使用独立的部署与扩缩容策略。

## 5. 从提交到完成的完整流程

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant D as Job DB
    participant Q as Queue
    participant W as Worker
    participant S as Object Storage
    C->>A: POST /jobs
    A->>D: Create PENDING job
    A->>Q: Publish job ID
    Q-->>A: Durable acceptance if configured
    A-->>C: 202 and job ID
    W->>Q: Receive job
    W->>D: Read details and claim PROCESSING
    W->>W: Generate PDF
    W->>S: Store result
    W->>D: Commit COMPLETED and result reference
    W->>Q: ACK message
    C->>A: GET /jobs/j123
    A->>D: Read status
    A-->>C: COMPLETED and download endpoint
```

关键顺序：先保存有效结果，再将状态设为完成，再确认队列消息。这个图是基础路径，失败处理需要额外机制。

## 6. 工程拓展：DB 写成功、Queue 写失败怎么办？

这是非常值得主动提出的 Senior SDE 深挖题。

店员把衣服登记进本子，正准备给师傅递单时停电了。顾客已经拿到取衣单，但师傅永远没收到任务。

```mermaid
sequenceDiagram
    participant A as API Server
    participant D as Job DB
    participant Q as Queue
    A->>D: INSERT job j123
    D-->>A: Commit success
    A-xQ: Publish failed or process crashed
    Note over D: PENDING job remains without a message
```

反过来先写 Queue，可能 Worker 拿到 job ID 时 DB 还不存在该记录。两个独立系统不能靠简单调整调用顺序获得原子性。

### Transactional Outbox 一张订单，附一张待派发的小票  + Relay 接力转发消息

在同一个数据库事务中创建 Job 与 Outbox 记录：

```sql
BEGIN;
INSERT INTO jobs (...) VALUES (...);
INSERT INTO outbox (event_id, job_id, event_type)
VALUES ('e123', 'j123', 'JobCreated');
COMMIT;
```

上述为 SQL 伪代码，省略完整字段。Outbox 是待发送事件表。Relay 可以轮询该表，也可以使用 CDC（Change Data Capture）读取数据库变更。它发布消息并记录发送进度。

```mermaid
flowchart LR
    C[Client] --> A[API]
    A -->|Single DB transaction| D[(Jobs and Outbox)]
    A -->|202 after commit| C
    D --> R[Outbox Relay or CDC]
    R --> Q[Durable Queue]
    Q --> W[Worker]
    W -->|Status update| D
```

Relay 就是中继、接力转发。 在系统设计中，一个 Relay Server 就像一个中间人，负责接收消息，再把消息转发给目标，而不一定负责处理业务逻辑。在 Real-Time Updates 系统中，Backend 产生了一条消息，但不知道用户连接在哪台服务器上。Relay 可以将消息转发给维护该用户 WebSocket 连接的服务器。

记忆心法：Relay = 接力员，负责把消息从一个地方传到另一个地方。

Relay 可能在消息发成功之后、标记已发送之前崩溃，因此可能重复发布。Worker 仍需要幂等处理。Outbox 解决的是「任务登记和发送意图一起保存」，不是保证网络调用 exactly once。

Queue 暂时不可用时，只要 DB 和 Outbox 能可靠工作、系统有足够容量与恢复机制，就可以在产品允许的范围内继续接单。超过积压或时延预算应拒绝新任务；DB 也失败时不能谎称接单成功。

### 更简单的选择：直接使用 DB 当任务队列

小规模系统可以在数据库里保存待办任务，并用后台 poller 原子领取（例如 `SELECT ... FOR UPDATE SKIP LOCKED` 加短事务更新状态/lease）。不要在锁内执行 45 秒报告。优点是省去 DB/Queue 双写；代价是轮询负载、竞争与可见性功能需要自己实现。规模复杂后再引入独立 Queue。

## 7. 怎么通知用户？Polling、SSE、WebSocket

用户不用一直打开提交报告的 HTTP 请求。

```mermaid
flowchart TD
    D[(Job DB)] --> A[Status API]
    A -->|Polling| C[Browser]
    D --> P[Status Change Event]
    P --> G[SSE or WebSocket Gateway]
    G --> C
    P --> N[Email or Push Notification]
```

| 方案 | 何时选 |
|---|---|
| Polling | 几秒延迟可以接受、最简单 |
| Long Polling | 等待一次低频完成事件 |
| SSE | 希望单向实时进度或 token 输出 |
| WebSocket | 已经有高频双向实时通信需求 |
| Email / Push | 用户关闭页面后仍需要提醒 |

例如 10K 个等待中的页面，每 5 秒轮询一次：`10K / 5 = 2K QPS`。不要每 10ms 查询。按任务类型、预计时间自适应退避，加随机 jitter，避免同时刷新。通知只是提醒，任务状态仍应可独立查询。SSE 断线后重新读权威状态，必要时重放事件；关闭浏览器不等于取消后台任务。

## 8. 面试记忆卡

> I'll return a job ID after durable acceptance, store job status in a database, and use a queue to hand work off to dedicated workers. Large inputs and results will live in object storage. Clients can poll the status endpoint or subscribe to updates.

**心法：收据不是成品；大文件进仓库，小票走队列；先可靠记账，再告诉用户接单成功。**
