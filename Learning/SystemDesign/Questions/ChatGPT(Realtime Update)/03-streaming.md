# 03 · 第一跳，为什么回答能一小段一小段出现？

[目录](README.md) · 上一章 [基础架构](02-chat.md) · 下一章 [断线重放](04-replay.md)

想象你打电话请朋友翻译一篇长文章。他可以读完全部再告诉你，也可以每翻好一句就念一句。后一种做法让你一开始就能听，整篇翻完仍然可能要半分钟。**Streaming 最直接改善的是用户何时能开始读。**

## 在白板上拆成两段

```mermaid
flowchart TD
  W["GPU Worker · 产生文字"] -->|"第二跳 Second Hop"| S["Chat Service · 持有用户连接"]
  S -->|"第一跳 First Hop"| B["Browser · 显示文字"]
  B -.->|"独立 HTTP 请求"| S
  style W fill:#fef3c7,stroke:#d97706,color:#78350f
  style S fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  style B fill:#dcfce7,stroke:#16a34a,color:#14532d
```

从客户端往系统里看，最靠近用户的一段叫 First Hop。回答实际从 GPU 往外送，先走内部那段。这里的 hop 是逻辑通信段，网络中可能还有多台代理。

| 问题 | First Hop | Second Hop |
|---|---|---|
| 谁和谁说话 | 浏览器与持有连接的服务 | 生成文字的 Worker 与转发服务 |
| 要解决什么 | 有字就推到屏幕 | 让正确实例拿到这次生成的片段，换实例后能续读 |
| 先做什么 | 选 SSE、WebSocket 或轮询 | 简单版本直连 gRPC，可靠续读版本使用共享日志 |
| 生活例子 | 服务员把菜端给客人 | 后厨把每道菜交给负责这桌的服务员 |

## 方案一 · Polling 每隔几百毫秒来问一次

```mermaid
flowchart TD
  C["浏览器"] -->|"每 300 ms 查询"| G["Gateway"]
  G --> S["Chat Service"]
  S -->|"启动生成"| W["Inference Worker"]
  W -->|"每小段都写"| D[("Postgres 临时片段")]
  S -->|"每次查询都读"| D
  S -->|"返回新增内容"| C
```

每位顾客不停问「好了吗」，柜台忙着接电话。12 万条活跃流每隔 0.3 秒问一次，就有 **40 万次查询/秒**。回答很活跃时一次可能拿到好几段，等排队或首字时还会空查。每 500 ms 问一次，恰好错过轮询的新字最多得再等接近 500 ms。若到达相位均匀，平均多等约 250 ms。

此外，每次查询都要有地方读。频繁向主库写入零碎文本会放大写入压力。低频查看报表进度仍适合轮询，逐段打字需要更及时的交付。

## 方案二和三 · WebSocket 与 SSE

| 维度 | WebSocket | SSE，Server-Sent Events |
|---|---|---|
| 方向 | 同一个通道双向持续收发 | HTTP 响应中服务端持续向浏览器写事件 |
| 日常直觉 | 双方都有话筒的通话 | 你收听播报，需要反馈时另外发请求 |
| 浏览器重连 | 通常应用自己管理 | 原生 EventSource 遇到可重试的断开会自动重连 |
| 补历史 | 都需要应用层保留数据 | 用事件 id 可以告诉后端从哪续 |
| 适合什么 | 双向高频交互、实时协作 | 提交一次后连续收文本、进度通知 |

这里输入问题一次，回答持续下行，停止操作偶尔发生，用普通 HTTP POST 即可。WebSocket 也能流式传文字。若产品改成持续上传音频，用户随时打断，双向通道的价值才显著增加。

### 最小流式版 · 浏览器用 SSE，内部用 server-streaming gRPC

```mermaid
sequenceDiagram
  participant C as 浏览器
  participant S as Chat Service
  participant D as Postgres
  participant W as GPU Worker
  C->>S: POST 问题
  S->>D: 保存问题并创建 R7
  S-->>C: 202 和 runId R7
  C->>S: GET R7 的 SSE
  S->>W: Generate R7
  loop 生成期间
    W-->>S: gRPC 返回一段文字
    S-->>C: SSE delta
  end
  S->>D: 保存最终回答并结束 R7
  S-->>C: done
```

这个教学版本先假设同一台 Chat Service 一直在，也只触发一次推理。gRPC 的 server streaming 允许调用方发一次请求，Worker 沿同一 RPC 陆续返回多条类型明确的消息。常见实现使用 HTTP/2 多路复用和 Protobuf。若内部先把全文攒起来，外面接上 SSE 也要等到最后才能看到字。

**下一步会拆掉对固定实例的依赖。** 最终版由任务队列触发生成，GET 只读已有 Run。浏览器重连发十次 GET，也不该让 GPU 算十次。

## 读懂一小段 SSE

原生浏览器 `EventSource` 使用 GET，因此可以先 POST 取得任务号，再 GET 订阅。若使用支持响应流的 `fetch`，也可以直接接收 POST 的流式响应，重连和事件解析要另行设计。分开两条接口的额外收益是能用 runId 查询、重接和取消。

```http
POST /chats/C8/messages HTTP/1.1
Content-Type: application/json
Idempotency-Key: ask-17

{"content":"如果下雨呢？"}
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"runId":"R7"}
```

浏览器接着请求 `GET /runs/R7/stream`，响应示例如下。每个空行表示一个完整事件结束。

```text
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache

id: 1710000000000-0
event: delta
data: {"seq":41,"text":"可以把第二天改成"}

id: 1710000000000-1
event: delta
data: {"seq":42,"text":"去海洋馆。"}

id: 1710000000001-0
event: done
data: {"messageId":"M10"}

```

| 字段 | 谁用它 |
|---|---|
| id | 传输游标。这里直接用 Redis Stream entry ID |
| event | 浏览器据此选择 delta、done 等处理函数 |
| seq | 本例额外加的连续业务序号。用于检查重复和缺段 |
| text | 这一小段新增的文字（delta），可能包含多个模型 token |

```js
const source = new EventSource("/runs/R7/stream")
source.addEventListener("delta", event => {
  const { seq, text } = JSON.parse(event.data)
  applyInOrder(seq, text, event.lastEventId)
})
source.addEventListener("done", () => source.close())
```

`applyInOrder` 是业务逻辑占位，下一章给出具体判断。收到 done、cancelled 或明确终止的 failed 后主动关闭 EventSource，避免已结束还一直重连。浏览器原生 EventSource 不方便自定义 Authorization header，实际可用同源安全会话 cookie，重连仍需检查 Run 的所有权。

## 为什么发 Delta，别反复发全文？

假如完整答案是「下雨去海洋馆」，为了演示，每次增加一小段。

| 批次 | 每次重发累计全文 Snapshot | 只发新增部分 Delta |
|---|---|---|
| 1 | 下雨 | 下雨 |
| 2 | 下雨去 | 去 |
| 3 | 下雨去海洋馆 | 海洋馆 |

假设每次多一个等长单位，4,000 个单位的回答走累计快照，一共传 `1 + 2 + … + 4,000 = 8,002,000` 个单位。走增量只需 4,000 个单位。前者约为后者 **2,000.5 倍**。这是正文量的估算，不含协议、重放、事件 ID 等开销。

## 已选 SSE，为什么线上仍然一大坨文字一起出现？

- **代理缓冲（proxy buffering）** 会把小段攒大再发。检查每一层是否及时 flush，压缩也可能引入等待。
- **空闲超时（idle timeout）** 可能在长排队阶段关闭连接。设置合适的超时，必要时发 SSE 注释心跳。心跳不算 TTFT。
- **慢客户端（slow consumer）** 读不动时会堆内存。限制每连接缓冲量，过慢时断开后按游标补读，避免拖住 GPU。
- **定位顺序**　依次记录模型首次产出、转发服务首次收到、网关首次写出、浏览器首次显示。找到最大的时间差再动手。

> “During generation, traffic is mostly one-way. I’d use SSE for the reply and a separate POST for cancellation. For a first version, a server-streaming gRPC call can carry deltas from the worker to the chat server.”

**一句心法**　先画数据方向，再问连接断了谁能补。协议能送到眼前，补发能力要另外设计。
