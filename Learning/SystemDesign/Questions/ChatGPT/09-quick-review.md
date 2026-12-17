# 面试前五分钟 · Design ChatGPT

[回目录](README.md) · [完整英文模拟](08-interview.md) · [卡住数字时](01-scale.md)

## 第 1 分钟 · 画出两条路

```mermaid
flowchart TD
  C["浏览器"] -->|"POST 提问"| S["Chat Service"]
  S -->|"按用户核算额度"| Q["有界优先队列"]
  Q -->|"有余量才领"| W["GPU · 连续拼批"]
  W -->|"输出 delta"| R[("Redis Streams · 短期重放")]
  R -->|"按书签取"| S
  S -->|"SSE"| C
  S <-->|"历史与任务"| D[("Postgres")]
  W -->|"写最终答复"| D
  S -.->|"明确取消"| W
  style S fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  style W fill:#fef3c7,stroke:#d97706,color:#78350f
  style D fill:#dcfce7,stroke:#16a34a,color:#14532d
```

**去程**　提问 → 建 Run → 准入排队 → 有空的 GPU 接单。  
**回程**　新增文字 → 短日志 → 转发实例 → SSE → 屏幕。  
**收尾**　完整回答和 Run 终态存进数据库，额度按实际结算。

## 第 2 分钟 · 四句主动开口

1. **缩范围**　“Can we focus on text chat, streaming replies, and resuming saved conversations?”
2. **问体验**　“What’s our first-token target, and should a run survive a client disconnect?”
3. **问规模**　“Do we know peak prompts per second and average stream duration? If not, I’ll make a rough estimate.”
4. **带方向**　“I’ll start with the chat and history APIs, then focus on reconnects and GPU scheduling.”

## 第 3 分钟 · 六个数字

| 心算 | 设计结论 |
|---|---|
| 2 亿 DAU × 每人 3 问 ÷ 86,400 ≈ 7k/s | 是平均值。假设峰值约 3 倍，取 20k/s |
| 20k/s × 6 秒 ≈ **12 万并发流** | 网关看同时持有多少连接 |
| 12 万 ÷ 0.3 秒 = **40 万轮询/s** | 用 SSE 持续下发 |
| 500 ms 首字目标，若排队占 800 ms | 先修准入或容量，再调传输 |
| 50 轮 × 500 tokens = **25k 历史 tokens** | 重复计算用前缀缓存，窗口不足用摘要 |
| 预留 1,200 输入 + 800 输出，实际输出 300 | 等权示例退 500，按 runId 只退一次 |

卡数另算。先问同一模型、同类输入输出、同一延迟目标下，每副本能承载几条序列、每秒多少 token、需要几张卡。

## 第 4 分钟 · 听到追问就定位

```mermaid
flowchart TD
  X{"用户遇到了什么？"}
  X -->|"半天没首字"| A["分段查 TTFT · 排队、读题、传输"]
  X -->|"说一半漏字"| B["查 runId、最后书签和重放窗口"]
  X -->|"有些人一直等"| C["查预算、并发上限与等级保底"]
  X -->|"忘了前面的要求"| D["查本轮输入、摘要和相关原话"]
```

| 问到 | 一句抓住要点 |
|---|---|
| Message / Run | 文字记录说了什么，Run 记录这次尝试到了哪一步 |
| First / Second Hop | 第一跳把字推到手机，第二跳把字交给持有连接的实例 |
| SSE / WebSocket | 单向连续输出用 SSE，双向高频互动再考虑 WebSocket |
| Pub/Sub / Streams | 现场广播可能错过，可重放日志按书签补 |
| 断线 / 取消 / GPU 故障 | 断线续读，取消停算，计算节点丢失另谈重试或重建 |
| Queue / Batch / Backpressure | 缓冲短峰，空位随时补，持续超载要限制接单 |
| Fairness / Priority | 每人能花多少，空出资源先轮到谁 |
| Prefix cache / Summary | 前者省重复 prefill，后者省上下文位置 |

## 第 5 分钟 · 关掉图，完整讲一遍

> I’d give each generation a run ID. The user submits a prompt once and opens an SSE stream for that run. The chat service checks ownership, builds the prompt from saved history, and reserves a token budget.
>
> GPU workers pull from a bounded, weighted queue and use continuous batching. As one sequence finishes, another can join. Workers append text deltas to a short replay log. If the connection drops, any chat server can resume after the last event ID while the entries are still available.
>
> I’d commit the final reply and run status together. An explicit stop releases compute and settles usage. For longer chats, I’d reuse stable prefixes and summarize older turns, keeping recent exchanges and important constraints intact.
>
> I’d validate the design with first-token latency, gaps between tokens, reconnect success, and wait times by tier.

**最后自测**　新服务器拿到了最后事件 ID，就一定能接回完整回答吗？

<details><summary>只看这一道容易出错的题</summary>

还需要该 Run 的缺失片段仍在、客户端持有对应前文、用户仍有权限。若日志被裁剪，取已保存的全文或等待最终结果。Worker 若已崩溃，过去的日志无法继续计算未来的文字。

</details>

**带到下一道系统设计题的五个问题**　谁在做事？谁在等结果？中途断开从哪里继续？资源不够先服务谁？哪份数据是最终依据？
