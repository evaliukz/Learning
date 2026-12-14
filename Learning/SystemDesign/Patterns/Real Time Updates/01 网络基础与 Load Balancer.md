# 01 网络基础与 Load Balancer

## 1. 为什么实时系统离不开网络基础？

你在手机上点击发送消息，实际上手机要把一段数据交给另一台机器。对于普通网站，可能只需取一次网页；对于聊天室，手机要与服务器保持联系，让消息随时送达。两者的差异不仅在 API，还在连接的生命周期。

想象寄快递：要知道地址，要决定运输方式，还要规定包裹里面的单据如何填写。网络也分层（Layered Architecture），每一层只处理自己负责的事情。上层不用关心网线电压的细节。

| 层 | 常见技术 | 大白话 |
|---|---|---|
| L3 Network Layer | IP | 决定包裹送往哪个地址，怎么经过中间道路 |
| L4 Transport Layer | TCP / UDP | 决定运输是不是有连接、重传、排序 |
| L7 Application Layer | HTTP / WebSocket / DNS | 约定包裹里业务信息怎么写、怎么读 |

### IP Address 与 Port

IP 地址像学校地址；Port 像学校的不同办公室门牌。学校一个地址，却有教务处、医务室、财务处。服务器也可以用一个 IP 提供多个服务，例如 HTTPS 通常使用 443 端口。

IP 是 best-effort delivery，尽力送达：包可能丢失、重复或者乱序。IP 不负责证明收件人已经看完包裹内容。

### DNS：不用背 IP 地址

浏览器知道 `example.com`，但网路需要知道 IP。DNS (Domain Name System) 是查通讯录的过程。

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS Resolver
    participant S as Server
    B->>D: example.com 的地址是什么？
    D-->>B: IP address
    B->>S: 连接对应地址和端口
```

DNS 结果可能有缓存和 TTL。DNS 本身可以通过 UDP 或 TCP 等方式传输。浏览器不会为每一条 WebSocket 消息都重新查询 DNS。

## 2. TCP vs UDP

假设你寄一份重要合同。TCP 像可靠快递：每页编号，发现缺页要求补寄，最后按顺序交给你。UDP 像直接往邮箱扔一张明信片：不先打电话确认，不负责发现是否丢失或乱序。

### TCP (Transmission Control Protocol)

连接型（Connection-oriented）协议。建立连接后提供可靠、有序的字节流（Byte Stream）。如果部分数据丢失，TCP 会尝试重传；后面的字节可能要等待前面的缺口补齐。

TCP 是双向的，但应用可以规定只往一个方向发送业务数据。它的可靠性只针对传输层，不能证明服务端已经把订单写进数据库。

例如浏览器发送 `POST /orders`，服务器扣款成功但响应丢失。TCP 无法让浏览器知道扣款结果，重试必须使用幂等键（Idempotency Key）。

### UDP (User Datagram Protocol)

不需要 TCP 式握手就可以发送数据报（Datagram），不内置可靠重传与排序。不是说 UDP 必然丢包，而是它不提供这些保证。应用可以自行建立可靠机制，例如 QUIC 运行于 UDP 上。

对于视频通话，某个旧画面丢了，等补寄到达时人已经说了下一句话。跳过旧画面可能比等待更合理。这就是实时媒体常用 UDP 的直觉。WebRTC 也可能通过 TURN 中继等方式使用其他传输路径。

| | TCP | UDP |
|---|---|---|
| 连接 | 有 | 无 TCP 式连接 |
| 顺序与可靠性 | 传输层提供有序字节流、重传 | 不提供保证 |
| 数据边界 | 应用自行定义消息边界 | 数据报有边界 |
| 适合 | HTTP/1.1、HTTP/2、传统 WebSocket | 实时媒体、QUIC 等 |

**心法：重要数据别轻易丢，过时数据别死等。协议要配合业务语义。**

## 3. TCP 三次握手 (Three-Way Handshake)

打电话前先确认双方都能听见。

- SYN：我想建立连接，告诉你我的初始序列号。
- SYN-ACK：收到，我也准备建立连接。
- ACK：收到你的确认，可以开始传数据。

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S-->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: TCP 连接已建立
    C->>S: HTTP GET /updates
    S-->>C: HTTP response
    Note over C,S: 若不复用连接，开始关闭
    C->>S: FIN
    S-->>C: ACK
    S->>C: FIN
    C-->>S: ACK
```

这是简化的正常建立和关闭过程；实际 FIN 与 ACK 可以组合，也有异常断开。HTTPS 还需要 TLS 握手，建立加密和身份认证。现代 HTTP 可以复用 TCP，HTTP/3 则使用 QUIC，不能把每个 HTTP 请求都等同于重新握手。

### RTT (Round Trip Time)

单程 50ms，那么理想 RTT 约为 100ms。TCP 建立通常需要约一个 RTT 才能正常发送应用数据（忽略优化）。如果再考虑 TLS、HTTP 请求和服务端处理，首次响应可能需要多次 RTT。

例如同一请求需要两次串行网络调用，每次 RTT 40ms，光等网络就约 80ms。把两次调用合并成一次可能节省约 40ms。

### 为什么长连接不是免费的？

连接建立后，两端要记住 IP、端口、发送和接收序列号、缓冲区、拥塞控制等状态。服务器进程还可能维护 socket、文件描述符（File Descriptor）、TLS 状态、应用订阅关系。

工程拓展：假设每条连接占用 20KB 的应用和系统内存，100 万连接就是约 20GB（十进制估算，真实内存与协议栈、缓冲区、TLS、消息量有关）。长连接减少重复建连，却把成本换成长期资源占用。不是每条连接都要绑定一个线程；异步 I/O、event loop 等方式可以让少数线程处理大量等待中的连接。

## 4. HTTP Request 和 TCP Connection 不是同一件事

TCP 像电话线路，HTTP 请求像通过电话问一个问题。电话线路可以不断开，继续问下一个问题。

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: 复用同一条 TCP/TLS connection
    C->>S: GET /profile
    S-->>C: 200 OK
    C->>S: GET /updates
    S-->>C: 200 OK
    C->>S: GET /updates
    S-->>C: 200 OK
```

HTTP Keep-alive 解决的是连接复用，不是服务器随时主动发送业务更新。HTTP/2 可以在同一连接上 multiplex（多路复用）多个 stream，但普通 HTTP 请求仍是由客户端发起。

工程拓展：SSE 是一次 HTTP response 持续输出，HTTP keep-alive 则允许一次响应结束后继续发下一个请求。两者都能减少连接建立次数，含义完全不同。

## 5. Load Balancer 为什么存在？

一个超市开了 10 个收银台，门口有工作人员安排客人去不同窗口。这就是负载均衡器（Load Balancer, LB）。对于 HTTP 请求，可以把下一次请求给另一台健康服务器；对于 WebSocket，一旦建立连接，不能把同一条活着的连接随便转给另一台机器。

### L4 Load Balancer（Transport Layer）

根据网络/传输层信息选择后端，比如源和目标 IP、port、protocol。通常以 flow/connection 为粒度转发，不需要理解 HTTP path 或 JSON。

```mermaid
flowchart LR
    C[Client TCP Connection] --> L[L4 LB]
    L --> A[Server A]
    L --> B[Server B]
    L --> D[Server C]
    X[同一个活跃 flow 通常绑定选定后端] -.-> L
```

用 L4 转发 WebSocket 的好处是它不必理解 HTTP Upgrade 之后的每条消息。实际实现可能是 NAT、代理或其他网络机制；上图表达连接亲和性，不限定实现。

### L7 Load Balancer（Application Layer）

L7 LB 理解 HTTP，因此可以按 URL、Header、Cookie 等信息路由。像医院分诊台，看到患者要看眼科还是儿科，再决定去哪。

```mermaid
flowchart LR
    C[Browser] --> L[L7 LB]
    L -->|/chat| A[Chat API]
    L -->|/orders| B[Order API]
    L -->|/stream| S[Streaming Endpoint]
```

```mermaid
sequenceDiagram
    participant C as Client
    participant L as L7 Proxy
    participant S as Backend
    Note over C,L: 客户端连接终止于代理
    C->>L: HTTP request
    Note over L,S: 代理建立或复用后端连接
    L->>S: Forward request
    S-->>L: Response
    L-->>C: Response
```

L7 通常可以终止 TLS，提供认证、路由、限流等能力，但需要额外处理。支持 WebSocket Upgrade 或 HTTP streaming 的 L7 代理也可以用于实时系统，不能一概说 L7 不支持 WebSocket。需要确认整条链路的超时、缓冲、连接升级配置。

| 问题 | L4 LB | L7 LB |
|---|---|---|
| 根据什么路由 | IP/port/flow | HTTP path/header/cookie 等 |
| 能否按 URL 区分服务 | 通常不能 | 可以 |
| 是否适合 WebSocket | 自然适合 TCP 连接 | 支持升级的代理同样适合 |
| 是否适合 SSE/Long Polling | 可转发 | 常用，但须处理超时和缓冲 |

### Least Connections（最少连接数）

对于长连接，Round Robin（轮流分配）不一定能均匀地分布现有连接：Server A 之前的用户都还在线，Server B 的用户大多离开了。新连接应该优先考虑较少连接的节点。

工程拓展：连接数相同也可能流量不同。1000 个只等通知的用户与 1000 个每秒发几十条消息的用户成本不同。需要结合 active connections、message rate、CPU、memory、outbound bandwidth、send queue depth 等指标。

**记忆：HTTP 请求可以换窗口；已经接通的电话不能随便换人。L4 看运输信息，L7 看业务信息。**

## 面试英文表达

> I would distinguish the transport connection from the application protocol. Persistent connections avoid repeated handshakes but require memory and connection state. For long-lived connections, I would use a compatible load balancer, monitor active connections and traffic, and handle connection draining during deployments.
