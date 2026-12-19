# 02 First Hop：Server 如何及时通知 Client？

## 1. 五种方式其实是五种打电话的方式

假设你订了一份外卖，要知道什么时候做好。你可以不断打电话问；也可以打一通电话等到做好；也可以一直保持一条通知线路；或者双方保持通话，随时说话。如果两个人需要实时视频，则建立适合媒体传输的通道。

这就是 Simple Polling、Long Polling、SSE、WebSocket 和 WebRTC 的区别。不要一看到“实时”就用 WebSocket。先问更新频率、延迟、方向和故障恢复要求。

## 2. Simple Polling（普通轮询）：每隔几秒问一下

客户端每隔固定时间发一个 HTTP GET 请求。服务器收到请求，读取当前状态或查询上次收到的消息之后的更新，再返回响应。没有更新也要回答。

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET updates after 100
    S-->>C: 空结果
    Note over C,S: 等待 2 秒，消息 101 产生
    C->>S: GET updates after 100
    S-->>C: message 101
    Note over C,S: 客户端保存 cursor=101
    C->>S: GET updates after 101
    S-->>C: 空结果
```

大白话：你每两分钟打电话问餐厅，“我的外卖做好了吗？”老板即使没做好也得接电话回答。老板不必长期记住你这通电话，但订单状态必须有地方保存。

### 2.1 Polling Interval 怎么选？

假设 1,000,000 在线客户端每 10 秒轮询一次：

```text
QPS = clients / polling interval
    = 1,000,000 / 10
    = 100,000 requests/sec
```

如果改成每秒一次，QPS 就变成 100 万。请求量和用户数成正比，与间隔成反比。这解释了为什么不应该为了追求毫秒级体验疯狂降低轮询间隔。

理想情况下，如果更新在轮询间隔内均匀发生，等待下一次 poll 的时间约 0 到 T 秒，平均 T/2，再加网络和处理时间。例如 T=2s，平均约 1 秒额外等待。实际还要考虑后台标签页被浏览器节流、请求慢、失败重试。

### 2.2 如何减少空请求的成本？

- 用 cursor（上次收到的 sequence number）而不是每次下载全部消息。
- 适当复用 HTTP keep-alive，减少 TCP/TLS 建立成本。
- 状态未改变时可以返回轻量结果或用 ETag/If-None-Match 做条件请求（仍然有请求成本）。
- 没有更新时延长间隔；用户切换到前台时恢复更快轮询。
- 多客户端加一点随机 jitter，避免同时发请求。

工程拓展：不要盲目用 `setInterval` 每两秒发一次。如果上一次请求还没结束，可能发生多个请求重叠。可以等上一次结束再安排下一次，并在组件卸载时取消。

```javascript
// 教学示意：cursor 来自服务端，applyUpdates 必须成功后才能推进
async function poll(signal) {
  let cursor = loadCursor();
  while (!signal.aborted) {
    try {
      const res = await fetch(`/updates?after=${encodeURIComponent(cursor)}`, {signal});
      if (!res.ok) throw new Error('poll failed');
      const body = await res.json();
      await applyUpdates(body.events);
      cursor = body.nextCursor;
      saveCursor(cursor);
    } catch (err) {
      if (signal.aborted) break;
      // 生产实现：区分认证失败、网络错误，使用指数退避与 jitter
    }
    await delay(2000 + Math.random() * 300);
  }
}
```

### 2.3 什么时候用？

订单状态、低频后台任务结果、几秒延迟可接受的仪表盘。尤其面试核心不在实时更新时，简单方案往往更合理。轮询不需要连接服务器保存持久的用户订阅，但 DB 或其他共享状态仍然需要保存业务数据。

**心法：延迟可以放宽，架构就可以变简单。先争取产品允许的延迟预算，再选方案。**

## 3. Long Polling（长轮询）：问一次，等有结果才回答

普通轮询：老板每次说“还没好”就挂电话。长轮询：老板说“你别挂，我做好了再告诉你”。客户端发送一次请求，服务器如果暂时没有新消息，就异步挂起该请求。有消息或等待超时时，服务器结束响应，客户端马上发新的请求。

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /updates?after=100
    Note over S: 暂时没有新数据，挂起请求
    Note over S: message 101 arrived
    S-->>C: 101，结束 response
    C->>S: GET /updates?after=101
    Note over S: 再次等待
    S-->>C: timeout，空结果
    C->>S: GET /updates?after=101
```

注意：长轮询延长的是 HTTP 请求等待时间，不代表每次都要重新建立 TCP 连接；只要 keep-alive 等条件允许，后续 HTTP 请求可以复用连接。

### 3.1 为什么高频更新会让 Long Polling 变慢？

![两次紧邻更新的长轮询时序](images/long-polling-timing.png)

把单程网络延迟假设为 100ms（不是 RTT）。两个更新相隔 10ms，且客户端收到第一条后立即请求下一条。

| 时间 | 发生的事 |
|---|---|
| t=0ms | 更新 1 到达服务器，服务器开始返回响应 |
| t=10ms | 更新 2 到达，但第一份响应已经发出 |
| t=100ms | 客户端收到更新 1，立即发出下一次请求 |
| t=200ms | 服务器收到第二次请求，返回已保存的更新 2 |
| t=300ms | 客户端收到更新 2 |

所以 update 1 的延迟是 100ms；update 2 的延迟是 300-10=290ms。这是假设单个未完成请求、响应结束后再请求的例子，不是每条长轮询必然延迟 290ms。实际可以在响应中批量返回已有更新。

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over S: t=0，update 1
    S-->>C: t=100 收到 1
    Note over S: t=10，update 2 已到，需保存
    C->>S: 下一次 poll，t=200 到达
    S-->>C: t=300 收到 2
```

本质：第二条消息在服务器上已经准备好了，但没有一个尚未完成的 HTTP response 可以承载它。只能等客户端重新发请求。SSE 恰好解决这个间隙。

### 3.2 超时和服务器资源

例如 server 最多等待 25 秒，proxy 的请求超时设置得更长（如 35 秒），client timeout 再留一点余量。数值是示例；要确认每一跳的实际限制。服务端异步挂起请求，不能让每个连接独占一个昂贵线程。要在断开时注销监听器，释放 socket 和订阅。

如果有一百万客户端且每 25 秒空响应一次，即使没更新，平均也约 40,000 QPS 的重建请求；同时可能仍有接近一百万 pending HTTP requests。降低请求频率不等于没有连接资源成本。

### 3.3 典型使用：等支付完成

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant P as Payment Provider
    participant D as Order DB
    B->>A: 创建订单
    A-->>B: order_id, PENDING
    B->>A: GET order status，长轮询
    P->>A: webhook: payment succeeded
    A->>D: 持久化成功状态
    A-->>B: PAID（唤醒等待者）
```

这里的支付 callback 与长轮询可能在不同服务器，需要后续章节的 Pub/Sub 或共享状态。一次 HTTP request 不应无限等支付几个小时；超时后重新查询即可。

**心法：低频事件适合等，高频事件适合流。**

## 4. SSE（Server-Sent Events）：收音机

SSE 是一种基于 HTTP 的文本事件流协议。客户端发起一个 HTTP 请求，服务端返回 `Content-Type: text/event-stream`，但不结束这个响应，而是不断发送事件。每发一个事件，不需要客户端再请求一次。

大白话：你去餐厅，服务员给你一个取餐广播频道。做完一道菜，就在频道说一声。不需要听到一次就重新订阅。

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as SSE Endpoint
    C->>S: GET /runs/123/events
    S-->>C: 200 text/event-stream
    S-->>C: event 1, token delta
    S-->>C: event 2, token delta
    S-->>C: event 3, token delta
    Note over C,S: 同一 HTTP response 持续打开
    C->>S: POST /runs/123/cancel（另一个 HTTP 请求）
    S-->>C: event done
```

SSE 单向的意思是这条 response stream 的业务事件只从 Server 到 Client，不是说整个应用只能单向通信。客户端可以用普通 POST/PUT 发送消息、提交 prompt、取消任务。HTTP/2 下甚至可共享底层连接的不同 stream。

### 4.1 SSE 消息格式长什么样？

```text
id: 101
event: delta [delta是能够只发送变化量就只发送变化量，不要发送所有消息，节省带宽，所有的传输优化能发送delta的就只发送delta]
data: {"text":"Hello"}

id: 102
event: delta
data: {"text":" world"}

id: 103
event: done
data: {"status":"completed"}

```

空行表示一个事件结束。`id` 是服务端定义的事件标识，`event` 是类型，`data` 是内容。HTTP/1.1 的未知长度响应可能采用 chunked transfer encoding；HTTP/2 使用自己的 framing。HTTP chunk 和 SSE event 不是同一种边界，不能假设一个 TCP packet 或 HTTP chunk 刚好是一条事件。

浏览器原生 EventSource 的简单例子：

```javascript
const source = new EventSource('/runs/123/events');
source.addEventListener('delta', e => {
  renderDelta(JSON.parse(e.data));
});
source.addEventListener('done', () => source.close());
```

EventSource 通常发 GET，适合通过 cookie 等方式认证；如果需要 POST 请求体或自定义 Authorization header，常见替代是 fetch streaming，应用自行处理 SSE 解析与重连。不要把长寿命敏感 token 放在容易被日志记录的 URL 中。

### 4.2 为什么断开重连是关键？curser记录位置+event log保存生成+replay断开地方重读

假设 AI 已输出到 event 102，Wi-Fi 断了。服务端继续生成 103、104。浏览器重新连接时可以携带 `Last-Event-ID: 102`。服务端必须能找到 103、104 并发送，再接实时更新。

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Endpoint
    participant L as Event Log
    E-->>C: id=102
    Note over C,E: 网络断开
    L->>L: 持久保存 103,104
    C->>E: reconnect, Last-Event-ID=102
    E->>L: read after 102
    L-->>E: 103,104
    E-->>C: replay 103,104
    E-->>C: live 105
```

EventSource 能处理重连协议，不会替你保存服务器端事件。没有日志就无法找回丢失的内容。连接重建也不意味着必须继续同一个物理 socket。

工程拓展：事件可以来自 Redis Streams、持久消息表或其他可按 cursor 回读的日志。不同产品要选 retention（保留期）。过期后返回 snapshot + 新 cursor，而不是假装历史永远在。详细并发恢复见第 04 章。

### 4.3 SSE 为什么有时“最后一次性吐出所有字”？

网络中间的 reverse proxy 可能先缓冲整个响应，再发送给客户端。服务端每次写事件却没有真正 flush，或者代理等待压缩缓冲区填满。最后用户就看到空白很久，再一次性出现整段文字。

```mermaid
flowchart LR
    A[LLM 每秒产生 token] --> P[Proxy 缓冲所有输出]
    P --> B[Browser 最后一次性收到]
```

排查思路：分别测服务端首次写出时间、经过代理的首字节时间、浏览器实际渲染时间。确认 proxy buffering、压缩、idle timeout、HTTP 协议支持，以及应用层是否及时 flush。SSE 注释心跳（如 `: ping\n\n`）可帮助避免空闲连接超时；必须根据实际代理限制设置。心跳不是用户业务事件。

### 4.4 优缺点与选择

优点：单条 HTTP response 连续推送，多次更新不需要反复请求，现代浏览器 EventSource 有重连支持。缺点：原生接口单向、需要整条网络链路支持 streaming、需要管理长连接和重连；HTTP/1.x 浏览器每 origin 的连接限制可能影响多个流（HTTP/2 的多路复用能缓解，但仍有 stream 限制）。SSE 不一定只能维持 30–60 秒，连接持续时间取决于基础设施及业务要求。

适合 AI 文字生成、订单进度、实时仪表盘、任务通知。若客户端上行操作不频繁，不要为了偶尔发一个 POST 就上 WebSocket。

**心法：一条流不断写，比每收到一句再问一句更适合高频下行。**

## 5. WebSocket：双方随时说话（办了俱乐部会员）

WebSocket 支持 Full-duplex（全双工）：连接建立之后，客户端和服务端都能随时发送消息。双方不需要每发送一条消息都发一个完整 HTTP request/response。

经典 HTTP/1.1 握手示意：

```http
GET /socket HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: <随机挑战值>
```

服务端接受时返回 `101 Switching Protocols` 并完成相应握手验证。之后双方使用 WebSocket frames。WebSocket 消息支持 text 或 binary，例如 JSON、Protobuf 等；不是所有消息都必须是 JSON。实际安全通信使用 `wss://`（TLS）。

```mermaid
sequenceDiagram
    participant C as Client
    participant S as WebSocket Server
    C->>S: HTTP Upgrade handshake
    S-->>C: 101 Switching Protocols
    C->>S: chat message
    S-->>C: message ack
    S-->>C: another user typing
    C->>S: read receipt
    S-->>C: incoming message
    Note over C,S: 任何一方都能主动发送
```

WebSocket 的典型浏览器接口：

```javascript
const ws = new WebSocket('wss://example.com/socket');
ws.onopen = () => ws.send(JSON.stringify({type:'subscribe', roomId:'r42'}));
ws.onmessage = e => handleEvent(JSON.parse(e.data));
ws.onclose = () => scheduleReconnectWithBackoff();
```

### 5.1 什么叫 Stateful Connection？

如果 Alice 的 WebSocket 连接在 Server A，其他服务器不能直接使用 Server A 进程持有的 socket 对象。它像一根已经插在 A 办公室的电话线，B 即使知道 Alice 的电话号码，也不能直接拿 A 的话筒讲话。

Server A 通常维护这样的本地连接表：

```text
user_id -> set of active connection objects
Alice -> [socket_12, socket_29]  # 手机与电脑
Bob   -> [socket_77]
```

Socket 不是数据库里一条可共享的普通记录。把 socket ID 放进 Redis，只能帮助定位，不能让另一台机器直接写入原来的连接。

### 5.2 为什么拆出专门 WebSocket Service？

```mermaid
flowchart LR
    C[User] <-->|WebSocket| L[L4 或兼容的 L7 LB]
    L <--> W[WebSocket Gateway Pool]
    W <--> S[Driver 或 Chat Service Pool]
    S --> D[(Durable Store)]
```

连接服务负责 authentication、connection lifecycle、订阅、心跳和消息转发。业务服务负责发送消息、司机位置规则、数据库、模型推理等。将长连接状态限制在连接服务，不要扩散到每个微服务。

像公司前台统一接电话，财务、人事、仓库只处理业务。即使更换财务程序，也不需要把所有顾客电话挂断。

### 5.3 部署与负载均衡为什么麻烦？

一台 WebSocket server 上可能有几万条活跃连接。新版本部署时，如果直接杀掉进程，用户会同时重连。如果所有用户一起找路由、订阅、回放历史，可能制造 Reconnect Storm。

工程拓展：Connection draining（连接排空）先停止接收新连接，通知现有客户端逐渐重连，给旧连接有限的完成时间。配合指数退避、随机 jitter、速率限制和容量余量。不是每次部署都必须无缝迁移原始 TCP 连接；通常断开并恢复应用状态更简单。

### 5.4 WebSocket 并不是消息队列

WebSocket 只负责活跃连接上的数据传输。服务器重启、用户离线或网络故障时，消息是否还能找回来，取决于业务 DB 或事件日志。TCP 在单条连接内提供字节顺序，不代表跨连接、跨服务器有全局消息顺序。

工程拓展：安全上要验证握手身份、浏览器 Origin（尤其 cookie 认证时）、每个 room/topic 的授权以及消息大小和速率。不要因为连接曾认证成功，就默认后续订阅任何用户都合法。

**心法：把连接管理从业务计算中拆开；WebSocket 是电话线，不是聊天记录。**

## 6. WebRTC：让两个客户端尽量直接交流

WebRTC (Web Real-Time Communication) 常用于视频、语音、屏幕共享和部分实时数据通信。它与 WebSocket 的核心区别不只是“更快”：WebSocket 典型架构是客户端与服务器通信；WebRTC 可建立 peer-to-peer（P2P）媒体/数据连接，也可与媒体服务器通信。

大白话：Alice 和 Bob 想打电话。中介先帮他们交换联系方式。如果他们都能直接联系，后续通话不需要中介转发每一句话。如果网络限制导致不能直接连，就需要中继帮忙转接。

### 6.1 为什么需要 Signaling Server、STUN、TURN？

- Signaling Server（信令服务）：双方需要交换会话描述（offer/answer）和候选连接地址（ICE candidates）。可以用 WebSocket、SSE 加 HTTP 等传送信令，WebRTC 本身不规定信令协议。
- NAT（Network Address Translation）：家里的设备可能只有私有 IP，路由器用公网地址及端口映射与外部通信；对方不能简单拿私有 IP 连进来。
- STUN：帮助设备发现经 NAT 映射后的公网地址和端口等信息；实际连通性由 ICE 的候选连接检查确定。
- TURN：无法直连时提供 relay（中继），双方经中继传送数据。需要服务器带宽，可能增加延迟和成本。

```mermaid
flowchart TD
    A[Client A] <-->|交换 offer/answer 和 ICE 信息| S[Signaling Server]
    B[Client B] <--> S
    A <-->|发现公网映射| T[STUN Server]
    B <--> T
    A <-->|ICE 选中直连路径时传输媒体| B
    A -.->|直连不可用时| R[TURN Relay]
    R -.-> B
```

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Signaling
    participant B as Client B
    A->>S: offer + candidates
    S->>B: forward offer/candidates
    B->>S: answer + candidates
    S->>A: forward answer/candidates
    Note over A,B: ICE connectivity checks，选择可用路径
    A->>B: encrypted media/data（或经 TURN）
    B->>A: encrypted media/data（或经 TURN）
```

### 6.2 为什么不能所有聊天室都使用 P2P？

两个人交流很自然。如果 100 人的群聊每个人都与其他 99 人建立直连，完整 mesh 有 `100 × 99 / 2 = 4,950` 对连接。每个人要承担多个上行副本和复杂网络状态，离线历史也难管理。

工程拓展：大型视频会议常用 SFU (Selective Forwarding Unit) 接收并转发媒体，客户端向 SFU 上传少量流，SFU 按需求分发。这与 TURN 的职责不同：TURN 提供网络中继；SFU 是媒体层转发系统。实时音视频也要考虑 jitter buffer、拥塞控制、码率自适应、加密和权限。普通聊天和仪表盘多数不需要这份复杂度。

**心法：直连省去中转，但把连接和带宽成本移到客户端；网络受限时仍需要中继。**

## 7. 最终选型决策树

```mermaid
flowchart TD
    A{需要视频音频或专门 P2P 媒体吗？}
    A -->|是| R[WebRTC]
    A -->|否| B{能接受几秒延迟吗？}
    B -->|是| P[Simple Polling]
    B -->|否| C{高频双向消息吗？}
    C -->|是| W[WebSocket]
    C -->|否| D{更新低频且想保持普通 HTTP？}
    D -->|是| L[Long Polling]
    D -->|否| E[SSE 加普通 HTTP 写入]
```

| 技术 | 发起方式 | 一次请求能收多次更新？ | 方向 | 最大代价 |
|---|---|---|---|---|
| Polling | 固定间隔 HTTP GET | 一次响应可批量，但不是持续流 | Client 发起 | 空请求和延迟 |
| Long Polling | 请求等待更新或超时 | 返回后要重新请求 | Client 发起 | 请求间隙和挂起资源 |
| SSE | 持续 HTTP response | 是 | 也是一次http请求，但是response是stream的 | Proxy/重连/连接管理 |
| WebSocket | 握手后保持连接 | 是 | 双向 | Stateful connection 管理 |
| WebRTC | 信令 + ICE | 是 | 媒体或数据通道 | NAT、TURN、拓扑复杂度 |

面试英文：

> I would start with polling if a few seconds of staleness is acceptable. For frequent server-to-client updates, SSE is a simpler streaming option. If both sides need to send frequent messages, I would use WebSockets and isolate connection state in dedicated gateway servers. For real-time audio or video, I would consider WebRTC with signaling and ICE, plus relay or media infrastructure as needed.
