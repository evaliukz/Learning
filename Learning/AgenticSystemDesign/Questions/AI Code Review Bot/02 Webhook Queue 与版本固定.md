# 02 从 GitHub 接单到可靠 Worker：Webhook、Queue、Pinned Revision

> 记忆：前台收单，队列派单，Worker 干活；每个审查任务必须绑定一份不会变化的代码快照。

## 1. 为什么 GitHub PR 是系统的入口？

用户已经在 GitHub 里写代码、看 Diff、讨论修改。因此我们不必再为 Bot 设计一个复杂的网站。开发者在 PR 留言 `@review-bot please review` 即可触发。GitHub 本身负责代码托管，Bot 服务负责审查。

Webhook 是一个系统在事件发生时主动向另一个系统发送 HTTP 请求。它像洗衣店洗好衣服就发短信，而不是你每分钟去问衣服好了没有。

```mermaid
sequenceDiagram
    participant D as Developer
    participant G as GitHub
    participant A as Review Service
    D->>G: Comment requesting review
    G->>A: POST webhook
    A-->>G: Acknowledge accepted event
    Note over A,G: Review runs asynchronously
    A->>G: Publish review later
    G-->>D: Show comments and summary
```

- Polling：服务一直去 GitHub 询问是否有新评论。没有事件也有流量。
- Webhook：GitHub 有事件才通知我们。需要处理重复投递、失败重放、事件顺序等问题，不能把 webhook 当成天然可靠的队列。

面试不要在 GitHub API 的具体字段上花很多时间。写出 `POST /webhooks/github`，再说明需要获取 PR 元数据、Diff、仓库文件及发布评论的外部接口即可。

### 教学用事件内容

```json
{
  "deliveryId": "evt-1001",
  "repository": "acme/backend",
  "prNumber": 42,
  "requesterId": "dev-01",
  "comment": "@review-bot please review"
}
```

这是便于理解的简化内部表示，不是 GitHub webhook 的完整真实格式。生产中 delivery ID、签名等通常来自 HTTP headers，具体事件 payload 根据事件类型解析。

## 2. Core Entities：只需要三个业务名词

想象一家修车店。车的档案叫 Repository，一次检查叫 Review，发现刹车片有问题叫 Finding。

| Entity | 最重要的字段 | 为什么存 |
|---|---|---|
| Repository | repo_id, installation_id, tenant_id, scopes | Bot 被安装在哪，能读哪些代码、写哪些评论 |
| Review | review_id, repo_id, pr_number, requester_id, head_sha, base_sha, status, delivery_id | 这一次审查的目标和固定版本，避免任务重放时换题 |
| Finding | finding_id, review_id, path, line, severity, explanation, evidence, github_comment_id | 问题、证据、发布状态及外部 ID |

```mermaid
erDiagram
    REPOSITORY ||--o{ REVIEW : receives
    REVIEW ||--o{ FINDING : discovers
    REPOSITORY {
        string repo_id PK
        string tenant_id
        string installation_id
        string permission_scope
    }
    REVIEW {
        string review_id PK
        string repo_id FK
        int pr_number
        string head_sha
        string base_sha
        string status
        string delivery_id UK
    }
    FINDING {
        string finding_id PK
        string review_id FK
        string path
        int line
        string severity
        string explanation
        string publish_status
        string github_comment_id
    }
```

选择 Postgres 是合理起点，因为查询按 review ID、repo ID 和 PR 编号进行，关系明确，并且需要唯一约束、状态转换和事务。不用一开始就 Sharding。源码的权威存储仍是 GitHub；我们只在 Worker 准备必要 checkout，可以清理重建。不要把每份完整源码塞进 Postgres。

### 工程拓展：实际落盘哪些状态

Review 可另外保存 deadline、actual spend、reserved spend、attempt、checkpoint_ref、lease epoch；Finding 可保存 reviewer verdict、verifier verdict 和 publish marker。长对话或大型工具返回放进受控对象存储，数据库只保留引用和校验信息。访问权限、保留时间与源码同等严格。

## 3. 第一步架构：先解决接单，完全不需要模型

```mermaid
flowchart LR
    G[GitHub] -->|Webhook| S[Review Service]
    S -->|Save review| D[(Postgres)]
    S -->|Review ID| Q[Durable Review Queue]
    S -->|ACK after durable enqueue| G
    Q -->|Deliver review ID| W[Review Worker]
    W -->|Load review and save progress| D
    W -->|ACK after durable completion| Q
```

逐步推演：

1. Review Service 收到 comment event。
2. 验证 webhook signature、event type、是否明确提到 Bot、发起者是否有权限触发该仓库审查。验签和 Authorization 是不同检查。
3. 读取 PR metadata，确定 base SHA 和 head SHA，创建 Review。
4. 将 review ID 写进 Durable Queue。成功后尽快返回 2xx，不需要等待完整审查。
5. Worker 领取 job，从 DB 读目标版本和当前状态，执行任务。
6. 结果与发布状态可靠保存之后，再确认 Queue 消息。

Queue 里面只存 `review_id`，不是整个 Git checkout，也不是模型历史。队列像订单小票，数据库和对象存储像订单本和仓库。

> The webhook handler should only validate and durably accept the review. A background worker owns the long-running investigation.

### 2xx、202 和 ACK 不要混淆

HTTP 2xx 是告诉事件发送方这次 HTTP 接收成功；Queue ACK 是告诉消息系统该任务已经安全处理（或按队列协议提交 offset）。两者不是同一个 ACK。返回 HTTP 202 只表示接受异步工作，不保证审查最终成功。对 webhook 按发送平台的确认约定返回即可。

## 4. 工程拓展：DB 写成功，入队失败怎么办？

假设你在修车店登记了客户，但没有给维修师傅发工单。客户收到接单成功，车却永远没有人修。这叫 Dual-write gap。

仅靠「先写数据库，再写 Queue」没有跨系统原子性：

| 故障 | 风险 |
|---|---|
| DB 写成功，Queue 写失败 | 任务停留 QUEUED 状态但没有消息 |
| Queue 写成功，DB 写失败 | Worker 找不到 Review |
| Queue 成功但 ACK 丢失 | 发送者可能重复提交同一事件 |

推荐 Transactional Outbox：

```mermaid
sequenceDiagram
    participant G as GitHub
    participant S as Review Service
    participant D as Postgres
    participant R as Outbox Relay
    participant Q as Queue
    G->>S: Verified webhook
    S->>D: Atomic transaction Review + Outbox
    D-->>S: Commit
    S-->>G: HTTP 2xx
    R->>D: Read unpublished outbox rows
    R->>Q: Publish review_id
    Q-->>R: Durable publish confirmation
    R->>D: Mark dispatched
```

这与前面的直接入队架构不同：在 Outbox 方案中，HTTP ACK 的依据是数据库已经可靠保存派发意图，即使 Queue 暂时不可用也可随后可靠派发。不需要同时实现两套流程。Relay 如果发布后宕机，仍可能重发，所以消费者必须幂等。

```sql
BEGIN;
INSERT INTO reviews (review_id, delivery_id, repo_id, pr_number, head_sha, base_sha, status)
VALUES (:id, :delivery, :repo, :pr, :head, :base, 'QUEUED')
ON CONFLICT (delivery_id) DO NOTHING;
-- 应用检查是否确实插入了一行；只有新任务才创建 outbox 记录。
INSERT INTO outbox (event_id, review_id, event_type)
VALUES (:event_id, :id, 'REVIEW_REQUESTED');
COMMIT;
```

这是教学伪 SQL：若第一条 INSERT 没有新建记录，应跳过第二条并返回已有 Review。实际可用 CTE、唯一约束和明确事务分支落实，不能照抄无条件 INSERT。

还可以选择数据库 Job Table + Worker polling（`FOR UPDATE SKIP LOCKED` 短事务认领），小规模时省掉外部 Queue。选最简单的可靠方案，不必堆技术。

## 5. Pinned Revision：为什么一定要记录两个 SHA？

Git 分支名是会动的指针，Commit SHA 是确定的快照标识。

例如 PR #42 开始时：base B1，head H1。Agent 读了 `results.ts` 的 H1，接着开发者 push H2，Agent 如果用 `main` 或 `latest` 继续读 caller，看到的可能是 H2。这样就像拿旧版试卷和新版答案一起批改。你可能报告一个已经修复的 Bug，也可能把评论放到错误行。

```mermaid
sequenceDiagram
    participant G as GitHub PR
    participant W as Worker
    participant D as Review DB
    G-->>W: base B1 and head H1
    W->>D: Persist B1 and H1
    W->>G: Fetch diff and checkout pinned revisions
    Note over G: Developer pushes H2
    W->>W: All tool reads remain on H1
    W->>G: Fetch current head before posting
    G-->>W: H2
    W->>D: Mark superseded
```

### Base SHA / Head SHA 具体怎么用

- Head SHA：PR 所提出的新版本，审查工具默认读这个不可变 checkout。
- Base SHA：用来比较旧行为的固定版本。GitHub PR diff 常涉及 merge base；应记录实际用于比较的基准版本/merge-base 与 head，保证 Diff 和工具看到的基准语义一致。
- 测试可分别在 base 和 head 跑，以判断问题是否由 PR 引入。
- 文件内容、图索引、evidence、comment anchor 都要携带版本信息。

发布前重新检查当前 head。若变化，基线方案标记 SUPERSEDED 并提示重新请求。注意这个检查和 GitHub 接受评论之间可能仍有竞争窗口。发布时绑定正确 commit/line，处理平台的拒绝或过时评论，发布后可再核对；不能宣称一次 GET head 就提供跨服务原子性。

> I'll pin the review to immutable commit SHAs. Every tool read and finding must refer to the same snapshot, and I'll check the current PR head before publishing.

## 6. 工程拓展：Webhook 安全与去重

- Verify signature：使用原始 HTTP body 和共享密钥验证签名，常量时间比较；不信任 body 中自称的身份。
- Authorize requester：查 GitHub 安装、仓库权限以及谁允许触发任务，不能只因为看到 @mention 就运行昂贵模型。
- Deduplicate delivery：唯一 delivery ID，平台是否重复使用 ID 要按其实际协议验证；若同一 PR 有不同事件，是否允许新 review 是产品决策，不能把全部不同请求都当重复。
- Prevent self-trigger：忽略 Bot 自己发的评论及不支持的 event/action 类型。
- Bound admission：按 tenant/repo 限流、任务上限、成本配额；过载时明确失败或延迟处理。
- Minimal permission：GitHub App 的短期 installation credential 只留在可信服务，不交给模型。需要读 contents/PR 和适当评论权限，不需要 merge/write code 权限。

## 7. Review State Machine（工程拓展）

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING: claim
    RUNNING --> VERIFYING: candidates collected
    VERIFYING --> PUBLISHING: verified findings or summary
    PUBLISHING --> COMPLETED: result recorded
    RUNNING --> INCOMPLETE: time or budget limit
    VERIFYING --> INCOMPLETE: budget limit
    RUNNING --> SUPERSEDED: revision changed
    PUBLISHING --> SUPERSEDED: revision changed
    RUNNING --> FAILED: permanent error
    RUNNING --> QUEUED: retry after lease expiry
    VERIFYING --> QUEUED: retry from checkpoint
    PUBLISHING --> QUEUED: reconcile before retry
    COMPLETED --> [*]
    INCOMPLETE --> [*]
    SUPERSEDED --> [*]
    FAILED --> [*]
```

实际系统可在 incomplete 前先发布已验证的 Finding，保存 completion_reason 后进入 terminal state。状态机是理解用，不要求每个转换都画出；重要的是状态更新带预期版本或 attempt fencing，旧 Worker 不可覆盖新 Worker。

## 8. 本章面试题与速记

**Q: Why do you need a queue?**

> Reviews take minutes. A durable queue decouples acceptance from execution, absorbs bursts, and allows interrupted work to be picked up again.

**Q: Why store both SHAs?**

> A PR can change during review. Pinning the comparison and the checkout prevents us from mixing revisions.

**Q: What if your service crashes after creating the review?**

> I'd use a transactional outbox to atomically persist the review and the dispatch intent, then make delivery and consumption idempotent.

心法：接单成功不等于任务完成；提交编号不是分支名；先把事件记可靠，再承诺接收成功；队列提供重试机会，但不负责业务正确性。
