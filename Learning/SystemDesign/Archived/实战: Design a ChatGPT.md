# Design ChatGPT — Interviewer Master Notes（Senior SDE 面试官版）

> 目标：不是背一份“标准答案”，而是让你作为 interviewer 能判断 candidate 的设计是否真正解决了问题、trade-off 是否自洽、哪里值得追问，以及哪些回答只是堆 buzzwords。
>
> **题目边界（按原材料）**：把 LLM 当 black box，只设计 serving system；text-in/text-out；重点是 streaming、有限 GPU capacity 的 scheduling，以及长 conversation 的 cost。本文在保留原题框架的基础上，增加“面试官视角”的解释、追问和判断标准。

---

# 0. 一句话看透这道题

这题表面是 “Design ChatGPT.”

真正考的是：

```mermaid
flowchart TD
    A[Ordinary CRUD Chat] --> B[Long-running LLM inference]
    B --> C[Streaming required]
    C --> D[Streaming connection can fail]
    D --> E[Resumable stream]
    E --> F[GPU is scarce]
    F --> G[Queue + Admission Control + Scheduling]
    G --> H[Low single-request GPU efficiency]
    H --> I[Continuous Batching]
    I --> J[Multi-tenant contention for GPU pool]
    J --> K[Fairness + Tier Priority + Token Budget]
    K --> L[Conversation grows]
    L --> M[Prefix Cache + Summarization]
```

**面试官真正要观察的不是 candidate 能不能画出这些 box，而是他能不能不断回答：**

1. 当前设计哪里会坏？
2. 为什么会坏？
3. 新组件解决的到底是哪一个 failure mode / bottleneck？
4. 新组件又带来了什么 trade-off？
5. 系统 overload 时怎么办？

## 初学者先掌握的组件地图

| 组件 / 术语 | 用大白话解释 | 在本题里的作用 |
|---|---|---|
| Chat Service | 接收用户请求、读取聊天记录的普通后端服务 | 组装 prompt、创建 Run、把 token 转给浏览器 |
| Inference Service / GPU Worker | 实际运行模型的昂贵计算服务 | 生成回答；GPU 容量有限 |
| Message | 已经属于聊天记录的一条内容 | 保存 user 或 assistant 的文字 |
| Run | 一次“生成回答”的任务及其状态 | 追踪排队、生成、完成、失败或取消 |
| SSE | 浏览器通过一个保持打开的 HTTP 连接接收服务端事件 | 把新生成的文字持续推给用户 |
| Redis Stream | 带序号、可短暂回看的 token 日志 | 连接断开后从上次读到的位置继续 |
| Admission control | 系统太忙时决定排队、降级或拒绝新请求 | 避免队列无限增长和等待时间失控 |
| Prefix / KV cache | 重用模型已经计算过的相同 prompt 前缀 | 减少重复计算；不是永久记忆，也不扩大上下文窗口 |

先用一句简单链路建立整体直觉：**用户发消息 → Chat Service 保存消息并创建 Run → GPU 生成 token → Stream 暂存 token → SSE 推给浏览器 → 完整回答写回数据库。**后文逐步解释为什么这条链路需要排队、恢复和公平调度。

---

# 1. Requirements：先把问题钉死

## 1.1 Functional Requirements

原题只有两个核心功能：

1. 用户在 chat 中发送 prompt，收到 AI-generated response。
2. 用户能查看历史 chat，并继续 conversation；之前的 context 要带入新 prompt。

Out of scope：

- editing / branching messages
- image/audio/video
- sharing/collaboration
- tools/function calling/web browsing
- full-text search

这非常重要，因为 **candidate 不应该花 20 分钟设计模型训练、vector DB、web search 或 multimodal pipeline。**

### 面试官判断

优秀 candidate 会主动说：“I’ll treat the model as a black box and focus on the serving path.”

如果一开始就在讲 transformer architecture、training pipeline、RLHF，说明 scope control 有问题。

---

## NFR 才是这道题真正的主体

原题给出的核心 NFR：

```text
Low TTFT (< ~500ms)
Fault-tolerant streaming
Availability > strong consistency for conversation state
GPU-constrained scalability
Fair allocation across Free / Plus / Pro
```

原材料使用的量级是：

```text
~20k prompts/sec peak
~120k concurrent streaming generations
```

这些数字不是让 candidate 算精确容量，而是告诉他：**这不是普通 API server scaling 问题，真正 scarce resource 是 GPU inference capacity。**

---

## 一个很重要的指标：TTFT

## TTFT = Time To First Token

用户：

```mermaid
flowchart LR
    A[Click Send] --> B[Wait] --> C[See first token]
```

这段时间就是 TTFT。

为什么不是只关心 total latency？

假设答案需要 20 秒生成：

### System A

```mermaid
flowchart LR
    A[0 sec: Send] --> B[20 sec: Entire answer appears]
```

### System B

```mermaid
flowchart LR
    A[0 sec: Send] --> B[0.5 sec: First token]
    B --> C[1 sec: Text appears] --> D[...]
    D --> E[20 sec: Generation complete]
```

虽然 total completion time 都是 20 秒，但 B 的 UX 完全不同。

所以：**LLM product latency is perceptual latency. TTFT often matters more to UX than total generation time.**

面试官可以追问: “What contributes to TTFT?”

好答案应该想到至少：

```text
network latency
API / queue waiting
prompt assembly
tokenization
scheduler waiting
prefill
model routing / cold cache
```

Senior candidate 不一定全部列出，但如果把 TTFT 单纯理解成 HTTP latency，理解明显不够深。

---

# 2. Core Entities

最初三个：

```text
User
Chat
Message
```

可以大致理解为：

```text
User
- userId
- tier

Chat
- chatId
- userId
- title
- createdAt
- updatedAt

Message
- messageId
- chatId
- role
- content
- tokenCount
- createdAt
```

后面会增加最重要的第四个 entity：

```text
Run
```

这是这道题非常值得观察的 modeling insight。

---

# 3. API 第一版

```http
POST /chats → { chatId }

POST /chats/{chatId}/messages

Body:
{
  "content": "Explain LSM tree"
}

GET /chats?cursor=...
GET /chats/{chatId}/messages?cursor=...
```

为什么用 cursor pagination（游标分页）？

因为：

```text
重度用户 → 可能有几千个 chats
很长的 conversation → 可能有几千条 messages
```

不要一次全部返回。可以先返回最近的 20 条，并把最后一条的时间和 ID 作为 cursor；下一页从这个位置继续读取。比起页码分页，游标在新聊天插入列表时更不容易出现重复或漏项。

一个小 security signal： userId 应来自 authenticated identity/session，而不是信任 request body 里的 userId。

但 authentication 本身不是这题主线，不要让 candidate 在 JWT 上浪费 10 分钟。

---

# 4. Naive HLD：先设计一个会工作的版本

```mermaid
flowchart TD
    A[Web Client] --> B[API Gateway] --> C[Chat Service]
    C --> D[(Postgres)]
    C --> E[Inference Service] --> F[GPU]
```

职责：

### Chat Service

```text
chat/message CRUD
load conversation
assemble prompt
invoke inference
persist response
```

最好是 stateless application tier，可以 horizontal scale。

### Postgres

System of record：

```text
Chats
Messages
later: Runs
```

这题并不要求 Postgres；DynamoDB/Cassandra 等都可以，只要 candidate 能解释 access pattern 和 trade-off。

它的全名是 PostgreSQL，是一种非常常见的关系型数据库（relational database）。

在这道 Design ChatGPT 题里，你先不用把它想复杂。把它理解成：Postgres = ChatGPT 后台真正长期保存聊天记录的数据库。

#### 在这道题里 Postgres 到底存什么？

假设你打开 ChatGPT，新建一个聊天：

User: 什么是 Redis？
Assistant: Redis 是一种……

后台需要把这些东西永久记下来。否则你明天重新打开网页，conversation 就没了。

所以数据库里可以有：

```mermaid
flowchart TD
    DB[(Postgres)] --> Users[users]
    DB --> Chats[chats]
    DB --> Messages[messages]
    DB --> Runs[runs]
```

例如 chats：

chat_id     user_id     title                 created_at
---------------------------------------------------------
123         Eva         System Design         2026-09-22
456         Eva         Python Practice       2026-09-21

messages：

message_id   chat_id   role        content
--------------------------------------------------------
001          123       user        什么是 Redis？
002          123       assistant   Redis 是一种...
003          123       user        那 Redis Stream 呢？
004          123       assistant   Redis Stream 是...

于是你明天打开 chat_id=123：

SELECT *
FROM messages
WHERE chat_id = 123
ORDER BY created_at;

就可以把以前的 conversation 找回来。

这正是原题的设计：Postgres 保存 chats 和 messages，作为系统的持久化存储。

#### 那句话 “System of record” 是什么意思？

这个词在 System Design 面试里非常重要。

System of Record = 最终权威数据源 / 正式账本。

大白话：大家意见不一致的时候，我最终相信谁？答案就是 System of Record。

例如我们的 architecture 后来有：

#### Inference Service

GPU worker pool。

关键 architecture insight：

```text
Chat tier = cheap CPU/stateless tier
Inference tier = expensive GPU-bound tier
```

所以必须分开 scale。

---

# 5. Functional Requirements

## Requirement 1: 用户可以发送 prompt 并收到 AI-generated response

<img width="1275" height="536" alt="image" src="https://github.com/user-attachments/assets/40bc9833-964d-49dd-a669-2668f1bf7d10" />

用户输入 prompt 后，客户端向 `/chats/{chatId}/messages` 发送 POST 请求。

API Gateway 验证用户身份（authenticate），再把请求转发给 Chat Service。

Chat Service 先将用户消息写入 `messages` 表。

接着 Chat Service 同步调用 Inference Service；Inference Service 把 prompt 输入模型，等完整回答生成后再返回。

Chat Service 把 assistant 的回答写回 `messages` 表，再将回答返回给客户端。

这个简单设计满足了功能需求，但面试官应该继续问：“这个设计有什么问题？”

至少两个问题：

```text
问题 1：没有 streaming → 用户要等完整答案，TTFT 很差
问题 2：Chat Service 直接把工作交给 GPU → 没有 admission control / scheduling
```
这就是整个后半场的入口。

## Requirement 2:  Chat History Read Path（历史记录读取） 和 Context Carry-over（上下文延续）

<img width="1269" height="564" alt="image" src="https://github.com/user-attachments/assets/6ea0f1db-786c-4445-a3fe-240406c07674" />

用户希望第二天回来后，能够看到过去的聊天记录，打开某个旧对话后继续聊天，并让模型表现得像“记得”之前聊过的内容。
这里实际上需要解决两个问题：Chat History Read Path（历史记录读取） 和 Context Carry-over（上下文延续）。

不需要引入新的服务，可以直接利用现有的 Postgres chats/messages 表 + Chat Service。对于历史记录，提供 GET /chats 获取用户的聊天列表，并按照最近活跃时间排序，通过 cursor pagination 支持 sidebar 分页加载；
提供 GET /chats/{chatId}/messages 获取某个 conversation 的历史消息，同样使用 cursor pagination，避免一次加载一个超长 conversation 的所有消息。

对于上下文延续，当用户在已有 chatId 中发送新消息时：

```mermaid
flowchart LR
    A[Fetch chat history from Postgres] --> B[Sort by creation time]
    B --> C[Combine user / assistant history with new user message]
    C --> D[Send complete prompt to Inference Service]
    D --> E[Receive model response]
    E --> F[Write assistant message to messages table]
```

Chat Service 从 Postgres 查询该 chat 的历史 messages，按创建时间排序，保留 user/assistant role 并与新的 user message 拼接，然后发送完整 prompt 给 Inference Service，得到回复后把 assistant message 写回 messages 表。
因此模型本身实际上并没有永久“记忆”，而是系统在每一次 inference 前重新把历史 conversation 放进 prompt，从而让模型表现得像记得之前的内容。
这是最简单可行的设计，但存在两个明显问题：
① Context Window： conversation 足够长后，完整历史会超过模型最大上下文长度；
② Cost/Latency： 每一轮都重新发送完整 history，input tokens 会越来越多，因此成本和 latency 都会随 conversation 增长。
后续可以通过 summarization（压缩旧历史） 和 prefix caching（缓存重复的历史前缀） 来优化这两个瓶颈。



---

# 6. Deep Dive: 

# Deep Dive #1：Token Streaming

LLM token streaming 本质上是一个实时更新（realtime updates）问题：浏览器需要一条能持续接收服务端数据的连接；后端也要把 GPU worker 生成的每个 token 传给当前持有用户连接的服务实例。长轮询（long-polling）、SSE、WebSocket 以及后端 fanout 等模式，也会出现在实时评论、协作编辑和实时 dashboard 中。


## 6.1. 为什么 polling 不好

Polling 的本质是：Client 主动、周期性地向 Server 发请求。

```mermaid
sequenceDiagram
    participant Client
    participant Server
    loop Every 2 seconds
        Client->>Server: GET /status
        Server-->>Client: Current status
    end
```

最笨的方法：

```text
Client → GET /run/123 every 300ms
```

假设 120k concurrent streams：

```text
120,000 / 0.3 ≈ 400,000 polls/sec
```

而大量请求：

```text
“有新 token 吗？”
“No.”
```

浪费巨大。

另外 TTFT 被 polling interval 额外限制：

```text
token at t=100ms
next poll at t=300ms
→ user waits extra 200ms
```

而且 token 会一坨一坨出现。

结论：**Streaming generation is a server-push problem, not a polling problem.**

<img width="1281" height="498" alt="image" src="https://github.com/user-attachments/assets/219ce383-1d3c-44a6-a747-0bd9fefffa5e" />

---

## 6.2. WebSocket 

WebSocket 本质是：Client 和 Server 建立一个长期保持的双向连接（persistent, bidirectional connection）。连接建立后，双方都可以随时主动发消息，不需要 Client 不断 polling。

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: HTTP Upgrade Request
    Server-->>Client: 101 Switching Protocols
    Note over Client,Server: Persistent bidirectional WebSocket connection
    Client->>Server: Message
    Server-->>Client: Message
    Server-->>Client: Message
    Client->>Server: Message
```

适合：

```text
multiplayer games
collaborative editing
bidirectional realtime messaging
```

优点：

- full duplex
- low latency
- flexible

缺点：

- stateful persistent connection
- protocol upgrade
- more connection/proxy complexity
- 对本题可能能力过剩

---

## 6.3. Server Sent Events

Server-Sent Events（SSE） 本质是：Client 建立一个长期 HTTP 连接，之后 Server 可以持续通过这个连接向 Client 推送事件/数据。

和 WebSocket 最大区别：SSE 主要是单向 Server → Client，而 WebSocket 是双向通信。

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: GET /events
    Note over Client,Server: HTTP connection stays open
    Server-->>Client: event / data
    Server-->>Client: event / data
    Server-->>Client: event / data
```

Server-Sent Events 是 one-way server push。

这恰好符合 generation：

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: Prompt POST request
    Server-->>Client: Stream tokens
    Client->>Server: Cancel POST request
```

所以 candidate 说：“I’d use SSE because generation traffic is predominantly server-to-client.” 这是很好的 reasoning。

但作为 interviewer 不要把 “SSE” 当唯一正确答案。

如果 candidate 选择 WebSocket，并能解释：

```text
we may later support bidirectional realtime controls
we already operate WebSocket infrastructure
we want one unified channel
```

也是合理答案。

真正评分的是： **能不能解释 transport choice，而不是能不能猜中标准答案。**

## 简要比较三种模式：

```mermaid
flowchart TD
    A{Transport}
    A --> B[Polling: repeated HTTP request / response]
    A --> C[SSE: long-lived HTTP connection; server push]
    A --> D[WebSocket: HTTP Upgrade; bidirectional connection]
```

Polling = repeated HTTP requests；SSE = long-lived HTTP connection；WebSocket = starts with HTTP handshake, then upgrades to the WebSocket protocol.

HTTP 和 WebSocket 是不同的应用层通信协议。

```mermaid
flowchart TD
    A{Protocol}
    A --> B[HTTP<br/>Request → Response]
    A --> C[WebSocket<br/>Persistent connection<br/>Bidirectional communication]
```
不过它们有关系：WebSocket 通常先通过 HTTP 建立连接并请求 Upgrade，然后切换成 WebSocket protocol。

---

# 6.4.后端内部service之间streaming：gRPC

外部：

```mermaid
flowchart TD
    A[Chat Service] -->|SSE| B[Browser]
```

内部：

```mermaid
flowchart TD
    A[GPU Worker] -->|Server-streaming gRPC| B[Chat Service]
```

这里的 gRPC 可以先理解成：**gRPC = 后端服务之间通信的一种 RPC 框架。它通常使用 HTTP/2 + Protocol Buffers，而且天然支持 streaming。**

在这道 LLM Chat System Design 里，它主要负责 Inference Service → Chat Service 的 token streaming。

先看整个链路, 模型生成一个回答的时候，实际上有两段连接：

```mermaid
sequenceDiagram
    participant Browser
    participant Chat as Chat Service
    participant Inference as Inference Service
    Chat->>Inference: gRPC request
    Inference-->>Chat: token "The"
    Chat-->>Browser: SSE "The"
    Inference-->>Chat: token "answer"
    Chat-->>Browser: SSE "answer"
    Inference-->>Chat: token "is"
    Chat-->>Browser: SSE "is"
```
所以 gRPC 用于后端内部通信，SSE 用于 Chat Service → Browser。

### gRPC 到底是什么？RPC = Remote Procedure Call。

大白话就是：像调用本地函数一样调用另一个服务器上的函数。

例如 Chat Service 想让 Inference Service 生成回答，概念上像：generate(prompt)

但 generate() 实际并不在 Chat Service 机器上，而在：

Chat Service                     Inference Service

generate(prompt)  -------------> generate(prompt)

gRPC 帮你处理底层的网络通信。通常会用 Protocol Buffers（protobuf） 定义双方的 typed contract，例如概念上：

service InferenceService {
    rpc Generate(Prompt) returns (stream Token);
}

最值得注意的是：returns (stream Token)

意思就是：Chat Service 发一次 request，Inference Service 可以持续返回很多个 Token message。

#### 为什么这里不能用普通 HTTP request/response？
因为普通http没有streaming功能，而是一大坨

#### 为什么内部不用 WebSocket？

WebSocket 当然也能 streaming：

```mermaid
flowchart LR
    Chat[Chat Service] <--> Inference[Inference Service]
```

但这里并不需要真正的双向聊天。

---

# 7. 重点：为什么需要 Run Entity？

这是一个非常值得拿来判断 candidate modeling maturity 的点。

目前数据库可能只有：

User
Chat
Message

为什么 Message 不够？ 其中 Message 更适合表示已经存在的聊天内容：

Message
- messageId
- chatId
- role: user / assistant
- content: "Here is the answer..."

但用户发送问题之后，assistant answer 并不是马上存在的。

中间可能经历：
```mermaid
stateDiagram-v2
    [*] --> Queued: User sends message
    Queued --> Streaming: Model starts inference
    Streaming --> Done
    Streaming --> Failed
    Streaming --> Cancelled
```

比如模型生成到一半："The capital of France is..."

突然 inference worker crash 了。这时候你不能说已经有一个完整的 Assistant Message，因为生成过程失败了。

## 7.1 所以需要一个新的 entity：Run

**Run = one attempt to generate an assistant response，也就是：一次生成 assistant response 的尝试。**

### Run 有自己的 lifecycle

```mermaid
flowchart TD
    Run[Run] --> A[runId]
    Run --> B[chatId]
    Run --> C[messageId]
    Run --> D[status]
    Run --> E[model]
    Run --> F[inputTokens]
    Run --> G[outputTokens]
```

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> streaming
    streaming --> done
    streaming --> failed
    streaming --> cancelled
```


一个例子：
```text
runId = 123
chatId = abc
messageId = user_msg_456 //哪个 user message 触发了这次 generation
status = streaming
model = gpt-x
inputTokens = 1200
outputTokens = 350 
```

```mermaid
flowchart TD
    U[User Message] --> R1[Run #1: failed]
    U --> R2[Run #2: done]
    R2 --> A[Assistant Message]
```

核心 distinction：

```text
Message = conversation artifact
Run = one generation attempt / execution lifecycle
```
Message 是最终聊天记录；Run 是产生这个结果的一次 execution attempt。
这和很多异步系统里的 Job Attempt 很像。

## 7.2 API 因此被拆成两步

以前：

```http
POST /messages
(wait 30 sec) → complete response
```
问题是 Client 要等整个 inference 完成。

现在有了 Run，POST 不负责等结果。

第一步：创建任务

```mermaid
sequenceDiagram
    participant Client
    participant Chat as Chat Service
    participant DB as Postgres
    Client->>Chat: POST /chats/123/messages
    Note right of Client: {"content": "Explain WebSocket"}
    Chat->>DB: Save user message; create Run
    Chat-->>Client: { runId: "run_789" }
```
POST /chats/{chatId}/messages → 生成了一个run就create了一个{ runId } 立即返回{
  "runId": "run_789"
}

第二步： Client 用 runId 建立 SSE

```http
GET /runs/{runId}/stream
```

Client 拿到：runId = run_789

再请求：GET /runs/run_789/stream

为什么是 GET？因为浏览器原生：new EventSource(url)建立 SSE 时使用的是 GET request。

所以作者特意强调：Keeping that stream on a GET matters because the browser's native EventSource API only opens GET requests.

这样：

```text
Create work ≠ Observe work
```

**这是一个很通用的 long-running-task design pattern。**

## 7.3 为什么 runId 特别重要？

因为之后所有异步操作都可以围绕它。

例如用户点：Stop generating

系统可以：POST /runs/run_789/cancel

找到：run_789，然后取消对应 inference。

Retry：Run #789 → failed
```mermaid
flowchart LR
    A[Retry] --> B[Run #790: queued]
```

Queue：
```mermaid
flowchart TD
    A[run_790] --> B[Queue] --> C[Worker]
```

Billing：
```text
run_790

inputTokens  = 10,000
outputTokens = 800
model        = GPT-X
```

都可以通过 Run 来追踪。所以作者说：queue、workers、cancellation path 全部 refer to the same run.

---

# 8. Deep Dive #2：Chat Service 挂了怎么办？

现在：

```mermaid
flowchart TD
    A[GPU Worker] -->|gRPC stream| B[Chat Service A]
    B -->|SSE| C[Client]
```
这个直连方案能工作，但生成的完整 30 秒内，同一个 Chat Service 实例必须同时维持浏览器的 SSE 连接和 GPU worker 的 gRPC stream。Chat Service 虽然是无状态（stateless）且由 load balancer 横向扩展的服务，但它会持续部署、扩缩容，因此生成期间实例消失并不罕见。

更稳妥的做法是把“生成 token 的 worker”和“向用户连接发送 token 的 Chat Service”解耦（decouple）。Worker 不必知道哪个 Chat Service 实例持有浏览器连接；用户重连后即使落到另一个实例，新实例也能从同一个 Run 的进度接着读取。

如果 Chat Service A deploy/crash：GPU continues generating BUT client connection disappears

Client reconnect 可能被 LB 发到：Chat Service B，B 不知道刚才的 token。

这说明：**producer 和 delivery server 被绑死了。** 我们需要 decouple。

## 8.1 第一反应：Redis Pub/Sub

<img width="1277" height="590" alt="image" src="https://github.com/user-attachments/assets/59061f3a-9d54-4326-90be-8000185770bd" />

变成：

```mermaid
flowchart TD
    A[GPU Worker] -->|Publish token| B[Redis Pub/Sub]
    B -->|Subscribe| C[Chat Service]
    C -->|SSE| D[Client]
```

channel：run:{runId}

优点：
worker 不关心哪个 Chat Service

Chat Service 不关心哪个 GPU worker

这就是 decoupling。

但是 interviewer 马上追：“What happens during reconnect?”

###  Pub/Sub 最大的问题：它没有 replay，没有buffer存东西

假设：

```mermaid
sequenceDiagram
    participant Worker as GPU Worker
    participant PubSub as Redis Pub/Sub
    participant Chat as Chat Service
    Worker->>PubSub: token 1, 2, 3
    Chat->>PubSub: Subscribe
    Note over Chat: Chat Service crashes
    Worker->>PubSub: token 4, 5, 6 (nobody subscribed)
    Chat->>PubSub: New Chat Service subscribes
    Worker->>PubSub: token 7, 8
```

用户看到：1 2 3 7 8，4–6 永久消失。

Redis Pub/Sub： **fire-and-forget**

只给当时在线的 subscriber。

所以它解决：routing decoupling
但没有解决：replay / catch-up

这是很好的 interviewer trap：“You said Pub/Sub solves reconnect. Does it really?”

---

## 8.2 Redis Streams

需要的是：append-only short-lived log

每个 token：XADD run:123 * token="hello"


产生 ID：

```text
1700000000-0
1700000000-1
...
```

Chat Service：

```text
XREAD from lastSeenId
```

于是：

```mermaid
flowchart TD
    A[Worker] -->|XADD| B[Redis Stream]
    B -->|XREAD| C[Chat Service]
    C -->|SSE| D[Client]
```

Client/Chat Service 记住：last seen sequence / stream ID

断线：lastSeen = 105

重连：give me entries > 105

先 catch up：

```text
106
107
108
```

然后继续 live stream。


---

### Redis Stream 是不是 system of record？

**不是。**

这点一定要问。

原题 architecture：

```text
Redis Stream = temporary streaming state

Postgres = durable conversation state
```

generation 完成后：

```mermaid
flowchart TD
    A[Complete assistant message] --> B[(Postgres)]
```

Redis stream：

```text
MAXLEN
TTL
```

完成后很快回收。

为什么？如果永久保存每个 token：

```text
120k streams
× thousands of token entries
× metadata
```

成本和复杂度没有必要。

题目明确不要求：durable persistence of every token.

所以： **Redis Stream protects short reconnect gaps; Postgres protects the final conversation.**

---

### 为什么 stream delta，而不是 full text snapshot？

错误：

```text
H
He
Hel
Hell
Hello
...
```

假设 N tokens。

传输量：

```text
1 + 2 + 3 + ... + N
≈ O(N²)
```

正确：

```text
H
e
l
l
o
```

即：**token delta / chunk delta** 总量 O(N)。Senior candidate 如果主动说到这一点是很好的 bandwidth-awareness signal。

---

## 完整 streaming path

<img width="1264" height="593" alt="image" src="https://github.com/user-attachments/assets/5f788b38-2f10-487f-adb8-ed0e60f71904" />

```mermaid
sequenceDiagram
    participant Client
    participant Chat as Chat Service
    participant Stream as Redis Stream
    participant GPU as GPU Worker
    Client->>Chat: POST prompt
    Chat->>Chat: Create Message + Run
    Chat-->>Client: Return runId
    Client->>Chat: GET /runs/{id}/stream (SSE)
    GPU->>Stream: XADD token delta
    Chat->>Stream: XREAD
    Stream-->>Chat: Token deltas
    Chat-->>Client: SSE stream
```

最终：

```mermaid
flowchart TD
    A[GPU Worker completes assistant message] --> B[(Postgres)]
```

---

# 9.Deep Dive #3：GPU Scheduling

现在隐藏着一句危险的话：Chat Service sends prompt to an inference worker

面试官应该问： “What if every worker is busy?”

GPU 不像普通 CPU web tier 可以瞬间 autoscale。

## 9.1. Worker Queue 到底解决什么？ - 削峰填谷

Worker Queue = 在流量很快的前端和处理速度有限的 GPU 之间放一个“等候区”；请求先排队，GPU 有空再主动来拿。

```mermaid
flowchart TD
    A[Chat Service] --> B[Request Queue] --> C[GPU Worker Pool]
```

它解决的是：

Traffic spike → waiting instead of failure

但没有解决：

持续 overload → queue 无限增长

以及：

GPU utilization → 需要 batching 进一步优化。

### 但 Queue 不是魔法：sustained overload

queue 只是把 failure 从：server overload变成：unbounded waiting

所以必须有：

```mermaid
flowchart TD
    A[Admission Control] --> B[Backpressure]
    B --> C[Bounded Queue]
    C --> D[Timeout / rejection]
    C --> E[Capacity-aware scheduling]
```

Senior candidate 应该意识到：**A queue handles bursts, not permanent capacity shortage.** 这是一个非常重要的 grading point。

解决上一段 Worker Queue 留下来的两个问题：

**GPU 一次只处理一个 request，利用率太低 → 用 Continuous Batching；
Queue 可能无限增长 → 用 Backpressure / Admission Control**

---

## 9.2. Batching/Continous Batch： 为什么 GPU 不应该一个 request 一个 request 地做？

GPU 非常擅长并行计算。如果一次只让它给 Request A 生成一个 token：很多 GPU 计算能力其实没有被充分利用。

所以更好的办法是：
```mermaid
flowchart TD
    A[Requests A · B · C · D] --> B[One GPU forward pass]
    B --> C[A → token 42]
    B --> D[B → token 17]
    B --> E[C → token 91]
    B --> F[D → token 8]
```

也就是说：一次模型计算，同时让很多用户的回答各往前生成一个 token。这就是 batching。

普通 batching 有一个很大的问题。

假设：

Batch:
A → 需要生成 100 tokens
B → 需要生成 500 tokens
C → 需要生成 20 tokens
D → 需要生成 1000 tokens

如果必须等整个 batch 全部完成。**Continuous batching核心思想非常简单：谁完成了，立刻把谁踢出去，再从 Queue 拉一个新的 request 填进来。**


## 9.3 Backpressure + Admission Control 又在解决什么？

Backpressure： Queue可能会越来越长。Queue 本身不能创造 GPU capacity。所以必须给 Queue 设置上限：

系统应该能说：“We are too busy.” 而不是：“Sure!”→ queue for 5 minutes

可以根据：

```text
queue depth
estimated wait time
tier
user quota
GPU utilization
```

决定：

```mermaid
flowchart TD
    A{Admission decision}
    A --> B[Accept]
    A --> C[Queue]
    A --> D[Degrade]
    A --> E[Reject: 429 / 503]
```

这叫： **load shedding / admission control**

**宁可快速告诉一部分用户“现在太忙”，也不要接受无限多请求，然后所有人一起等到系统崩掉。**

作为 interviewer，candidate 如果只会不断加 queue、cache、replica，而不讨论 overload behavior，通常还没有达到很成熟的 Senior 系统思维。

---

# Prefill vs Decode —— interviewer 最好额外知道

原材料没有重点展开，但你作为 interviewer 应该知道这个 distinction。

LLM inference 粗略分：

## Prefill

处理整个 input prompt：

```text
"Explain distributed locks ..."
```

一次处理很多 input tokens。

通常更偏 compute-heavy。

## Decode

之后：

```text
token 1
token 2
token 3
...
```

autoregressive：

```text
next token depends on previous tokens
```

所以一步一步生成。

Decode 常受到 memory bandwidth / KV cache 等因素强烈影响。

候选人不需要一定主动讲 prefill/decode，但如果岗位偏 AI infra，这可以成为很好的深挖方向。

---


# Latency vs Throughput Trade-off

batch 越大：

```text
GPU utilization ↑
throughput ↑
```

但为了凑 batch：

```text
queue wait ↑
TTFT ↑
```

所以不能无限追求最大 batch。

Scheduler 要在：

```text
TTFT
throughput
GPU utilization
fairness
```

之间权衡。

这是非常好的 Staff/Senior follow-up：

> “Would you always maximize batch size?”

正确答案应该是：

> No.

---

# 10. Deep Dive #4：Multi-Tenant Fairness

现在有：

```text
Free
Plus
Pro
```

所有人共享有限 GPU。

问题：

```text
User A: 100 concurrent 30k-token requests

User B: 1 short question
```

如果 FIFO：A 可以占满 queue / GPU，所以需要 fairness。

---

## 10.1 为什么 global rate limit 不够？

例如Global limit = 20k requests/sec

某个用户：19k requests/sec

剩下所有用户：1k， global rate limit 并没有解决 noisy neighbor。

# 10.2  Per-user concurrency limit

例如：

```mermaid
flowchart LR
    A[Free] --> B[1 active run]
    C[Plus] --> D[5 active runs]
    E[Pro] --> F[20 active runs]
```

Redis：active_runs:{userId}

开始：INCR

结束/cancel：DECR

这至少防止单个用户独占 worker pool。

但还不够。

### 为什么 request count 不是 GPU cost？

两个请求：

```text
Request A:
input 20 tokens
output 30 tokens

Request B:
input 25,000 tokens
output 10,000 tokens
```

都是：1 request，成本却完全不同。

所以：**rate-limit the scarce resource, not merely the API call.**

本题 proxy：tokens

###  10.3 Token-based quota

可以：Token Bucket per user

比如：

```text
Free bucket
Plus bucket
Pro bucket
```

tier 决定：

```text
capacity
refill rate
concurrency cap
queue priority
```

Input token 数在 prompt assembly 后已知。

Output token 未知。怎么办？

### 10.4 Reserve max output

例如：

```text
input = 2,000 tokens
max_output = 4,000
```

admission 时 reserve：6,000

最后实际：output = 1,200

退回：2,800

好处：不会生成到一半突然发现 quota 没了，然后硬砍 response。

坏处：worst-case reservation 比较保守，会降低用户可并发吞吐。

这就是标准 trade-off。

---

### Tier-aware Priority Queue

现在 queue：Priority Queue

例如概念上：

```text
Pro
Plus
Free
```

但 **strict priority 是危险的**。

如果 Pro 永远很多：Free → starvation

所以生产系统更可能使用：

```text
weighted fair queuing
reserved capacity
aging
per-tier quotas
```

例如：

```text
60% paid
30% free
10% flexible
```

或者 dynamic weights。

面试里 candidate 只要主动意识到 starvation，就是很强的 signal。

---

### Fairness 不等于 Priority

这是你作为 interviewer 很值得掌握的 distinction：

```text
Priority= 谁先

Fairness= 谁不能无限饿死别人

Quota= 谁最多能用多少

Admission control= 系统什么时候不再接新工作

Scheduling = 接下来的 GPU capacity 分给谁
```

很多 candidate 会把这些混成“rate limiter”。你可以据此追问。


|      | Load Balancer                | Rate Limiter                |
| ---- | ---------------------------- | --------------------------- |
| 大白话  | **这批请求该分给谁？**                | **这个请求该不该放进去？**             |
| 目的   | 分散流量，避免某台 server 太忙          | 限制流量，防止过载/滥用                |
| 动作   | 转发请求                         | 允许或拒绝/延迟请求                  |
| 常见依据 | server load、round robin、健康状态 | user/API key/IP 的 QPS、quota |
| 超限结果 | 换一台 server                   | `429 Too Many Requests`     |

```mermaid
flowchart TD
    A[Users] --> B[Rate Limiter: can request enter?]
    B -->|Allowed| C[Load Balancer]
    C --> D[Server 1]
    C --> E[Server 2]
    C --> F[Server 3]
```
---

# 11. Deep Dive #5：Conversation 越来越长

Naive：

```text
Turn 1:
[A]

Turn 2:
[A B]

Turn 3:
[A B C]

Turn 50:
[A B C ... 50]
```

每次重新发送整个 conversation。

两个问题：

```text
1. Input processing cost grows
2. Eventually exceeds context window
```

---

## 10.1 最简单方案：Truncation

只留：last N messages

优点：

```text
simple
bounded context
bounded cost
```

缺点：assistant suddenly forgets old facts

所以只能算 baseline。

---

## 10.2 Prefix / KV Caching

这是本题很重要的高级点。

连续 conversation：

### Turn 1

```text
System
A
```

### Turn 2

```text
System
A
B
```

### Turn 3

```text
System
A
B
C
```

大量 prefix 完全一样。

LLM 处理 token 后会产生 attention 的 intermediate state：KV cache

如果 prefix 不变：System + A + B,没必要每次重新计算。

可以 reuse cached prefix state，只计算：new tail

所以：

```mermaid
flowchart LR
    A[Prefix caching] --> B[Lower prefill compute] --> C[Lower latency] --> D[Lower cost]
```

Prefix cache 最大的限制,不是无限 memory。

GPU memory 还需要：

```text
model weights
active KV caches
batch working state
```

所以 prefix cache 会 eviction：LRU-like

用户隔一天回来：

```mermaid
flowchart LR
    A[Cache cold] --> B[Rebuild prefix cache]
```

因此它是：performance optimization


不是：durable memory

---

# 10.3 Conversation-aware routing

既然：

```mermaid
flowchart LR
    A[Chat 123 prefix cached on Worker A] --> B[Route next turn to Worker A]
```

下一 turn 最好路由到 Worker A，而不是冷缓存的 Worker B。

这叫：

```text
cache affinity / conversation-aware routing
```

但注意新的 trade-off：

```text
cache locality
vs
load balancing
```

如果 A 已经满了：

```text
wait for warm A?
or route to cold B?
```

这就是很好的高级追问。

## 10.4 Summarization: Prefix cache 解决不了 context-window ceiling

即使：1 million old tokens are free to recompute

如果模型 context window 只有：128k 还是放不进去。

所以需要：Summarization

### Rolling Summary

Prompt 变成：

```text
System Prompt

Summary of old history:
- user is building X
- decided Y
- constraint Z

Recent turns verbatim:
Turn 47
Turn 48
Turn 49
Turn 50

New prompt
```

因此：

```mermaid
flowchart LR
    A[Old history] --> B[Compressed summary]
    C[Recent history] --> D[Exact text]
```

这是：

```text
bounded context
+
reasonable memory fidelity
```
Summarization 的问题

不是免费的：extra model call

也不是 lossless：old detail may disappear

还有一个很 subtle 的 interaction：

如果每轮都 rewrite summary：

```text
prefix changes → prefix cache invalidated
```

所以可能：summary every K turns, 而不是每 turn。

这是一个非常漂亮的 cross-layer trade-off：

```text
memory quality
vs
context size
vs
prefix cache stability
vs
cost
```

---

# 12. Cancellation

用户点：Stop generating

SSE 是：server → client

所以不能指望 SSE 自己承担 client control path。

单独：POST /runs/{runId}/cancel


Chat Service：Run.status = CANCELLED

然后向 worker 发：cancel signal

worker 在 token/batch boundary 检查：cancelled? → remove sequence
立即释放 GPU capacity。

---

## Disconnect != Cancel

这是很重要的 semantics。

用户 Wi-Fi 断：

```text
SSE disconnect
```

不应该：

```text
cancel generation
```

因为用户可能马上 reconnect。

所以：

```text
network disconnect ≠ user intent to cancel
```

generation 可以继续。

Reconnect：

```text
Redis Stream catch-up
```

如果已经结束：

```text
fetch final Message from Postgres
```

---

# Final Architecture

```mermaid
flowchart TD
    Browser[Browser] --> Gateway[API Gateway]
    Gateway --> Chat[Chat Service<br/>stateless]
    Chat --> DB[(PostgreSQL<br/>Chat / Message / Run)]
    Chat -->|Admission / quota| Queue[Tier-aware Queue]
    Queue --> Scheduler[GPU Scheduler]
    Scheduler --> GPUA[GPU A]
    Scheduler --> GPUB[GPU B]
    GPUA -->|XADD token deltas| Stream[Redis Stream<br/>run:{runId}]
    GPUB -->|XADD token deltas| Stream
    Stream -->|SSE| Browser
    Chat -->|Persist final conversation state| DB
```

GPU serving layer：

```text
Priority scheduling
+ continuous batching
+ prefix/KV caching
+ cancellation
```

Chat layer：

```text
conversation persistence
prompt assembly
summarization
quota/admission
```

Streaming layer：

```text
SSE
Redis Streams
resume sequence
```

---

# End-to-End：一次 prompt 到底发生什么？

假设用户：

```text
“Explain consistent hashing”
```

```mermaid
sequenceDiagram
    participant Client
    participant Chat as Chat Service
    participant DB as Postgres
    participant Queue as Priority Queue
    participant GPU as GPU Scheduler / Worker
    participant Stream as Redis Stream
    Client->>Chat: POST /chats/123/messages
    Chat->>DB: Save User Message; load summary, recent turns, system prompt
    Chat->>Chat: Assemble prompt; tokenize and count input tokens
    Chat->>Chat: Check user quota, concurrency, tier, system capacity
    Chat->>DB: Create Run 987 (QUEUED)
    Chat-->>Client: {"runId": 987}
    Client->>Chat: GET /runs/987/stream (SSE)
    Chat->>Queue: Enqueue generation request
    Queue->>GPU: Select worker; possibly favor warm prefix
    GPU->>GPU: Join continuous batch; generate "Consistent"
    GPU->>Stream: XADD run:987 token=Consistent
    Chat->>Stream: XREAD
    Stream-->>Chat: Token delta
    Chat-->>Client: SSE token
    GPU->>DB: Persist complete Assistant Message; Run.status = DONE
    GPU->>DB: Record input/output tokens; refund unused reservation
    Note over Stream: TTL expires; stream is cleaned up
```

---

# 49. Failure Matrix —— 面试官最好能随手追

| Failure | Expected behavior |
|---|---|
| Browser disconnect | generation continues; reconnect SSE |
| Chat Service dies | reconnect to another instance + resume Redis Stream |
| Redis Pub/Sub gap | unacceptable if no replay; motivate Stream/log |
| Redis Stream loses temporary data | final message remains durable in DB once complete; live recovery may degrade |
| GPU worker dies mid-generation | Run must fail/retry according to serving semantics; candidate should discuss whether regeneration can reproduce exact prefix |
| Queue overload | admission control / load shedding |
| One user floods system | per-user concurrency/token quota |
| Paid traffic floods system | avoid starving free users via weighted/reserved capacity |
| User presses Stop | explicit cancellation, reclaim GPU |
| Conversation too long | summary/truncation/retrieval |
| Prefix cache miss | recompute prefix; correctness unaffected |
| DB temporarily unavailable | candidate should discuss write/read failure semantics rather than silently losing final state |

特别注意 GPU worker mid-generation：

> **“resume from exact token” 并不像 Chat Service reconnect 那么简单。**

如果 inference worker 自己死了，它的 live model/KV state 可能一起没了。重新在另一 worker 上恢复通常可能需要重建 prompt/prefix，甚至重新生成。Redis Stream 可以保存“已经给用户看的 token”，但这并不自动保存模型内部 execution state。

这是很适合 interviewer 区分“stream transport fault tolerance”和“inference execution fault tolerance”的地方。

---

# Redis Stream 的一个 subtle point

Candidate 说：“Redis Streams gives exactly-once tokens.”

你应该警觉。

Redis Stream 可以帮助：

```text
replay
sequence
dedup by ID
```

但 network reconnect 本身仍可能造成：

```text
client 收到了 token
ACK/lastSeen 没持久化
connection dies
replay token
```

所以 client 最好根据：sequence ID deduplicate。

更准确： **At-least-once delivery + sequence-based dedup can provide exactly-once-like rendering.**

不要随便承诺 distributed exactly-once。

---

# 一个更深入的 Scheduler 思维模型

Scheduler 实际上可能优化多个 objective：

```text
minimize TTFT
maximize GPU utilization
maximize tokens/sec
respect tier priority
avoid starvation
preserve cache locality
respect KV-memory limits
```

这些目标可能冲突。

例如：

```text
Request A
warm cache on GPU1

GPU1 busy
GPU2 idle but cold
```

选择：

```mermaid
flowchart TD
    A{GPU1 has warm cache but is busy}
    A -->|Wait for GPU1| B[Better cache reuse; worse TTFT]
    A -->|Route to cold GPU2| C[Worse compute cost; better TTFT]
```

真正成熟的 candidate 会讨论这种 trade-off，而不是说：

> “Use load balancer.”

---

# 52. 面试官追问题库

下面是你实际 interview 时最有价值的部分。

## Level 1：基础

### Q1
Why not return the full response over normal HTTP?

期待：

```text
bad TTFT
poor UX
long-held request
streaming better
```

### Q2
SSE vs WebSocket?

期待：

```text
SSE one-way server push
WebSocket bidirectional
generation mostly one-way
```

### Q3
Why separate Chat Service from Inference Service?

期待：

```text
different resource profiles
CPU/stateless vs GPU/expensive
independent scaling
```

---

# 53. Level 2：Senior

### Q4
Chat Service dies halfway through generation. What happens?

期待 candidate 发现：

```text
direct gRPC → Chat Service coupling
```

然后提出：

```text
intermediate stream/log
reconnect/resume
```

### Q5
Why isn't Redis Pub/Sub sufficient?

期待：

```text
no history
messages during subscriber gap are lost
```

### Q6
Why Redis Stream?

期待：

```text
append-only
IDs
resume after last-seen
short-lived replay
```

### Q7
Why not store every token in Postgres?

期待：

```text
write amplification
huge write QPS
unnecessary durability
DB is system of record for final message
```

---

# Level 3：GPU / AI Infra

### Q8
Why queue before GPUs?

不要接受只有：

> scalability.

期待：

```text
bounded expensive worker pool
burst smoothing
pull-based capacity
decouple arrival from service rate
```

### Q9
What if queue grows forever?

这是 Senior 分水岭。

期待：

```text
queue doesn't solve sustained overload
admission control
backpressure
load shedding
bounded wait
```

### Q10
Why continuous batching?

期待：

```text
GPU throughput
different sequence lengths
replace completed sequences immediately
keep batch full
```

### Q11
Why not make batch size enormous?

期待：

```text
throughput vs latency
queueing delay
KV memory constraints
TTFT
```

---

# Level 4：Fairness

### Q12
Why isn't requests-per-second a good quota?

期待：

```text
requests have wildly different token cost
```

### Q13
How do you prevent one user from taking the whole cluster?

期待组合：

```text
per-user concurrency
token budget
queue fairness
```

### Q14
How do paid tiers get better service without starving free users?

期待：

```text
weighted scheduling
reserved floor/capacity
aging
not strict infinite priority
```

---

# Level 5：Conversation Context

### Q15
Why not send full history forever?

期待：

```text
cost
latency
context window
```

### Q16
What does prefix caching solve?

期待：

```text
repeated stable prompt prefix
reuse KV/intermediate state
reduce repeated prefill
```

### Q17
What does prefix caching NOT solve?

这是很好的 trap：

```text
context window size
durable memory
all cache misses
```

### Q18
Why summarize?

期待：

```text
bounded context while retaining old gist
```

### Q19
What's the downside?

期待：

```text
lossy
extra inference
may invalidate prefix cache
```

---

# Level 6：非常好的高级追问

### Q20
User closes browser. Should generation stop?

理想：

```text
No.
disconnect != cancel
```

### Q21
Why?

```text
temporary network failure
reconnect support
generation may already have spent GPU work
```

### Q22
How does explicit cancel work?

```text
POST cancel
Run state
control signal
worker removes sequence
```

### Q23
What if cancel races with completion?

好答案会想到：

```text
conditional state transition
DONE vs CANCELLED
idempotent cancel
```

---

# Candidate 常见“听起来高级但其实不够”的回答

## 1. “Use Kafka for everything.”

追：

> Why Kafka for per-run token streaming?

Kafka 能做，但：

```text
operational overhead
partitioning
retention
consumer semantics
```

可能比 short-lived Redis Stream 重。

重点不是 Kafka 错，而是：是否匹配 problem shape？

---

## 2. “Use WebSocket because real time.”

追： Do we need bidirectional communication?看他能不能解释。

---

## 3. “Autoscale GPUs.”

追：How quickly can GPU capacity actually come online, and what happens before then?

如果没有 queue/admission/backpressure 思维，不够成熟。

---

## 4. “Use Redis cache.”

追： What exactly is the key/value? What failure or latency are you fixing?

避免 buzzword architecture。

---

## 5. “Use rate limiting.”

追 Requests or tokens? Per user or global? How does tiering work?

---

## 6. “Use a queue.”

追 What happens when arrival rate exceeds service rate for 20 minutes?

这是非常有效的 Senior probe。

---

# Senior Candidate 应该主动识别什么？

按原题期望，Senior 不应该把大量时间花在 CRUD HLD。

应该快速建立：

```text
Client
Chat Service
DB
Inference
```

然后主动 deep dive 至少两个核心问题：

```text
streaming/reconnect
GPU scheduling/batching
fairness
conversation cost
```

一个强 Senior 往往会主动说： “The GPU pool is the scarce resource, so I want admission control and a queue in front of inference.”

或者：“If the serving instance holding the SSE connection dies, we need resumable stream state independent of that instance.”

这些是非常好的 ownership signal。

---

# Mid-level vs Senior vs Strong Senior

## Mid-level

通常做到：

```text
reasonable API/data model
basic DB
SSE/WebSocket
queue before workers
```

需要 interviewer 提示：

```text
reconnect?
GPU batching?
queue overload?
```

## Senior

应该：

```text
快速完成 HLD
主动发现 streaming failure
理解 Pub/Sub replay problem
queue + admission control
continuous batching
fairness
conversation cost
```

## Strong Senior / AI Infra leaning

可能进一步讨论：

```text
prefill vs decode
KV cache pressure
cache-aware routing
scheduler objectives
batch latency trade-offs
worker failure vs transport failure
weighted fairness
load shedding
token reservation
```

不要求 candidate 全部覆盖；关键是 deep dive 是否有因果推理。

---

# 61. 一个建议的 45 分钟 Interview Flow

## 0–5 min — Requirements

让 candidate 定义：

```text
FR
NFR
scale
scope
```

如果 5 分钟还在 feature brainstorming，拉回来。

## 5–10 min — API + Data Model

期待：

```text
Chat
Message
User
basic endpoints
```

Run 可以晚一点自然出现。

## 10–15 min — Basic HLD

期待：

```text
Client
Gateway
Chat Service
DB
Inference
```

然后问：

> “A response may take 30 seconds. How would you improve the experience?”

## 15–25 min — Streaming

追：

```text
SSE vs WS
Run
Chat Service crash
Pub/Sub issue
replayable stream
```

## 25–35 min — GPU Scheduling

追：

```text
queue
sustained overload
admission control
continuous batching
```

## 35–42 min — Fairness / Context

任选一个：

```text
token quotas + tier fairness
```

或者：

```text
prefix caching + summary
```

## 42–45 min — Failure / wrap-up

问一个 killer question: “Walk me through what happens if the Chat Service dies after the user has already seen 300 tokens.”

或者： “Traffic is 30% above GPU capacity for 20 minutes. What happens?”

---

# Interviewer Rubric

不要简单按“有没有说 Redis”打分。

可以看五个维度：

| Dimension | 看什么 |
|---|---|
| Problem framing | scope/NFR/scale 是否抓对 |
| Architecture | component boundary 是否合理 |
| Failure reasoning | 能否主动找 failure mode |
| Trade-offs | 是否解释 why，而不是只报 technology |
| Depth | 能否深入 streaming/GPU/fairness/context 至少两个 |

强 candidate 的语言通常是：

```text
“This solves X, but introduces Y.”

“Under a temporary burst this queue helps, but under sustained overload it only increases waiting time, so I also need admission control.”

“Pub/Sub decouples the producer from the connection server, but it doesn't solve replay.”

“Prefix caching reduces repeated prefill work, but it doesn't extend the model context window.”
```

这些句型背后体现的是 **system reasoning**。

---

# 你作为面试官最需要掌握的 10 个 distinction

```text
1. TTFT
   ≠ total generation latency

2. SSE
   ≠ WebSocket

3. Message
   ≠ Run

4. Pub/Sub
   ≠ replayable Stream

5. Redis Stream
   ≠ durable conversation DB

6. Queue
   ≠ infinite capacity

7. Rate limit
   ≠ admission control
   ≠ scheduler fairness

8. Request count
   ≠ compute cost

9. Prefix caching
   ≠ summarization

10. Client disconnect
    ≠ user cancellation
```

如果这 10 个你全部能讲透，基本已经比只背标准答案的 candidate 高一个层次。

---

# 64. 最后的“一张图记整题”

```mermaid
flowchart TD
    User[User] -->|POST prompt| Gateway[Gateway]
    Gateway --> Chat[Chat Service]
    Chat -->|Persist final state| DB[(Postgres<br/>Chat / Message / Run)]
    Chat -->|Quota / admission| Queue[Tier-aware Queue]
    Queue --> Scheduler[GPU Scheduler]
    Scheduler --> GPU1[GPU Worker<br/>continuous batching]
    Scheduler --> GPU2[GPU Worker<br/>continuous batching]
    GPU1 -->|Token delta| Stream[Redis Stream run:{id}]
    GPU2 -->|Token delta| Stream
    Stream -->|XREAD / resume| Delivery[Chat Service instance]
    Delivery -->|SSE| Browser[Browser]
    Delivery -->|Persist final state| DB
```

Conversation side：

```mermaid
flowchart TD
    A[Old History] --> B[Rolling Summary]
    C[Recent Turns] --> D[Exact text]
    B --> E[Prompt]
    D --> E
    F[New Prompt] --> E
    E --> G[Prefix / KV Cache] --> H[Inference]
```

---

# 65. 最终面试官心法

这题不要寻找一个“正确 architecture diagram”。

真正的问题链条是：

```mermaid
flowchart TD
    A[Can it work?] --> B[Can it stream?]
    B --> C[Can streaming survive failures?]
    C --> D[Can scarce GPU capacity absorb bursts?]
    D --> E[What happens under sustained overload?]
    E --> F[Can GPU utilization stay high?]
    F --> G[Can tenants share it fairly?]
    G --> H[Can long conversations remain affordable?]
```

每解决一个问题，再问：

> **“What breaks next?”**

这就是这道题最好的 interviewer 思维方式。

---

# Appendix A — 30 秒标准题目复述

> Design a text-only ChatGPT-like conversational AI serving system. Users can create chats, send prompts, receive streamed model responses, browse old conversations, and continue them with prior context. Treat the LLM as a black box. Optimize for low TTFT, resilient streaming, high availability, efficient use of constrained GPU capacity, fair sharing across product tiers, and manageable cost as conversations grow.

---

# Appendix B — Candidate 如果非常强，可以继续追的方向

这些属于扩展，不是原题核心：

```text
Tensor parallelism
Pipeline parallelism
NVLink / InfiniBand bottlenecks
Speculative decoding
Prefill/decode disaggregation
Semantic response caching
Model routing
Safety moderation while streaming
Cross-chat retrieval/memory
Multi-region inference routing
GPU failure recovery
KV cache migration
```

作为 interviewer，不要因为 candidate 没讲这些就扣普通 Senior 分；但 AI infra 岗位可以从这里继续深入。

---

# Appendix C — 最短 Cheat Sheet

```text
FR:
prompt → response
history → resume

NFR:
low TTFT
resumable streaming
availability
GPU scarcity
fairness

Streaming:
gRPC internal
SSE external
Run entity
Redis Stream for replay

GPU:
Queue absorbs burst
Admission control handles sustained overload
Continuous batching improves utilization

Fairness:
per-user concurrency
token budget
tier-aware weighted scheduling

Context:
prefix/KV cache → cheaper repeated prefix
summary → stay within context window

Durability:
Redis Stream = temporary
Postgres = final source of truth

Cancellation:
disconnect != cancel
explicit cancel reclaims GPU
```

## Candidate 作答顺序：从 HLD 到 Senior Deep Dive

| 阶段 | 说明什么 | 必须讲清的取舍 |
|---|---|---|
| 1. Scope / NFR | LLM 是 black box；支持对话、历史和上下文；优化 TTFT、可用性和 GPU 使用 | 不把时间花在训练、多模态等 out-of-scope 内容 |
| 2. 基础架构 | Client → Chat Service → DB / Inference Service | Chat tier 与 GPU tier 分开扩容 |
| 3. Streaming | POST 创建消息和 Run，SSE 观察生成过程 | SSE 单向推送；WebSocket 也可行，但解释选择理由 |
| 4. 断线恢复 | Worker 写 token delta 到 Redis Stream，客户端按 sequence 恢复 | Stream 只做短期 replay；Postgres 保存最终 Message |
| 5. GPU 调度 | 有界队列、admission control、continuous batching | 队列吸收突发，不会创造容量；批量吞吐和 TTFT 有冲突 |
| 6. 公平与成本 | 每用户并发数、token quota、tier-aware weighted scheduling | 避免 noisy neighbor，也防止低优先级请求长期饥饿 |
| 7. 长对话 | Prefix/KV cache + rolling summary | Cache 降低重复计算；Summary 控制上下文长度但有信息损失 |
| 8. 故障与取消 | 显式取消 Run；浏览器断线不等于取消 | 区分 transport failure、inference failure 和用户意图 |

一个好用的 Senior 回答句式是：**“这个机制解决 X；但在 Y 场景下仍会失败 / 带来代价，因此我会用 Z 缓解，并用指标 M 验证。”**例如：“Redis Stream 解决短暂断线后的 token replay，但不保证 GPU execution 能从崩溃点精确续跑；因此需要区分 stream 恢复与 inference 重试。”
