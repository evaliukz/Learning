# 04 ｜ 面试实战，设计一个流式客服推理服务

[学习地图](README.md) · [推理引擎](01-Inference-Engine.md) · [优化选型](02-Inference-Optimization.md) · [多 GPU 并行](03-Model-Parallelism.md)

> **题目**　Design a multi-tenant inference service for a customer support chatbot. Keep streaming responsive during traffic spikes and control GPU cost.
>
> 多家商户共用一个客服平台。午饭时流量翻倍，回复时快时慢。设计一套能边生成边返回、保护付费用户体验并控制成本的推理服务。

## 1　前 5 分钟，把模糊要求换成能验收的数字

一句开场就够了。**我负责从接收已组装的 Prompt 到最后一个 token 送达。检索资料和执行业务动作由上游负责，这里专注推理。** 再向面试官确认负载、体验和可用性。以下是本题假设。

| 项目 | 约定 | 它影响哪个设计 |
|---|---|---|
| 流量 | 平时 10 req/s，峰值 20 req/s，持续 20 分钟 | 属于持续高峰，仅靠队列扛不住 |
| 输入 | 平均 1,200 tokens，其中常见的模板为 1,000 tokens，还有少量长文 | Prefill、前缀复用和长短隔离 |
| 输出 | 平均 100 tokens，允许用户中途停止 | Decode 需求、显存回收与流式协议 |
| 体验 | 每 5 分钟按服务等级看 p95 TTFT ≤ 800 ms，p95 TPOT ≤ 60 ms | 队列限时、每轮 token 预算、长输入分块 |
| 可靠性 | 需要承受一整套副本离线。取消单独计数，服务端中断算失败 | 健康检查、备用容量、摘流和故障策略 |
| 质量 | 保持现有客服任务质量，关键业务答案有独立回归集 | 新模型、量化、语义缓存都需单独验证 |

先算数量级。峰值输入 `20 × 1,200 = 24,000 input tokens/s`，输出 `20 × 100 = 2,000 output tokens/s`。两类 token 的处理方式不同，不能直接相加再除以一个不明口径的 GPU 速度。按输入输出长度分桶，特别保留长请求进行峰值回放。

**为什么队列解决不了持续过载？** 若当前只能完成 15 req/s，每秒新来 20 个，持续 20 分钟而无限排队，忽略取消会积压 `(20 − 15) × 1,200 = 6,000` 个请求。聊天用户不会愿意等这么久。需要提前预热、控制准入或在授权范围内降级。

## 2　第 5～12 分钟，先把接口和主路径画对

### 最小接口

发起一次流式生成。租户与实际权限由鉴权上下文确定，客户端不能自行提高优先级。

```json
{
  "request_id": "r17",
  "model": "support-chat",
  "messages": [
    {"role": "system", "content": "按本店有效菜单回答。"},
    {"role": "user", "content": "大杯能换燕麦奶吗？"}
  ],
  "max_output_tokens": 128,
  "stream": true
}
```

示例接口为 `POST /generations`。消息里的 system 内容由可信的上游应用组装，用户只能提交自己的问题。服务端把别名固定为 `support-chat-v3`。下面只示意 SSE 中传递的数据，实际可一次发多个 token。

```text
event: delta
data: {"request_id":"r17","seq":1,"text":"可以，"}

event: delta
data: {"request_id":"r17","seq":2,"text":"需要加两元。"}

event: done
data: {"request_id":"r17","seq":3,"finish_reason":"stop"}
```

**停止生成**可以用 `POST /generations/r17/cancel`，校验调用者有权停止这条请求。重复取消应安全。流断开后是否保留短暂重连窗口要事先约定。窗口到期就释放资源。

### 白板图　把正常、取消和故障放在一条时间线上

```mermaid
sequenceDiagram
    participant U as 客户端
    participant R as 入口与路由
    participant S as 调度器
    participant W as 模型副本
    U->>R: 提交消息并请求流式返回
    R->>S: 已确认租户、版本与预算
    alt 队列超限或超过期限
        S-->>R: 无法接收
        R-->>U: 明确拒绝与重试建议
    else 可以接收
        S->>W: 分配序列与前缀信息
        W-->>R: 首个输出
        R-->>U: 推送首段
        loop 生成期间
            W-->>R: 文字增量
            R-->>U: 按序发送
        end
        alt 正常完成
            W-->>S: 释放序列和 KV 引用
            W-->>R: 生成结束
            R-->>U: 发送完成标记
        else 用户取消
            U->>R: 停止
            R->>S: 取消在途请求
            S->>W: 在安全边界停止并回收
        else 副本失效
            S-->>R: 标记整组不可用
            R-->>U: 标明流中断
        end
    end
```

**建议这样讲图。** 入口先定谁能用哪个版本。调度器为请求找工位并守住显存和等待时间两条线。第一个 token 到达时记录 TTFT，之后每段数据记录序号和时间。生成完成、取消和实例故障分别有明确的退出动作。

## 3　第 12～20 分钟，算出需要几套模型

先向面试官要一组**同一批流量回放的测量结果**。如果没有测量，先给公式和待验证的假设。本题给三个教学候选，均假定质量通过。表中每套能力是持续压测中满足相同延迟、错误率和达标比例要求的最大稳定到达率。

| 配置 | 每套卡数 | 每套可持续到达率 | 正常峰值至少几套 | 能失去一套时总卡数 | 建议 |
|---|---:|---:|---:|---:|---|
| A　单卡，固定批 | 1 | 2 req/s | 10 | 11 | 逻辑简单，长短混排时较贵 |
| B　单卡，持续批处理及前缀复用 | 1 | 4 req/s | 5 | 6 | **本题先选**。同样目标用卡少 |
| C　TP 两卡，持续批处理及前缀复用 | 2 | 6 req/s | 4 | 10 | 单套更快。若单卡不够放或达不到单请求目标，再重新比较 |

**以 B 为例。** `ceil(20 ÷ 4) = 5` 套能处理当前峰值。考虑失去一套，至少准备 6 套完整副本。6 套正常时有 24 req/s 的测量容量，失去 1 套后剩 20 req/s，已没有额外增长空间。若还要求故障后最多用到测量容量的 80%，则要 `ceil(20 ÷ (4 × 0.8)) + 1 = 8` 套。不要把自己加的余量误说成产品硬要求。

**复核一遍。** C 的每套能力最高，正常要 `ceil(20 ÷ 6) = 4` 套，再加一套，共 `5 × 2 = 10` 张卡。若实际卡型和单价不同，要再比每小时总成本。这里只按同类卡、同价比较。A 到 B 改了两项，表格足以选组合，不能单独归因。想知道缓存贡献要加测「只开持续批处理」。

**缓存突然变冷怎么办？** 假设 B 冷缓存时只能接 3 req/s，6 套合计 18 req/s，峰值已经接不住。若要求冷缓存下仍能丢一套，则要 `ceil(20 ÷ 3) + 1 = 8` 套。也可以把预热列为就绪条件，滚动换版时保留旧版本可用容量，并明确全冷启动期间的降级策略。

### 再用显存交叉核对

假设 B 的每套可供 KV 使用的空间是 16 GiB，每 token 128 KiB，暂不计共享。每条活跃请求按 4,096 个 token 预算，最多 32 条。若在峰值时每秒 4 条进入执行，平均在 Worker 驻留 5 秒，稳态平均活跃量约 `4 × 5 = 20` 条，这就是 **Little’s Law，L = λW** 的直觉。

平均 20 条低于预算 32 条，只说明数量级合理。若出现很多 8,192 token 的请求，每条要 1 GiB，只装得下 16 条。平均值掩盖了长度和驻留时间的波动，还要压测长文突发。计算 Worker 的并发时只用实际驻留时间，排队时间算在系统总在途量里。

## 4　第 20～30 分钟，用一条 Trace 定位延迟

看一条请求的分段耗时。为方便手算，以下阶段按顺序执行，单位为毫秒。

| 阶段 | 首次请求 | 同一前缀再次出现 | 优化解释 |
|---|---:|---:|---|
| 入站网络、鉴权、路由 | 50 | 50 | 路径相同 |
| Tokenization 分词 | 30 | 30 | 判断前缀仍需要 token |
| Queue wait 排队 | 420 | 160 | 持续补位缓解等待 |
| Prefill 读入 | 360 | 110 | 可复用部分前缀 |
| 首次采样与送达 | 40 | 40 | 送到客户端才停止首字计时 |
| **TTFT** | **900** | **390** | 总共减少 510 ms |

如果两次都输出 101 个 token，后续平均间隔都是 50 ms，第一次共 `900 + 100 × 50 = 5,900 ms`，第二次共 `390 + 100 × 50 = 5,390 ms`。**首字快了 510 ms，后面的打字速度没变。** 这是一条示例追踪，不能拿一条请求证明全站 p95 达标，也不要把不同阶段各自的 p95 相加当成总 p95。

| 再出现的症状 | 优先对照 | 采取行动 | 监控回退条件 |
|---|---|---|---|
| 输入没变，排队不断增长 | 到达量、队列年龄、活跃副本数 | 预热扩容、有界排队、租户限额 | 若超时仍升高，按服务等级减载 |
| 长文进入后所有人停顿 | Prefill 连续占用时间、ITL 尖峰 | 分块并保证 Decode 有预算 | 若长文被长期推迟，给它保底份额 |
| 首字很快，后半段越来越慢 | 按当前上下文长度分组对比 Decode 和带宽 | 限制无效历史、看 KV 压力与批次 | 质量回归不通过就恢复上下文策略 |
| 服务端稳定，客户端每秒跳一大段 | 服务端发送与客户端收到的时间差 | 排查代理缓冲、应用合并发送、慢客户端 | 调小缓冲时观察网络开销 |
| 命中变多，整体反而慢 | 命中副本排队时间与省下的 Prefill 时间 | 缓存亲和加上排队上限 | 按整体 TTFT 选路由 |

可观测性 Observability 要能把这些分段串起来。用 `request_id` 关联日志和追踪，按模型版本、服务等级、长度区间聚合指标。不要给指标的每条时间序列都加唯一请求 ID。默认记录长度与耗时就能回答很多问题，无需在常规日志里写入完整对话。


## 5　第 30～35 分钟，过载与故障怎么收尾

| 时间点 | 能保住什么 | 推荐处理 |
|---|---|---|
| 接单前已超配额 | 已在服务的流不被抢占 | 明确拒绝，给出合理重试建议。不要无限排队 |
| 接单后还没发首字就丢了 Worker | 客户端没看到部分文字 | 剩余期限充足时在健康副本有限重试，防止重试风暴 |
| 已发到第 37 段，客户端网络断开 | 若服务仍生成且有短暂事件缓冲，已发内容可以重放 | 凭同一条流及最后确认序号重放缺失增量，客户端按序号去重 |
| 已发到第 37 段，Worker 掉线，KV 丢失 | 只能保证已经保存的文字 | 结束旧流并告知中断，受支持时可用已确认内容重算，否则重新生成并明确区分两次尝试 |
| 客户端主动取消 | 已读文字可保留，后续计算可以停止 | 标记请求，移出队列或在安全边界停算，回收私有页并减少共享引用 |

**网络断了和算到一半的机器坏了，要分开答。** 前者可能只缺几条已经生成的消息，后者连下一步生成所需的状态都不在了。保存一段文本可以帮助恢复上下文，但不能保证采样结果逐字一样。

## 6　英文模拟面试，按一问一答练

**Interviewer** — How would you design a streaming inference service for multiple tenants?

**Candidate** — I’d clarify peak arrivals, the distribution of input and output lengths, and the latency targets for each service tier. For chat, I’d track both time to first token and gaps between tokens. My main capacity metric would be goodput, the number of successful requests per second that meet our targets.

**Interviewer** — Walk me through one request.

**Candidate** — The gateway checks tenant quotas, and the router pins a model revision. After tokenization, the scheduler admits the request if we have enough KV memory and time left in its deadline. A worker reuses any compatible prefix, processes the remaining prompt and streams the first token. It then decodes incrementally until completion or cancellation.

**Interviewer** — Why can’t we use round robin for every token?

**Candidate** — The worker already holds the attention state for this sequence. Moving it means copying that state or recomputing it. I’d balance new requests across healthy replicas and keep an active generation on its current worker group whenever possible.

**Interviewer** — Would a larger batch fix latency?

**Candidate** — It can improve aggregate throughput, but it can also increase queueing or slow each iteration. I’d use continuous batching so finished requests release their slots. I’d also chunk long prefills and watch high-percentile inter-token gaps.

**Interviewer** — How many GPUs would you start with?

**Candidate** — In our load test, one single-GPU replica sustained four requests per second at the target latency. At twenty requests per second, I need five serving replicas and one more to tolerate a replica failure. That assumes warm caches. I’d rerun the test with cold caches and long prompts before committing to six.

**Interviewer** — What if a model doesn’t fit on one device?

**Candidate** — I’d separate weight memory from KV memory first. If the weights are the issue, I’d evaluate a lower precision and test quality. If I still need several GPUs, I’d benchmark tensor parallelism over fast links or split layers into pipeline stages. I’d then scale out complete replicas for demand.

**Interviewer** — What happens if a worker dies halfway through a response?

**Candidate** — I’d stop routing traffic to that replica. For an active stream, I’d distinguish a transport failure from lost generation state. A replay buffer can recover missing events. If the KV state is gone and we can’t safely resume, I’d mark the response as interrupted and offer a fresh attempt.

## 7　自测，用五道题检查自己能不能迁移

先遮住答案区。每题说出**一个判断、一个理由、一个验证指标**。

1. A 首个 token 在 900 ms 到达，随后每 20 ms 一个。B 首个在 200 ms 到达，随后每 60 ms 一个。都生成 51 个 token。谁先开口，谁先说完？
2. 每 token 的 KV 为 128 KiB，可用 KV 空间 12 GiB。若每条预留 6,144 个 token，按这个简化模型最多接多少条？
3. 8 张卡要做 TP 4、PP 2。能独立接新流量的完整副本有几套？坏一张卡还能让多少完整副本继续工作？
4. 相同用户每次都问「余额是多少」，另一个场景是不同用户读相同的长菜单再问不同问题。分别选哪种缓存？
5. 模型压成 INT8 后权重少了一半，但是长文并发上不去。下一步看什么？

### 答案与推理

| 题 | 直接答案 | 一步说明 |
|---|---|---|
| 1 | B 先开口，A 先说完 | A 为 `900 + 50 × 20 = 1,900 ms`。B 为 `200 + 50 × 60 = 3,200 ms`。TTFT 和 E2E 的赢家可以不同 |
| 2 | 16 条 | 一条 `6,144 × 128 KiB = 768 MiB`，`12 × 1,024 ÷ 768 = 16`。实际还要留取整和增长余量 |
| 3 | 只有一套，损失任一卡后原配置可用完整副本为零 | `8 ÷ (4 × 2) = 1`。一条服务链越长，越要检查整组健康和备用容量 |
| 4 | 余额读取最新授权数据。公共菜单可复用允许共享的前缀 | 文字一样无法保证事实相同。后者问题不同，之前读菜单的工作却可以共用 |
| 5 | 先查 KV 占用、活跃长度和空闲页 | 只压权重不会自动压缩 KV。再根据 OOM、排队或带宽数据决定分页、准入还是 KV 量化 |

**最后 30 秒**　任何「快一点、便宜一点、多接几个人」的题，都可以先确认谁的体验重要、慢在哪一段、哪种资源用尽，再提出一个可回退的改动。最后给出你会看哪份数据来判断自己是否选对了。

[回到 20 分钟速记](README.md) · [重看推理路径](01-Inference-Engine.md) · [重看优化选型](02-Inference-Optimization.md) · [重看多卡切法](03-Model-Parallelism.md)
