# 08 · 白板总图与一场可以开口练的模拟面试

[目录](README.md) · 上一章 [长对话](07-context.md) · 下一章 [五分钟速记](09-quick-review.md)

## 先给自己两分钟画图

先遮住总图。在纸上标出长期保存回答、排队等计算、暂存新增文字的三个位置。再加一条箭头，标出用户点击停止时，信号怎么传给正在计算的那台机器。

<details><summary>可选的白板练习底图（图中文字本身模糊，只看框线即可）</summary>

![模糊的白板练习底图，可自主尝试安排客户端、服务和存储的相对位置](assets/whiteboard.png)

框线只供练习布局，具体组件和方向见下方可编辑的完整图。

</details>

## 最终架构 · 先走接单，再走回传

```mermaid
flowchart TD
  C["Web / Mobile"] <-->|"HTTP 与 SSE"| G["API Gateway / LB"]
  G <--> S["Chat Service 集群"]
  S <-->|"读历史、建 Run"| D[("Postgres · Chats / Messages / Runs")]
  S <-->|"按用户预留额度"| B["Quota / Rate Limiter"]
  S -->|"通过准入后派发"| Q["Bounded Priority Queue"]
  Q -->|"有余量才取任务"| W["GPU Workers · Continuous Batching"]
  W <-->|"复用同一前缀"| K["Worker 本地 KV Cache"]
  W -->|"追加增量"| L[("Redis Streams · 每个 Run 一条流")]
  L -->|"按游标读取、补发"| S
  W -->|"保存回答与用量"| D
  S -.->|"取消意图和控制信号"| W
  D -.->|"按 Run 幂等结算"| B
  style Q fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  style W fill:#fef3c7,stroke:#d97706,color:#78350f
  style L fill:#fce7f3,stroke:#be185d,color:#831843
  style D fill:#dcfce7,stroke:#16a34a,color:#14532d
```

这是逻辑图。数据库指向额度服务的虚线表示结算程序依据已提交的用量对账。Worker 保存回答也可以经内部完成接口。每个箭头都代表一个有责任方的动作。

**按这五笔画，脑子就不会同时装十个框。**

1. **聊天**　浏览器 → 网关 → Chat Service ↔ Postgres。先让人能提问、读历史，明确业务状态存在哪里。
2. **计算**　从 Chat Service 拉一条线到任务队列，再到 GPU Worker。每个任务固定 runId、模型、输入快照或其引用。
3. **回传**　从 Worker 经过 Redis Streams 回到任意 Chat Service 实例，沿 SSE 送回浏览器。完成后由服务把最终答案写库。
4. **容量**　在队列前放额度检查，队列分等级且有边界。Worker 内做动态拼批，优先考虑有热前缀且不拥堵的副本。
5. **故障**　标出重连位置、最终持久副本、取消控制线和幂等结算。面试官通常能从这里听出你能否独立处理故障。

## 一次请求完整走读

```mermaid
sequenceDiagram
  participant U as 手机
  participant S as Chat 服务
  participant P as 数据库
  participant Q as 调度队列
  participant W as Worker
  participant L as 输出流
  U->>S: POST 消息和幂等键
  S->>P: 查归属与历史
  S->>S: 拼输入、核算配额、判断是否接单
  S->>P: 保存问题、Run 与派发记录
  S-->>U: 202 和 R7
  S->>Q: 可靠派发 R7
  U->>S: GET R7 的 SSE
  Q-->>W: Worker 有容量，领取 R7
  W->>W: 尝试复用前缀，开始推理
  loop 生成期间
    W->>L: XADD 追加 delta
    L-->>S: XREAD 获得新增片段
    S-->>U: SSE 发送 id 和 delta
  end
  W->>P: 事务提交回答、用量与 done
  W->>L: 追加终态事件
  L-->>S: 读到 done
  S-->>U: 完成，关闭流
```

派发工作和浏览器打开 SSE 可以交错。即使第一个 token 比订阅更早到达，第一次从已保留的开头读就能接住。网络断开不应重新 POST 用户消息。用户显式点击 Stop 则走独立的取消路径。

### 这三处一致性怎么选？

| 场景 | 可以接受什么 | 怎么保证 |
|---|---|---|
| 昨天的会话刚改标题 | 侧栏短暂滞后 | 分页读副本。当前页面可先保留本次写入 |
| 同一用户点了两次提交 | 不希望同一意图扣两遍或产生两条答案 | 幂等键、Run 有效执行权、唯一完成记录 |
| 权限、取消与完成竞争 | 不越权，不让两个互斥终态都成功 | 服务端授权、条件写、原子提交与对账 |

「可用性优先」要落到具体操作上。访问已保存历史时，GPU 池忙仍可正常读。无法核实权限或结算状态时，就不能靠猜测放行。若把 99.9% 作为按时间衡量的月度可用性目标，30 天约有 43.2 分钟不可用预算。按请求成功率统计时应改用失败请求占比，并说清过载拒绝如何计算。

## 45 分钟怎么分配

这是练习节奏，追问来了可随时调整。

| 分钟 | 你的目标 | 主动推进的一句话 |
|---|---|---|
| 0–4 | 定边界、首字目标、故障范围 | “Can we narrow this to text chat and saved conversations?” |
| 4–8 | 只算会改变设计的数字 | “I’ll estimate concurrent streams separately from prompt arrivals.” |
| 8–14 | API、数据模型、最小可用图 | “Let me walk through a follow-up question in an existing chat.” |
| 14–23 | 两跳、重放、故障边界 | “What if the chat server disappears halfway through the answer?” |
| 23–32 | 队列、连续批处理、过载 | “We’ve covered delivery. Now let’s look at how long it takes to get a GPU.” |
| 32–37 | 用户额度、等级、取消 | “I’ll separate how much a user can spend from who gets served next.” |
| 37–42 | 上下文、缓存与成本 | “What changes when this chat reaches fifty turns?” |
| 42–45 | 收尾、权衡、指标 | “Let me validate the design against our latency and recovery goals.” |

### 练到什么程度算够？

- **Mid-level**　能画出能用的问答和历史查询，讲清为什么从同步等全文改成流式，说明 GPU 池前排队的价值。
- **Senior**　尽快走完基础图。主动挑至少两条主线深入，例如「重连接回输出」和「GPU 调度与过载」。每条讲一个坏例子、一个修复和一个边界。还能指出长历史重复处理的成本。
- **Staff+**　再把公平和服务等级分开，拿容量与单价做决策，说明前缀复用和排队的取舍。对关键故障说清承诺的范围、调度资源和验证方法。

## 英文模拟面试 · 沿着同一个例子说

练习时先只读粗体问题，自己回答，再对照下面的英文。括号里的中文用于提醒下一句往哪里走。

**Interviewer · Design a conversational AI service. Where would you start?**

> I’d start with two user journeys. A user sends a text prompt and reads the answer as it’s generated. They can also reopen a saved chat and ask a follow-up question. Can we focus on those two and treat the model as an existing inference service?

（先定范围，避免一开始讲模型训练。）

**Interviewer · That works. What else would you clarify?**

> What should the first-token latency be for a typical prompt? Should the answer keep generating when the client disconnects? I’d also like to know the peak prompt rate, typical generation time, and whether we need different service levels.

（延迟、掉线、规模、等级。对方没数字时自己提出假设。）

**Interviewer · Assume 20,000 prompts per second at peak and six seconds per stream.**

> That gives me about 120,000 open streams in steady state. Polling every 300 milliseconds would add about 400,000 requests per second. I’d push the text as it becomes available and size the gateway for concurrent connections.

**Interviewer · How would the model understand “What if it rains?”**

> I’d load the relevant turns in order, including the speaker roles and the earlier travel constraints. The UI reads history through paginated endpoints. The inference request gets its own context budget, independent of how far the user has scrolled.

**Interviewer · Why introduce a run ID?**

> A reply can spend time in a queue, stream for a while, and then fail or get cancelled. A run ID lets us track that attempt from the start. Retrying the same submission returns the same run, while an explicit regeneration creates a new attempt.

**Interviewer · Why SSE? What about stopping the answer?**

> The browser sends one prompt and mostly listens after that. I’d return a run ID from the POST and let the browser open a GET event stream. Stop is a separate POST. That also gives us a clean way to reconnect without resubmitting the question.

**Interviewer · What happens during a rolling deploy?**

> I’d keep a short log of deltas per run. The new instance uses the client’s last event ID to replay missed entries and then follows new ones. The client discards duplicates. If the replay window has expired, I’d fetch the final message or show a recovery state until it’s ready.

**Interviewer · Does that cover a GPU failure too?**

> The log covers what the worker has already emitted. If that worker dies, I need a separate policy for unfinished computation. My baseline marks the run as interrupted and offers a retry. A stronger resume guarantee would require checkpointing or rebuilding the inference state.

**Interviewer · GPU capacity is limited. Why isn’t a queue enough?**

> A queue smooths a burst, but sustained overload makes the wait grow. I’d bound the queue and estimate wait time using queued work. Workers pull when they have room and adjust the active batch between decoding steps, so short answers can free capacity immediately.

**Interviewer · Why does batching help?**

> A small decode batch can spend much of its time reading weights from GPU memory. A larger batch lets more sequences share that work. I’d tune the batch against memory pressure and inter-token latency, since a higher aggregate throughput can still feel slow to one user.

**Interviewer · How would you protect light users?**

> I’d limit concurrent runs per user, reserve a token budget after assembling the prompt, and settle it against actual usage. I’d use weighted scheduling across plans and keep a minimum share for free traffic so it still makes progress during a long peak.

**Interviewer · What if every turn gets more expensive?**

> I’d reuse cached computation for the stable prefix and keep the latest turns verbatim. As we approach the context limit, I’d summarize older turns in batches. I’d check whether the assistant still recalls important constraints, like the user’s decision to travel by train.

**Interviewer · What would you watch after launch?**

> I’d break time to first token into queueing, prompt processing, and delivery. I’d also track inter-token latency, successful reconnects, rejection rates by tier, and cost per completed answer. That helps me see whether higher utilization is improving the experience.

## 进阶追问 · 有时间再展开

### 一份模型太大，为什么要用多张卡？

假设稠密模型有 700 亿参数（70B parameters），每个参数占 2 B，仅权重约 140 GB。假设每卡 80 GB，单卡装不下，两卡的理论总空间也还要留给 KV Cache、临时张量等。这只是判断需不需要切分的起点。

```mermaid
flowchart TD
  A["同一份模型如何分工作"] --> T["Tensor parallelism"]
  A --> P["Pipeline parallelism"]
  T --> T1["卡 1 算同层的一部分"]
  T --> T2["卡 2 算同层的另一部分"]
  T1 --> J["通信合并所需结果"]
  T2 --> J
  P --> P1["卡 1 处理前几层"]
  P1 --> P2["卡 2 接过中间结果处理后几层"]
```

Tensor parallelism（张量并行）像同一道计算题分列做，再交换结果。Pipeline parallelism（流水线并行）像装配线，每一站负责若干完整层。前者频繁通信，后者要控制流水线空闲（bubble）和阶段不均。机内可能用 NVLink，跨机可能用 InfiniBand 等高速互连，通信成本影响实际收益。再增加多份完整模型副本，主要目的是接更多独立请求。

### 推测解码（Speculative Decoding）为什么能快？

小模型先草拟几个候选 token，大模型一次并行验证多个位置。假设草拟 A、B、C、D，前两项通过、第三项被拒，就保留已接受的前缀，按目标分布修正第三项，后面的草稿需要重新处理。接受率高时一次验证推进多步，主要收益在 decode 时间和吞吐。草拟本身也要时间，接受率低时可能更慢。不能把它当成首字必定变快的保证。

### 一边流式传输，一边做审核怎么办？

输入先检查。输出若要在用户看见前审核，就先缓冲一小段，结合最近上下文检查，再放行。逐块检查有延迟，跨块内容需要上下文。先发后撤无法消除用户已经读到的内容。把审核时间放入 TTFT 和字间延迟预算，按风险确定策略。

### 还有哪些降本和扩展选项？

简单任务可以路由给较小模型，前提是质量评测满足该任务的要求。稳定公共问题可尝试有权限和版本边界的答案缓存。图像和音频会改变输入处理、带宽、实时交互和算力预算。跨聊天记忆需检索相关且可用的信息，与本轮对话摘要分开设计。

## 最后做一次故障演练

| 人为制造的情况 | 观察什么才算设计有效 |
|---|---|
| 收到第 41 段时替换转发实例 | 在窗口内完整显示 42、43、44，只有一份最终答复 |
| 写库完成后故意让 done 通知丢失 | 通过状态查询收尾，前端停止等待 |
| 同一请求超时重试两次 | 一个逻辑 Run，一次额度预留，一次结算 |
| 持续制造超过容量的压力 | 队列有界，拒绝或延后可观测，低等级仍有进展 |
| 生成途中并发点击两次停止 | Worker 确认停算后释放资源，余额只更新一次 |
| 第 1 轮说不能开车，第 51 轮问最终行程 | 对照摘要、模型输入及最终回答，确认约束仍被遵守 |

**收尾心法**　用用户能看到的结果检验每个组件。每画一个新框，都要能说出「拿走它，哪种故障会回来」。
