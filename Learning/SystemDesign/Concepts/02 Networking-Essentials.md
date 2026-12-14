# 计算机网络：中文理解 + 英文面试版

这份笔记尽量用大白话解释网络。先记住一件事：**网络就是让不同设备能找到彼此、把消息送过去，再把结果送回来。**

面试不只是背协议名字，更重要的是说清楚：**这个场景有什么需要？为什么选这个办法？它的代价是什么？**

阅读方法：先用中文理解概念，再记住表格里的英文术语；面试时试着用文末的英文句型解释选择理由。

## 先记住这张地图

| 名字 | 大白话：它负责什么 |
| --- | --- |
| DNS | 把网站名字查成服务器地址 |
| IP | 把数据包往目标设备方向送 |
| TCP / UDP | 决定数据怎么送：尽量可靠，还是尽量及时 |
| HTTP / HTTPS | 规定浏览器和服务器怎么请求、怎么回答 |
| REST / GraphQL | 设计 API（程序之间使用的接口）的方式 |
| gRPC | 服务之间高效通信的一种方式 |
| SSE / WebSocket | 服务器推送消息，或双方持续聊天 |
| WebRTC | 浏览器里的语音、视频等实时通信 |
| CDN | 把图片、视频等内容放到离用户近的地方 |
| Load Balancer | 把请求分给多台服务器 |

### 高频英文术语对照

| English term | 中文理解 |
| --- | --- |
| Domain name / IP address / port | 域名 / 设备地址 / 设备里的程序入口 |
| Request-response | 请求一次、服务器回答一次 |
| Connection reuse | 复用已经建立的连接 |
| Stateless | 单看一个请求，不一定知道它之前属于谁 |
| Reliability / ordered delivery / retransmission | 可靠性 / 按顺序送达 / 重新发送 |
| Resource / endpoint | 资源 / API 的访问入口 |
| Over-fetching / under-fetching | 拿到多余数据 / 一次请求没拿够 |
| Streaming | 数据持续分批传送 |
| Unidirectional / bidirectional | 单向通信 / 双向通信 |
| Signaling / relay | 协商连接信息 / 中继转发数据 |
| Cache / origin server | 缓存副本 / 原始内容所在的服务器 |
| Load balancing / health check | 分配请求 / 检查服务器是否健康 |
| Timeout / retry / exponential backoff / jitter | 超时 / 重试 / 指数退避 / 随机抖动 |
| Idempotency / idempotency key | 重复执行仍保持同一结果 / 防重复操作的键 |
| Circuit breaker / cascading failure | 熔断器 / 故障逐级扩散 |

### 面试黄金口诀

> **DNS 找地址，TCP 保可靠，UDP 求及时，HTTP 管请求，REST 设计 API，gRPC 常用于服务间通信，SSE 单向推送，WebSocket 双向聊天，WebRTC 做实时音视频，CDN 降延迟，负载均衡分流量，重试配退避，熔断防雪崩。**

这是快速回忆的口诀，不是死规定。比如 UDP 本身不保证可靠，但 QUIC 可以在 UDP 之上增加可靠传输；具体选型还是要结合需求和代价。

一次典型访问，可以先想成：

```mermaid
flowchart LR
    U[浏览器发出请求] --> D[DNS 查询网站地址]
    D --> E[浏览器连接服务器]
    E --> L[负载均衡器挑一台服务器]
    L --> S[服务器处理请求]
    S --> DB[(数据库)]
    DB --> S
    S --> R[浏览器收到结果并显示页面]
```

## 1. 网络分层（Network Layers）：像寄快递一样理解

网络有很多层。面试设计系统时，先理解下面三层就够用了：

| 层 | 常见东西 | 可以怎么想 |
| --- | --- | --- |
| 应用层 | HTTP、DNS、WebSocket | 信里写什么、双方用什么格式说话 |
| 传输层 | TCP、UDP、QUIC | 怎么把消息从一个程序送到另一个程序 |
| 网络层 | IP | 数据要送到哪台设备 |

可以把一次通信想成寄快递：应用层写好内容，传输层选择运输方式，IP 层根据地址把包裹送往目标设备。

```mermaid
flowchart TD
    A[应用层：写好消息内容] --> T[传输层：选择传输方式]
    T --> I[网络层 IP：送往目标设备]
```

真实网络还包含链路层等其他层；上表是为了先抓住系统设计中常用的部分。


### 配图理解

```mermaid
flowchart BT
    Physical["1. Physical Layer（物理层）"] --> DataLink["2. Data Link Layer（数据链路层）"]
    DataLink --> Network["3. Network Layer（网络层）"]
    Network --> Transport["4. Transport Layer（传输层）"]
    Transport --> Session["5. Session Layer（会话层）"]
    Session --> Presentation["6. Presentation Layer（表示层）"]
    Presentation --> Application["7. Application Layer（应用层）"]
```

## 2. 输入网址后，发生了什么？（What happens when you type a URL?）

比如你打开 `https://shop.example.com/products/7`：

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant DNS as DNS
    participant S as 网站服务器
    participant DB as 数据库
    B->>DNS: shop.example.com 的地址是什么？
    DNS-->>B: 返回一个 IP 地址
    B->>S: 建立安全连接，然后请求商品 7
    S->>DB: 查询商品 7
    DB-->>S: 返回商品信息
    S-->>B: 返回 HTTP 响应
    B->>B: 显示商品页面
```

浏览器会先检查缓存；需要时通过 **DNS** 查询 IP，再建立或复用连接（常见为 TCP，HTTP/3 使用基于 UDP 的 QUIC）。HTTPS 还会通过 TLS 建立加密连接。请求可能经负载均衡器转发，由应用服务查询数据库或其他服务，再返回 HTTP 响应。

**注意：** TCP 的连接建立和 TLS 握手不是每个 HTTP 请求都必定重新来一次。浏览器可以复用已经建立的连接。

面试问“输入网址之后发生什么”，按 **DNS → 连接 → HTTP 请求 → 服务处理 → HTTP 响应** 讲，再补充缓存、TLS、负载均衡等，就很清楚。


### 配图理解

如果连接结束且不再复用，TCP 通常通过 FIN/ACK 完成关闭：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: FIN：客户端不再发送数据
    S-->>C: ACK：确认收到
    S->>C: FIN：服务器也准备关闭
    C-->>S: ACK：确认收到
```

## 3. DNS、IP、端口是什么？（Domain Name, IP Address, Port）

- **域名**是容易记的名字，例如 `example.com`。
- **IP 地址**像设备的邮寄地址，网络用它来找到目标设备。
- **端口**像一栋楼里的房间号，帮助数据找到设备上正确的程序。
- **DNS**像电话簿，帮你查域名对应的 IP。DNS 结果可以缓存，也可能根据地区或配置返回不同地址。

可以这样记：**域名找地址，IP 找设备，端口找程序。**

## 4. TCP、UDP、QUIC 怎么选？（Transport Protocols）

### TCP

TCP 会努力做到：数据送到、顺序正确；发现丢失时会重传。适合不能随便漏数据的通信，例如网页请求、文件传输和许多数据库连接。

代价是需要维护连接和可靠传输机制，遇到丢包时可能等待重传。不要简单说“TCP 一定慢”：速度还受网络状况、连接复用、实现方式等影响。

### UDP

UDP 不负责确认每份数据都送到，也不保证顺序。它的机制更简单，应用可以自行决定哪些数据值得重发。

适合更看重及时性的场景，例如实时语音、视频或某些游戏数据。旧的一帧如果已经过时，等它重传回来可能还不如直接用新的一帧。

### QUIC

QUIC 基于 UDP，但自己实现了可靠传输和加密等能力，是 HTTP/3 使用的传输协议。**不要把“UDP”直接等同于“不可靠的应用体验”**：更高层协议可以补上需要的能力。

| 比较 | TCP | UDP |
| --- | --- | --- |
| 送达确认、重传 | 有 | 协议本身不提供 |
| 数据顺序 | 提供有序字节流 | 不保证 |
| 常见考虑 | 可靠、通用 | 简单、及时，应用自行处理 |
| 例子 | 许多 HTTP 连接 | 实时媒体、部分游戏通信 |

面试表达：**如果数据漏了就不对，优先考虑可靠传输；如果过时的数据比丢掉更糟，考虑允许丢包、优先及时送达的方案。**

记忆口诀：**TCP：宁可等一下，也要尽量可靠送到；UDP：旧消息过时了，宁可丢也别晚到。** 这是帮助记忆的说法，不表示所有 TCP 场景都慢，也不表示 UDP 应用一定不可靠。

## 5. HTTP 和 HTTPS（Request-Response, TLS）

**HTTP**是浏览器和服务器交流的一套规则。通常是“请求一次，服务器回答一次”：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: HTTP 请求：GET /users/7
    S-->>C: HTTP 响应：200 OK + 用户资料
```

请求里通常有方法、路径、标头和可选的内容；响应里通常有状态码、标头和可选的内容。

常见方法：

| 方法 | 常见用途 |
| --- | --- |
| GET | 读取内容 |
| POST | 创建内容或提交操作 |
| PUT / PATCH | 更新内容 |
| DELETE | 删除内容 |

**HTTPS = HTTP + TLS**。TLS 帮助加密通信，并验证服务器身份，降低别人偷看或偷偷篡改数据的风险。线上网站通常应使用 HTTPS。

HTTP 通信常被称作“无状态”：单看一个请求，服务器不一定知道它和之前哪个请求属于同一个用户。需要时可以用 Cookie、Token 或服务器端会话来关联用户。

**无状态不等于每次请求都新建网络连接。** HTTP/1.1、HTTP/2 等都可以复用连接。

## 6. API：REST 和 GraphQL（API Design）

API 是程序之间约定好的接口。比如手机应用向服务器请求用户资料。

### REST

REST 通常围绕“资源”设计路径和操作，例如：

- `GET /users/7`：读取用户 7
- `POST /users`：创建用户
- `PATCH /users/7`：更新用户 7
- `DELETE /users/7`：删除用户 7

它常见、直观，也容易使用 HTTP 缓存。缺点是不同页面需要的数据不一样时，可能要调用多个接口，或者收到一些暂时用不到的字段。

### GraphQL

GraphQL 让客户端在查询中说明自己需要哪些字段，例如只要用户名和头像。它能让客户端更灵活地拿数据，但服务端和缓存设计也会更复杂；还需要限制查询深度和资源消耗。

GraphQL 不保证永远只用一个请求，也不会自动保证查询很快。

| 比较 | REST | GraphQL |
| --- | --- | --- |
| 取数据的方式 | 调用不同资源接口 | 发查询并选择字段 |
| 上手与维护 | 通常较直观 | 需要额外设计和管理 |
| 缓存 | 常见 HTTP 缓存较直接 | 通常要多做一些设计 |
| 适合考虑 | 常规、清楚的资源接口 | 多种客户端需要不同字段组合 |

举个例子：页面只要用户的名字和头像时，REST 接口可能还返回年龄、邮箱等暂时用不到的资料，这叫 **over-fetching（拿多了）**。如果页面还要用户最近的帖子，可能需要再请求另一个接口，这叫 **under-fetching（一次没拿够）**。GraphQL 可以让客户端写出想要的字段，例如 `user { name avatar }`，但实际是否减少请求或数据量，还取决于服务端实现。

| 面试对比点 | REST | GraphQL |
| --- | --- | --- |
| 形象比喻 | 点固定套餐 | 自己点需要的菜 |
| 常见优点 | 简单、成熟、HTTP 缓存较直接 | 客户端取字段更灵活 |
| 常见代价 | 可能拿多了，或要调用多个接口 | 服务端、缓存和查询保护更复杂 |
| 记忆重点 | 大多数普通 API 可先考虑 | 客户端需求多变时再考虑 |

面试默认可以从 REST 讲起；只有当“客户端灵活取数”确实解决问题时，再说明为什么考虑 GraphQL。


### 配图理解

```mermaid
flowchart LR
    subgraph REST["REST：按资源调用接口"]
        RClient["页面"] -->|GET /profile/7| RServer["REST 服务"]
        RClient -->|GET /status/7| RServer
        RClient -->|GET /group/1| RServer
        RClient -->|GET /group/2| RServer
    end
    subgraph GraphQL["GraphQL：描述需要的字段"]
        GClient["页面"] -->|查询 name、status、groups| GServer["GraphQL 服务"]
    end
```

## 7. gRPC：服务之间的高效通信（Service-to-Service Communication）

gRPC 常用于后端服务互相调用。它通常使用 Protocol Buffers（一种紧凑的数据格式），并常搭配 HTTP/2。

优点是接口定义清楚、数据紧凑，并支持多种流式通信模式。代价是需要使用相应工具和客户端；浏览器直接使用 gRPC 也有额外限制，通常要经过适配。

```mermaid
sequenceDiagram
    participant A as 服务 A
    participant B as 服务 B
    A->>B: gRPC：查询用户资料
    B-->>A: 返回结构化的用户资料
```

面试时可以说：**浏览器面向用户的普通 API 常见 REST；后端服务之间需要明确接口、高效调用或流式通信时，可以考虑 gRPC。** 这是常见起点，不是硬性规定。


### 配图理解

```mermaid
flowchart LR
    Client["调用方"] <--> Web["Web Server"]
    Client <--> API["API Server"]
    Web <--> Compute["High-performance Computation Server"]
    API <--> Internal["Internal APIs"]
    Compute <--> Internal
```

## 8. 服务器怎么把消息推给客户端？（Real-Time Communication）

普通 HTTP 常见模式是客户端发起请求、服务器返回响应。如果客户端想持续收到更新，可以考虑以下方式：

### SSE（Server-Sent Events）：服务器单向推送

SSE 使用一条保持打开的 HTTP 响应，让服务器不断向浏览器发送事件。方向主要是 **服务器 → 浏览器**。浏览器可以用 `EventSource` 接收。

例如，股票价格有变化时服务器发一条更新，而不是让浏览器每秒问一次“有变化吗？”

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器
    B->>S: 建立 SSE 请求
    S-->>B: 事件：价格 101
    S-->>B: 事件：价格 102
    S-->>B: 事件：价格 103
```

连接可能因为网络或代理设备而断开。浏览器通常会尝试重连；如果需要补回断线期间的消息，服务端还必须保存事件并支持按事件 ID 补发，**单靠自动重连不保证消息不丢**。代理缓冲也可能增加延迟，需要正确配置。

SSE 仍然是 **一次 HTTP 请求和一条持续打开的 HTTP 响应**，不是每个事件都重新发一次请求。服务器把事件一条条写进响应内容，浏览器一边收到一边处理。事件可以带 ID；重连时浏览器可发送最后收到的 ID（`Last-Event-ID`），服务端再根据保存的事件记录决定是否补发遗漏内容。

适合新闻通知、订单状态等以服务器通知为主的场景。

### WebSocket：双方都能持续发送（Bidirectional Communication）

WebSocket 建立后，客户端和服务器都可以随时发消息，适合聊天、在线协作等双方都要频繁说话的场景。

浏览器通常先通过 HTTP 发起握手，再升级为 WebSocket。连接会保持较长时间，因此要考虑断线重连、连接状态和大量连接的扩展问题。

HTTP 本身也可以复用连接；不要把 WebSocket 的优势说成“HTTP 每次请求都要重新建连接”。WebSocket 的关键优势是**持续、双向通信模式**。

### SSE 和 WebSocket 对比

| 比较 | SSE | WebSocket |
| --- | --- | --- |
| 消息方向 | 主要是服务器 → 客户端 | 客户端和服务器都可发送 |
| 常见场景 | 通知、状态更新 | 聊天、协作 |
| 浏览器使用 | `EventSource` | `WebSocket` |
| 需要考虑 | 断线、补发、代理缓冲 | 断线重连、连接管理、扩展 |

### WebSocket 和 gRPC Streaming 对比

| 比较 | WebSocket | gRPC Streaming |
| --- | --- | --- |
| 常见位置 | 浏览器与服务端，也可用于服务间 | 常见于后端服务之间 |
| 双向持续传输 | 支持 | 支持 |
| 数据格式 | 可传文本或二进制 | 通常用 Protocol Buffers |
| 浏览器直接使用 | 浏览器原生支持 | 通常需 gRPC-Web 等适配 |
| 选择时考虑 | 浏览器实时双向通信 | 服务间类型化接口和流式通信 |

### WebRTC：实时音视频（Real-Time Audio and Video）

WebRTC 常用于浏览器或应用间的实时音频、视频和数据通信。它可以尝试让两端直接通信，但通常还需要一个服务器先帮双方交换连接信息（信令）；网络条件不允许直连时，可能需要 STUN 帮忙发现网络地址，或通过 TURN 中转数据。

```mermaid
flowchart LR
    A[用户 A] <-->|尝试直接传输音视频| B[用户 B]
    A --> S[信令服务：交换连接信息]
    B --> S
    A --> STUN[STUN：发现公网映射地址]
    B --> STUN
    A -.直连失败时.-> T[TURN 中继]
    T -.转发媒体或数据.-> B
```

WebRTC 常见于视频会议。不要简单说“视频一定点对点”或“一定只用 UDP”：实际连接方式取决于网络和实现。

**好记的比喻：**

- REST / HTTP：像发一条问题，对方回一条答案。
- SSE：像听广播，主要由电台向你播报。
- WebSocket：像打电话，双方都可以说话。
- WebRTC：像实时音视频通话，尽量让两端直接连，连不上时可以中转。

## 9. CDN 和负载均衡器（Content Delivery Network and Load Balancer）

### CDN

CDN 会把图片、视频、网页文件等常用内容放到离用户更近的服务器。用户拿附近的副本，通常更快，也能减少源站压力。

CDN 特别适合缓存静态内容。像个人账户信息、刚刚改变的数据，不能不加判断就公开缓存。

### 负载均衡器（Load Balancer）

当一台服务器忙不过来时，可以让多台服务器一起工作。负载均衡器接收请求，再按规则把请求交给其中一台。

```mermaid
flowchart LR
    U[用户请求] --> LB[负载均衡器]
    LB --> A[服务器 A]
    LB --> B[服务器 B]
    LB --> C[服务器 C]
```

- **L4 负载均衡**主要根据 IP、端口等网络信息转发。
- **L7 负载均衡**能理解 HTTP 等应用层信息，例如按域名或路径分流。

WebSocket 是应用层协议，也可以经由能处理相应连接的负载均衡器转发；不要把“WebSocket 必须用 L4”当成规则。需要关注连接保持、超时、健康检查和多台服务器间的状态共享。


### 配图理解

```mermaid
flowchart LR
    Small1["一台小服务器"] -->|Vertical scaling：Scale up| Big["一台更大的服务器"]
    Small2["一台服务器"] -->|Horizontal scaling：Scale out| S1["Server 1"]
    Small2 -->|增加副本| S2["Server 2"]
    Small2 -->|增加副本| S3["Server 3"]
```

![示意图](images/02-networking-essentials-figure-41-1.png)

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as L4 Load Balancer
    participant S as Backend Server
    Note over C,S: TCP three-way handshake；负载均衡器转发报文
    C->>LB: SYN
    LB->>S: SYN
    S-->>LB: SYN-ACK
    LB-->>C: SYN-ACK
    C->>LB: ACK
    LB->>S: ACK
    Note over C,S: TCP connection close
    C->>LB: FIN
    LB->>S: FIN
    S-->>LB: ACK
    LB-->>C: ACK
    S->>LB: FIN
    LB->>C: FIN
    C-->>LB: ACK
    LB-->>S: ACK
```

## 10. 多地区部署（Regionalization）

把服务部署在多个地区，可以让用户连到较近的机房，降低网络延迟，也能帮助应对地区性故障。

不过，多个地区也带来数据同步、跨区访问、故障切换和费用等复杂问题。用户离哪台服务器近，不代表所有数据都能安全地只放在那个地区。

面试时要说明权衡：**更快、更有韧性，通常意味着系统更复杂，也更需要认真设计数据一致性。**

## 11. 超时、重试和退避（Timeout, Retry, Backoff）

网络请求可能变慢、失败或迟迟没有答复。客户端应设置**超时**，避免一直等。

如果失败后立即不断重试，可能把已经很忙的服务压得更糟。常见办法是逐渐拉长等待时间，并加一点随机变化：

```text
第 1 次失败：等约 1 秒
第 2 次失败：等约 2 秒
第 3 次失败：等约 4 秒
每次等待再加一点随机时间（jitter）
```

这叫**指数退避 + 随机抖动**。重试次数也应该有限；不是所有错误都适合重试。

特别要记住：请求超时不代表服务器一定没做成事。比如支付请求已经扣款，只是回复在路上丢了，客户端重试就可能再次扣款。

## 12. 幂等：防止重试造成重复操作（Idempotency）

如果同一个操作做一次和做多次，最终效果相同，就叫**幂等**。读取资料通常是幂等的；“扣 10 元”重复执行就不是。

常见办法是让客户端为一次操作生成唯一的 **Idempotency Key（幂等键）**。服务器记录这个键处理过的结果；同一个键再次送来时，返回之前的结果，而不是再扣一次。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 支付服务
    C->>S: 扣款 10 元，Key=order-123
    S-->>C: 扣款成功
    Note over C,S: 回复超时，客户端不知道是否成功
    C->>S: 重试，仍使用 Key=order-123
    S-->>C: 返回之前的成功结果，不重复扣款
```

幂等键要能代表“同一次业务操作”，并由服务器可靠保存和校验。

## 13. 熔断器（Circuit Breaker）：故障时先停一下

如果一个服务一直失败，调用它的其他服务还不停重试，故障可能像多米诺骨牌一样扩散。

熔断器会观察失败情况。失败太多时先暂停调用；过一会儿试探少量请求。如果服务恢复，就继续正常调用。

```mermaid
stateDiagram-v2
    [*] --> Closed: 正常调用
    Closed --> Open: 失败太多，暂时停止调用
    Open --> HalfOpen: 等一段时间后试探
    HalfOpen --> Closed: 试探成功，恢复
    HalfOpen --> Open: 试探仍失败，继续等待
```

这不是把故障修好，而是避免故障继续扩大。熔断后要按业务决定是快速报错、返回可接受的旧数据，还是使用其他备用方案。

## 14. 面试选型速查

| 场景 | 常见起点 | 为什么 / 要留意什么 |
| --- | --- | --- |
| 普通网页和 API | HTTPS + REST | 简单、通用；连接可以复用 |
| 不同客户端想灵活挑字段 | GraphQL | 更灵活，但要管理查询成本和缓存 |
| 后端服务互相调用 | gRPC 或 HTTP API | 看团队工具、接口和性能需求 |
| 服务器不断推送通知 | SSE | 方向简单；断线补发需服务端支持 |
| 聊天、实时协作 | WebSocket | 双向持续通信；要管理长连接 |
| 实时语音、视频 | WebRTC | 要考虑信令、直连和中继 |
| 图片、视频等静态内容 | CDN | 更靠近用户；注意缓存与隐私 |
| 请求可能失败 | 超时 + 有限重试 + 退避 | 避免无限等待或重试风暴 |
| 可能重复提交的付款 | 幂等键 | 让同一业务操作只产生一次效果 |
| 下游服务持续故障 | 熔断器 | 暂停调用，避免故障扩散 |

再用一句口诀快速选实时通信：

> **普通请求用 HTTP/REST；只要服务器通知我，用 SSE；双方都要频繁说话，用 WebSocket；要传实时音视频，考虑 WebRTC；后端服务间要高效流式通信，可考虑 gRPC Streaming。**

这些是常见起点，不是死规定。面试回答时，可以补充场景、流量、可靠性、延迟、成本和团队维护能力，再说明为什么选它。

## 最后一分钟复习

1. **DNS**：把域名查成 IP。
2. **IP**：把数据往目标设备送；**端口**：找到设备上的程序。
3. **TCP**：提供可靠、有序的传输；**UDP**：简单，不保证送达和顺序；**QUIC**：在 UDP 上实现可靠传输等能力。
4. **HTTP**：请求与响应的规则；**HTTPS**：HTTP 加上 TLS 保护。
5. **REST**：按资源设计接口；**GraphQL**：客户端说要哪些字段。
6. **SSE**：服务器单向推送；**WebSocket**：双方持续通信；**WebRTC**：实时音视频。
7. **CDN**让内容离用户近；**负载均衡器**把请求分给多台服务器。
8. **超时、有限重试、退避、幂等键、熔断器**，一起帮助系统更稳。

面试记忆线：**先让客户端找到服务器，再安全地把请求送过去；服务器完成工作并返回结果；遇到实时、故障或大流量需求时，再选择相应的通信和保护办法。**

## 英文面试表达练习

不用一开始就追求复杂句子。先用简单英文说清楚**场景、选择、原因和代价**。

### 1. 输入网址后发生什么？

> When a user enters a URL, the browser resolves the domain name using DNS. It then establishes a connection to the server, sends an HTTP request, and receives an HTTP response.

用户输入网址后，浏览器通过 DNS 查询域名，再连接服务器、发送 HTTP 请求并接收响应。

### 2. TCP 和 UDP 怎么选？

> TCP provides reliable and ordered delivery, while UDP has less built-in overhead and does not guarantee delivery or order. I would choose based on whether reliability or low latency matters more.

TCP 更强调可靠和有序；UDP 本身不保证送达和顺序、机制更简单。根据场景更看重可靠性还是低延迟来选。

### 3. SSE 和 WebSocket 怎么选？

> I would use SSE when the server mainly needs to push updates to the client. I would use WebSocket when both sides need to send messages frequently.

主要由服务器推送更新时考虑 SSE；双方都要频繁发送消息时考虑 WebSocket。

### 4. 为什么要设置重试和幂等键？

> I would set a timeout and retry transient failures with exponential backoff and jitter. For operations like payments, I would use an idempotency key to prevent duplicate processing.

设置超时；遇到暂时性故障时用指数退避和随机抖动重试。支付等操作使用幂等键，避免重复处理。

### 5. 怎么说明架构选择？

> I would start with **[choice]** because **[reason]**. The main trade-off is **[cost or limitation]**. If **[requirement]** becomes more important, I would consider **[alternative]**.

我会先选 **[方案]**，因为 **[理由]**。主要代价是 **[成本或限制]**。如果 **[某项需求]** 更重要，我会考虑 **[替代方案]**。


## 15. 进一步理解 TCP 握手、拥塞控制和 HTTP 版本

TCP 三次握手像打电话确认双方都能听见：客户端 SYN，服务端 SYN-ACK，客户端 ACK。建立连接后用序列号和确认号跟踪字节。接收窗口限制发送方不要把接收方塞满；拥塞控制则根据网络状况调整发送速度。两者不是一回事。

假设传 1、2、3 三段，2 丢了，TCP 会重传缺失字节。即使 3 已经到达，应用也要等 2 才能按序读取。这就是传输层 head-of-line blocking 的直觉。

| HTTP 版本 | 大白话 | 代价 |
|---|---|---|
| HTTP/1.1 | 一条连接可复用，常用多连接实现并发 | 同一连接上的请求可能排队 |
| HTTP/2 | 一条 TCP 连接里多条逻辑 stream 交错传输 | TCP 丢包仍可能阻塞多个 stream |
| HTTP/3 | 使用 QUIC，多条 stream 可独立可靠传输 | UDP 网络可达性和实现复杂度 |

例如网页同时下载头像、CSS、商品资料。HTTP/2 可以交错发送这些响应，不必等整个头像下载完才发商品资料；HTTP/3 在某条 stream 丢包时，其他 stream 不必因该 stream 的缺失数据而一起等待，但仍共享拥塞控制。

## 16. Load Balancer 的算法和连接状态

Round robin 像老师轮流给三位同学分任务；least connections 像超市选择排队最短的窗口；hash routing 像固定把某个学生分到同一个教室。长连接负载不一定等于连接数：一个 WebSocket 可能一直闲着，另一个每秒发千条消息。

L4 可以按连接信息转发，L7 可以按 HTTP 路径把 /images 和 /orders 分给不同服务。健康检查发现服务器不健康后停止分配新请求，但已经存在的连接仍可能断开。部署时 connection draining 给旧连接时间完成，不能保证所有连接都自然结束。

## 17. 故障预算与重试放大（工程拓展）

假设 A 调 B，B 调 C，每层最多尝试三次，最坏 C 可能收到 9 次请求。若每层都盲目重试，故障会放大。设置端到端 deadline、限制重试预算、只重试暂时性错误，并为写操作设计幂等。

例如用户只愿等 500ms，网关已用 100ms，就不能让下游再等完整 500ms。把剩余 deadline 传下去。Bulkhead 像船的隔水舱：不同下游使用独立线程池或并发额度，避免一个慢服务占满全部资源。

> I would use bounded retries, propagate deadlines, and isolate downstream failures to prevent cascading failures.
