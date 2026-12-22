# 04 · 第二跳，手机掉线时，第 42 段去哪了？

[目录](README.md) · 上一章 [SSE 与 gRPC](03-streaming.md) · 下一章 [GPU 调度](05-gpu.md)

> 如果面试官说 “The browser reconnects automatically, so are we done?” 可以先回答 “Reconnecting restores the connection. To restore the missing text, I also need a replay position and a retained log.”

## 把事故按秒放慢

| 时刻 | 手机 | 后台 |
|---|---|---|
| 10:00:00 | 已显示 41「可以把第二天改成」 | Server A 持有 SSE |
| 10:00:01 | 进电梯掉线 | Worker 生成 42「去海洋馆」 |
| 10:00:02 | 仍无信号 | Worker 生成 43「，下午坐火车回家」 |
| 10:00:03 | 重连落到 Server B | Worker 正准备发 44「。」 |

需要 Server B 先拿到 42 和 43，再接着传 44。另一种事故是部署新版本时 Server A 被替换，效果类似。**刚好换服务器时，有没有一个独立于 A 和 B 的地方，记得 Worker 刚才说过什么？**

## 第一步 · 把生产者和转发者拆开

以前一台 Chat Service 既接 GPU 流，又接浏览器。一旦它退出，这座桥就断了。可以让 Worker 只管向 `run:R7` 发布，哪个服务实例持有浏览器连接，就由它订阅。

```mermaid
flowchart TD
  W["Inference Worker"] -->|"发布增量"| P["Redis Pub/Sub · run:R7"]
  P -->|"原先订阅"| A["Chat Service A"]
  P -->|"重连后订阅"| B["Chat Service B"]
  A -.->|"旧 SSE 已断"| C["手机"]
  B -->|"新 SSE"| C
  S["Chat Service"] -->|"启动 R7"| W
  S --> D[("Postgres 聊天记录")]
```

**Pub/Sub 像现场广播。** 第 42 和 43 段发出时若没有订阅者接收，它们就错过了。B 订阅同名频道只能等新内容。等最终答复存好，可以重新拉全文，但用户在中途看到的句子依旧有洞。

### 哪些场景能接受错过？

在线人数从 100 → 101 → 102。如果你最后收到最新快照 102，漏掉 101 通常没关系。文字增量 A → B → C，漏掉 B 后再收到 C 并不能还原 ABC。这就是为什么需要讨论消息表达的是**当前状态**还是**变化片段**。

## 第二步 · Redis Streams 保存一小段可重放的历史

```mermaid
flowchart TD
  S["接收提问的 Chat Service"] -->|"提交 R7"| W["GPU Worker"]
  W -->|"XADD · 新增文字"| L[("Redis Stream · run:R7")]
  L -->|"A 已读至 41"| A["转发实例 A"]
  L -->|"B 从上次 ID 之后读"| B["转发实例 B"]
  A -.->|"原连接中断"| C["浏览器"]
  B -->|"SSE 补 42、43，接着发 44"| C
  W -->|"完成时一次提交"| D[("Postgres · Message 与 Run")]
  D -->|"历史或全文兜底"| S
  style L fill:#fef3c7,stroke:#d97706,color:#78350f
  style D fill:#dcfce7,stroke:#16a34a,color:#14532d
```

像一段有回放功能的直播。每个 Run 一本临时记录，每条新增片段有书签 ID。A 下线时，Worker 继续在记录里追加。B 从同一本记录的书签后面往下读。转发实例不再需要知道目标 Worker 的地址。

| 具体动作 | 命令或字段 | 大白话 |
|---|---|---|
| 追加 | `XADD` | 在末尾写一行，拿到 entry ID |
| 新用户第一次读 | `XREAD` 从 `0-0` 开始 | 读仍保留的开头，避免漏掉先于 GET 到达的内容 |
| 追上后等新消息 | `XREAD BLOCK` | 没有新内容时先等一会儿，无需高频空查 |
| 连接恢复 | SSE 的 `Last-Event-ID` | 浏览器告诉服务端上次读到哪个书签 |
| 限制长度 | `MAXLEN` | 每个流只留近期若干条 |
| 回收 | `TTL` / `EXPIRE` | 结束后再留一小段时间供重连 |

### 一个可以手推的重连例子

上个事件的传输 ID 是 `1710000000000-0`，业务序号是 41。Worker 在用户离线期间继续追加，下面两条写入命令用 `*` 让 Redis 自己生成 ID。

```text
XADD run:R7 MAXLEN ~ 2048 * seq 42 text "去海洋馆"
XADD run:R7 MAXLEN ~ 2048 * seq 43 text "，下午坐火车回家"
XREAD BLOCK 5000 COUNT 100 STREAMS run:R7 1710000000000-0
```

最后一条读取严格晚于指定 ID 的记录。读完一批要把下一次读取的起点换成最后一条实际读到的 ID。已经追上时，最多阻塞等待 5 秒，再按同一游标继续。首次读取若误用 `$` 只等未来事件，早于订阅发出的文字就可能消失。

```mermaid
sequenceDiagram
  participant C as 手机
  participant A as 服务 A
  participant L as Redis Stream
  participant B as 服务 B
  participant W as Worker
  A-->>C: SSE 41 带 id
  Note over C,A: 断开或部署
  W->>L: XADD 42
  W->>L: XADD 43
  C->>B: GET R7 携带上次 id
  B->>L: XREAD 从 41 对应 id 之后读
  L-->>B: 42 和 43
  B-->>C: 顺序补发
  B->>L: XREAD BLOCK 从 43 的 id 继续
  W->>L: XADD 44
  L-->>B: 44
  B-->>C: SSE 44
```

**为什么选普通 XREAD？** 同一个 Run 若允许手机和电脑同时看，两台设备各有自己的阅读位置，都要看到完整答案。把两台设备放在同一个分工消费组里，会把工作分给其中一方，难以满足各自完整阅读的需求。

## 第三步 · 知道这套机制能救到哪儿

**entry ID 和 seq 各管一件事。** Redis ID 有顺序，数值未必连续。看到下一条 ID 跳了很多，无法据此判定漏字。给每个 Run 的输出事件额外分配连续 seq，重试写同一个事件时保持同一 seq，才方便识别重复和缺口。

```text
已应用到 41，收到 41 或更小   → 跳过重复
已应用到 41，收到 42         → 追加文字，记录已应用位置
已应用到 41，直接收到 44     → 暂停拼接，先请求重放
重放最早只能读到 43          → 已遇到缺口，进入恢复流程
```

浏览器原生 EventSource 自动重连会带它记住的最后事件 ID。应用若要覆盖刷新、切设备或「事件已收到、UI 尚未应用」的窗口，需要保存**已经应用的文本与对应游标**，或从头重建。新打开的页面不能只拿书签却没有前文。发现缺口时可以关闭当前流，以应用确认的位置重新请求，例如 `?after=...`，服务端校验该游标属于当前授权 Run。

### 保留窗口算给你看

假设平均每秒 20 个事件，最多保留约 2,048 条，约覆盖 102 秒。若每秒 100 个事件，能覆盖的时间只剩约 20 秒。假设 12 万条流都写满，每条正文加应用字段 80 B，逻辑量约 `120,000 × 2,048 × 80 = 19.7 GB`。还要另算 Redis 结构、复制、最近已结束但未过期的流等。`MAXLEN ~` 是近似裁剪，不能当精确内存上限。

| 发生了什么 | 能拿什么恢复 | 用户会看到什么 |
|---|---|---|
| 客户端掉线或转发实例消失，缺段仍在 | 继续读同一个 runId | 先补后追，允许重发并去重 |
| 流被裁剪，已完成 | 查 Postgres 最终 Message | 用全文替换本地半段，防止重复 |
| 流被裁剪，尚未完成 | 若有快照，从快照接增量。基础版等待最终结果 | 显示恢复中，别把不连贯的文字硬拼上去 |
| Redis 故障丢失近期记录 | 取决于复制和持久化设置，可回退到最终结果 | 无法承诺每个中间 token 都可找回 |
| 推理 Worker 本身崩溃 | 流只留已产生的片段，无未来计算状态 | 标记本次失败，保留已显示部分，允许重新生成 |

**如果面试官要求 GPU 崩了还要继续呢？** 进阶可以持久保存准确输入、模型版本、已确认输出 token ID 等，在另一台 Worker 重新 prefill 后续写。若要求与原来未发生故障的未来输出逐字一致，还牵涉采样状态和执行确定性。仅存文字片段无法作此保证，先谈恢复目标和代价。

### 最后 1% 的正确性

1. Worker 或它调用的完成服务把完整 assistant Message 与 Run 的 done 状态放在同一短事务中。以 runId 做唯一约束，重复完成只产生一个最终回答。
2. 事务成功后才发 done。数据库已经提交、done 恰好丢失时，客户端可查 Run 状态并拿到最终回答。服务端读流超时也查一次终态，避免无限等。
3. 完成后设置短 TTL。活跃期给足时间或按心跳续期，配合孤儿 Run 清理。客户端重连仍校验所有权。
4. 高并发时按 runId 分散到不同分片，对连续小片段做有上限的合并。量化查询连接、写入速率、内存、重放命中率和缺段恢复次数。

> “Each run has a short replay log. A new chat server reads after the last event ID and then follows the same log live. If the cursor is too old, I fall back to the committed message. A failed inference worker needs a separate recovery plan.”

**迁移题**　直播字幕、日志 tail、Agent 运行进度，先问新状态能否覆盖旧状态，再决定要不要留日志、留多久、错过窗口后从哪里重建。
