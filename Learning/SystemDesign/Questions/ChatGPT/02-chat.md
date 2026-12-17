# 02 · 从能聊天的最小系统，推到能独立运行的 Run

[目录](README.md) · 上一章 [需求与估算](01-scale.md) · 下一章 [流式输出](03-streaming.md)

## 第一次画图，只要能问能答

客户发来「坐火车去海边，帮我安排两天行程」。先给出最容易解释的同步版本（Synchronous request/response）。

```mermaid
flowchart TD
  C["Web / Mobile"] <-->|"HTTP"| G["API Gateway"]
  G <--> A["Chat Service"]
  A <-->|"写问题和最终回答"| P[("Postgres")]
  A <-->|"等完整回答"| W["Inference Service / GPU"]
  style W fill:#fef3c7,stroke:#d97706,color:#78350f
```

先把登录身份和问题交给网关，Chat Service 存问题、调用模型，GPU 算完全部文字，Chat Service 存回答，再回给浏览器。这个版本能用，用户可能盯着空白页等 30 秒。

**为什么拆开 Chat Service 和 Inference Service？** 像图书馆的借阅柜台和少量专业翻译员。翻目录的人变多时可以加柜台。翻译长报告的人变多时，加柜台并不会让报告更快翻完。

| 部件 | 主要职责 | 瓶颈怎么看 |
|---|---|---|
| Web / mobile client | 输入、显示、断线重连 | 首屏时间、文本是否重复 |
| API Gateway / Load Balancer | 认证、基础限流、路由到健康实例 | 请求率、连接数、超时 |
| Chat Service | 核对归属、读写消息、组织模型输入、协调生成 | 数据库访问、CPU、活跃流 |
| Postgres | 保存聊天、消息和任务最终状态，充当权威记录（system of record） | 写入、索引、热点、存储 |
| Inference Service | 常驻模型权重，使用 GPU 生成文字 | 等候时间、token/s、显存 |

Chat Service 的「无状态」（stateless）指业务正确性无需依赖某台机器的私有内存。打开的连接和缓冲区仍然在那台机器上。机器重启后，客户端要重新接入，服务端才能从共享状态恢复。

## 第二次画图，解开「能看到历史」和「能听懂追问」

```mermaid
flowchart TD
  C["浏览器"] --> G["Gateway"] --> S["Chat Service"]
  S -->|"侧栏按最近活动查"| A[("chats")]
  S -->|"打开会话后分页读取"| B[("messages")]
  B -->|"取本轮需要的历史"| P["按角色和顺序组装 prompt"]
  S -->|"本轮新问题"| P
  P --> W["Inference Service"]
  W -->|"保存最终回答"| B
```

手机打开会话时，界面只是从数据库读过去的文字。你按下发送，服务端才组织这轮真正交给模型的输入。一条简单追问可以长这样。

```json
[
  {"role":"system","content":"用中文回答，注意用户给的出行限制。"},
  {"role":"user","content":"想坐火车去海边，帮我安排两天行程。"},
  {"role":"assistant","content":"第一天坐火车，第二天上午沿海散步。"},
  {"role":"user","content":"如果下雨呢？"}
]
```

只给模型最后一句，它很难知道你要改哪一天。把前几轮带上，它才知道要保留火车、替换户外活动。**人往上翻了几页，和模型本轮要读多少历史，可以分别决定。**

## 三个名词为什么会长成四个

一开始有 **User**（谁）、**Chat**（哪本聊天簿）、**Message**（哪条文字）。现在问一个问题，模型算到一半被叫停，数据库里还没有完整回答，该把「正在生成」和「已用多少额度」记在哪儿？

引入 **Run**，表示为某一条用户消息执行的一次生成尝试。有了它，浏览器重连、排队、取消、计量都能指向同一件事。

```mermaid
flowchart TD
  U["User U7 · 账户和等级"] --> C["Chat C8 · 海边旅行"]
  C --> M["Message M9 · 如果下雨呢"]
  M --> R1["Run R1 · 中途取消"]
  M --> R2["Run R2 · 用户要求重新生成"]
  R2 --> A["Message M10 · 最终答复"]
  C -.-> A
  style R1 fill:#fee2e2,stroke:#e11d48,color:#881337
  style R2 fill:#dcfce7,stroke:#16a34a,color:#14532d
```

| 表 | 核心字段示例 | 解决的查询 |
|---|---|---|
| users | userId, tier | 谁在用、享有什么预算 |
| chats | chatId, userId, title, createdAt, updatedAt | 侧栏列出我的聊天 |
| messages | messageId, chatId, seq, role, content, tokenCount | 这次对话中按顺序说了什么 |
| runs | runId, chatId, inputMessageId, outputMessageId, status, model, inputTokens, maxOutput, outputTokens | 这次生成到哪了、算了多少 |

`inputMessageId` 指向触发生成的问题。`outputMessageId` 在完成前允许为空。一个 User 有很多 Chat，一个 Chat 有很多 Message。同一次网络重试要拿回原来的 runId，用户明确要求再生成才创建新 Run。

### 进阶 · 侧栏如何翻页

给 chats 建 `(userId, updatedAt DESC, chatId DESC)` 索引，同一时间的会话用 chatId 打破平局。messages 可用唯一键 `(chatId, seq)`。数据库在每个 chat 内分配稳定递增的 seq。

```sql
SELECT seq, role, content
FROM messages
WHERE chat_id = $1 AND seq < $2
ORDER BY seq DESC
LIMIT $3
```

若上一页最后看到 91，本页取小于 91 的最近记录，模型使用时把它们翻回时间正序。查询前先检查 chat 所属用户。**Cursor** 可以理解为书签。「从第 91 条往前翻」比「每次跳过 10 条」更能抵御新消息插到前面。侧栏排序字段可能更新，严格一致的长分页还需要快照或客户端去重。

## API 如何随着需求变化

| 意图 | HTTP 接口 | 结果 |
|---|---|---|
| 新对话 | `POST /chats` | `201` 和 chatId |
| 提问，起初同步 | `POST /chats/{chatId}/messages` | 等完整 Message |
| 提问，改成异步 | 同一 POST，带 content 和幂等键 | `202 Accepted` 和 runId |
| 收答案 | `GET /runs/{runId}/stream` | SSE 流 |
| 查状态，故障恢复用 | `GET /runs/{runId}` | 状态和可用的 outputMessageId |
| 停止 | `POST /runs/{runId}/cancel` | 已接收取消或返回现有终态 |
| 左侧历史 | `GET /chats?cursor=...&limit=20` | 会话列表与下一页书签 |
| 打开对话 | `GET /chats/{chatId}/messages?cursor=...&limit=30` | 某一页消息 |

谁发请求由已验证的登录会话或 JWT 决定。每次读 chat、重放 run、取消 run 都从服务端核对所属用户。知道 runId 并不代表拥有访问权。

## 一次尝试的一生

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> streaming: worker claims run
  queued --> cancelled: cancel before start
  queued --> failed: deadline exceeded
  streaming --> done: answer committed
  streaming --> cancelling: stop requested
  cancelling --> cancelled: worker stopped
  streaming --> failed: worker lost
  done --> [*]
  failed --> [*]
  cancelled --> [*]
```

这里简化成 Worker 领任务即进入 streaming。需要精细测量时能再拆出 prefill 和 first-token 时间戳。增加 cancelling 是为了区分「用户提出停止」与「GPU 真释放了」。

### 网络抖了一下，生成两次怎么办？

假设发送成功，返回 runId 的响应却丢了。浏览器重发时沿用同一个 `Idempotency-Key`。数据库给 `(userId, chatId, key)` 建唯一约束，重复且请求内容相同就返回原 runId。相同 key 却换了问题应拒绝。别按文字内容去重，用户可能真的想把同一句话再问一遍。

**进阶**　一个可选方案是在同一个短事务里保存用户消息、Run 和一条待派发记录（Transactional Outbox）。后台再可靠投递到队列。若写库后进程崩了，派发记录仍在。若投递两次，Worker 用条件更新抢占 queued 状态，只有一个实例获得执行权。额外的派发延迟也要算进 TTFT。

允许侧栏更新晚一点，同时保证刚提交的问题不会在本轮上下文里消失或重复。简单起点是同一 chat 只允许一个活跃 Run，写入时固定历史截止序号。如果要同时支持多个活跃分支，还需定义每次生成基于哪份历史。

> “A message stores what was said. A run tracks one attempt to generate a reply. I can reconnect to the same run, cancel it, or account for its cost even if the reply never finishes.”

**复述题**　关闭窗口后再打开，为什么先查 Run？如果运行中就接回流，如果已完成就读取对应的最终消息，如果失败就给出明确的重试选择。这个思路同样适用于生成报表、视频转码和长时间运行的 Agent。
