# 05 ｜ AI 代码助手 Code Assistant · 让建议赶上光标

[六题导航](01-Cross-Conversation-Memory.md) · [下一篇 · 实时语音助手](06-Real-Time-Voice-Assistant.md)

> **用户写到一半，编辑器用浅色显示建议，按 Tab 才接受。最好的补全可能只是一行。** 一条完全正确的建议，如果等你写完下一行才出现，也会打断思路。

![编辑器中的 TypeScript 补全，浅色区域是模型建议，Tab 表示接受](images/editor.png)

图上方有 `fetchUser`、`setUser` 和 `setLoading`。看到这些，才容易补出“发起请求，写入用户资料，最后关闭加载状态”。如果只给模型看一个左括号，它无法知道这里采用哪套命名和状态管理方式。这就是 **Context-aware Completion 上下文感知补全**。

## 1 ｜ 把“写代码”拆成不同的体验

| 模式 | 用户希望什么 | 优势 | 代价与选择 |
|---|---|---|---|
| 本地语法与符号补全 | 列出可用方法、变量名 | 快、可查类型、无需外发 | 难理解自然语言意图。保留为低成本基础能力 |
| Inline Completion 行内补全 | 一小段及时的灰字 | 直接节省键入 | 过期极快。**主设计路径**，短输出、可取消 |
| 多行生成、注释转代码 | 由函数签名或描述生成函数体 | 可处理较完整任务 | 占用更长时间，用户主动触发，单独排队 |
| 解释、文档和重构 | 解释选区或给出可审阅修改 | 需要更多上下文，可流式展示 | 使用较强的指令模型，提供 Diff，由开发者确认 |

![代码助手的编辑器与模型示意](images/code-assistant.png)

第一版优先保证行内补全。假设从**最后一次按键到第一段可用建议**的 P95 低于 300 ms，并约定服务可用性目标 99.9%。支持 Python、TypeScript、Java、Go 等语言，企业可限制代码出域和持久化。解释长函数的完成时间另算，不能占满短补全队列。

## 2 ｜ 推荐系统 · 让推理和反馈走两条路

```mermaid
flowchart TD
    A["IDE 监听输入与光标位置"] --> B["防抖、筛选代码和检查发送策略"]
    B --> C["网关认证与区域路由"]
    C --> D["组合上下文并按需查仓库"]
    D --> E{"安全范围内命中缓存？"}
    E -->|命中| F["复用候选"]
    E -->|未命中| G["区域 GPU 生成"]
    H["已预热的模型版本"] -.-> G
    F --> I["安全检查并流式返回"]
    G --> I
    I --> J{"仍匹配当前编辑状态？"}
    J -->|是| K["显示灰字，等待接受"]
    J -->|否| L["丢弃并取消残余工作"]
    K -.-> M["反馈异步入队"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class E,J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class L outcome
```

像一个在旁边递工具的搭档。你正在拧螺丝时，他赶紧递螺丝刀。你已经换成锯木头，旧建议就该收回。至于统计今天用了几次螺丝刀，等忙完再做。

### 300 ms 花在哪里

| 阶段 | 一种预算 | 先优化什么 |
|---|---|---|
| Debounce 防抖 | 80 ms | 每次按键重置计时器，连打时减少发请求 |
| 本地取上下文 | 15 ms | 只读当前函数、符号与必要片段 |
| 往返网络与网关 | 40 ms | 保持连接，选获准且距离近的区域 |
| 组装、权限和缓存 | 20 ms | 可选检索设截止时间 |
| 排队和模型读入至首个输出 | 90 ms | 保留预热容量，限制批处理等待 |
| 首段检查与绘制 | 25 ms | 不让界面线程等待下游数据库 |
| 合计 | **270 ms** | 离 300 ms 还剩 30 ms |

**看清计时起点。** TTFT（Time to First Token）可能从请求到达服务器开始计，用户早就在等了。若把防抖从 80 ms 调成 180 ms，其他不变就变成 370 ms。150–200 ms 的防抖可以减少无效请求，但要同时核对用户体验目标。SSE 让用户提前看到部分结果，它不会自动缩短模型读入提示所花的时间。

**两百万开发者、三个区域、目标 200 ms 怎么办。** 先问是否包含防抖。若从按键开始计，试一组更紧的预算，例如 `40 + 10 + 30 + 15 + 70 + 15 = 180 ms`。短补全优先本地上下文和区域内的轻量模型。跨库检索一旦赶不上就跳过。企业禁止出域时保留本地语法建议。用高峰压测确认每个地区能达标，别把区域数量当作速度保证。

## 3 ｜ 模型要看到什么 · 让输入少而有用

| 上下文来源 | 好处 | 代价与推荐规则 |
|---|---|---|
| 当前函数和光标前后 | 直接给出变量名和返回类型 | 必选。截断时保留函数签名、缩进和下方结构 |
| 导入项、类型定义、打开的标签页 | 让调用符合项目里的真实接口 | 选相关片段，打开了不代表就有用 |
| 词法检索 Jaccard / BM25 | 精确符号和错误码匹配快 | 同义功能不易找到，可先作为本地筛选 |
| 仓库向量检索 | 找到名字不同、功能相似的函数 | 增加检索时间与权限复杂度，按需启动 |
| 整个仓库都发给模型 | 看似最全面 | 成本与泄露面过大，容易淹没有效内容，不推荐 |

**Jaccard 手算。** 当前片段里的关键字集合是 `{user, fetch, loading}`，打开的文件里有 `{user, fetch, client}`。共同的两个，合起来四个，相似度为 `2/4 = 0.5`。它可以先剔除无关文件，但不懂两个不同名字是否做相同工作。

```mermaid
flowchart TD
    A["当前文件与光标"] --> B["保留前缀、后缀与类型"]
    A --> C["导入项和相关标签页"]
    C --> D["按符号和词法相关性筛选"]
    E["同仓库、同权限的索引"] --> F{"值得多花检索时间？"}
    F -->|是| G["补充少量近邻实现"]
    F -->|否| H["使用已有本地信息"]
    B --> I["去重、脱敏并按 token 预算裁剪"]
    D --> I
    G --> I
    H --> I
    I --> J["发送有版本的补全请求"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J outcome
```

例如可用窗口 4,096 token，输出留 256，模板和格式留 340，当前函数及前后文占 2,000，导入和类型占 600。还剩 `4,096 − 256 − 340 − 2,000 − 600 = 900` 给仓库片段。每段 300 就能放 3 段。支持 Fill-in-the-Middle 的模型能同时看光标前后，避免把已有的后半段再写一遍。

**隐私底线。** 插件先按组织规则排除密钥、配置和禁止外发的路径。服务器验证身份、仓库与分支权限后再检索。传输加密，允许持久化的内容也要受控。零保留模式下避开长期提示、源代码日志和持久补全缓存。输出按产品要求做安全和许可检查，任何代码修改都由用户决定是否应用。

## 4 ｜ API、缓存与过期响应

| API | 关键参数 | 返回与语义 |
|---|---|---|
| `POST /getCompletion` | session_id、文档版本、光标、语言、允许发送的片段 | 返回 completion_id 和流式建议 |
| `POST /submitFeedback` | event_id、completion_id、action、session_id | 快速接收并异步处理，IDE 不等待分析库落盘 |
| `POST /explainCode` | code_block、language、session_id | 流式自然语言解释，可单独排队 |
| `GET /getStatus` | 区域或服务标识 | 后台探活，利用近期结果，不为每次按键多做一次往返 |

HTTP POST 可以返回 `text/event-stream`，客户端用支持流式读取的 HTTP 请求消费 SSE 格式。若需要同一连接双向发送控制事件，也可用 WebSocket。SSE 是服务端往客户端发事件，取消可以中断请求，服务端仍要把信号继续传给推理实例。

```mermaid
sequenceDiagram
    participant U as 开发者
    participant I as IDE 插件
    participant O as 编排服务
    participant G as GPU 服务
    U->>I: 输入 fetch
    I->>O: 请求 A，版本 17
    O->>G: 开始 A
    U->>I: 又输入 User
    I->>O: 取消 A，请求 B，版本 18
    O->>G: 撤销 A 并安排 B
    G-->>O: 迟到的 A 结果
    O-->>I: A 的在途片段
    I->>I: 版本不符，丢弃
    G-->>O: B 的首段
    O-->>I: B 的首段
    I-->>U: 光标和版本都匹配才显示
```

**为什么需要两道保护。** 取消是为了省计算，版本检查是为了防止显示错内容。请求已经在路上，服务端取消也收不回之前发出的数据。客户端同时检查文件、版本、光标和当前请求编号。点击接受前再确认一次。

| 存储 | 关键字段与策略 | 失败时怎么办 |
|---|---|---|
| Completion Cache，Redis | 租户、授权范围、仓库版本、语言、模型版本和完整输入摘要组成键，短 TTL | 掉线时按容量回源，禁止跨租户拿相似代码顶上 |
| Session Store 临时状态 | 当前请求号、会话限流、取消标记 | 可按新编辑状态重新请求 |
| Vector Index | 仓库、分支、提交版本、路径与片段特征 | 超时则只用本地上下文 |
| Model Registry + Blob | 模型版本、量化方式、权重路径与发布状态 | 预热后灰度，出错切回旧版 |
| Telemetry 列式分析库 | 建议编号、动作、时间、模型、语言与耗时 | 队列缓冲、重放与事件去重 |

**两种 Cache 不要混。** 结果缓存命中可以跳过整次生成。KV Cache 保存注意力计算的中间状态，主要减少同一生成过程中的重复工作。Redis 可分片分担键空间，单个热点键还需要请求合并或安全的本地复用。边缘节点可加速插件和静态资源，私有补全不进公共 CDN。

## 5 ｜ 反馈为什么必须离开实时路径

```mermaid
flowchart TD
    A["建议已显示"] --> B["记录接受、拒绝或修改"]
    B --> C["异步发送最小化反馈"]
    C --> D["消息队列与可重放事件"]
    D --> E["按事件编号去重并写列式库"]
    E --> F["按模型、语言和区域聚合"]
    F --> G["质量仪表板和告警"]
    F --> H["获准样本的离线评估与适配"]
    H --> I{"回归测试通过？"}
    I -->|否| J["保留原版本"]
    I -->|是| K["登记新模型并小流量上线"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class I check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class G,J,K outcome
```

插件侧 Fire-and-forget 表示用户继续打字。服务端仍可以做可靠接收和按事件编号去重。把“没显示就被取消”“显示后被拒绝”“被接受但大改”分开。否则网络变慢会被误判为模型变差。

![推理服务临时失败时如何选择行内补全的降级方案](images/code-latency.png)

**选 C。** 过了时限就不显示建议，保留本地编辑体验并记录故障。延迟交付一条针对旧光标的建议毫无帮助。用户主动提交的长任务可以单独提供重试。

![异步提交接受或拒绝反馈的目的](images/code-feedback.png)

**选 B。** 保护 IDE 和推理路径。反馈仍然重要，只是可以晚一点完成聚合。

## 6 ｜ 容量练习 · 先把人、请求和秒分开

500 万日活开发者，每人每天编码 4 小时，每小时 50 次有效请求。共 `5,000,000 × 4 × 50 = 10 亿次/天`。除以 86,400，日均约 11,574 RPS。RPS 是每秒请求量。

![极端压力场景下的七十九台应用服务器示意](images/code-fleet.png)

**79 台来自额外假设。** 如果所有人同一秒各发一次，瞬时达到 500 万 RPS。若所有人仅同时在线、仍按每小时 50 次均匀发出，得到 `500 万 × 50 ÷ 3,600 ≈ 69,444 RPS`。两个数量级完全不同。

| 负载假设 | 请求/秒 | 应用实例，每台 64,000 RPS | GPU 推理实例，每台 200 RPS |
|---|---|---|---|
| 日均 | 11,574 | 1 | 58 |
| 举例按日均五倍规划 | 57,870 | 1 | 290 |
| 五百万人同时工作，小时内均匀 | 69,444 | 2 | 348 |
| 极端同一秒各发一次 | 5,000,000 | 79 | 25,000 |

表中均向上取整，先假设无缓存、吞吐已在目标延迟下实测。实际要按五个区域的分时峰值、容灾和可用性分别配置。表里算出 1 台是吞吐下限，单实例仍有故障风险。若五倍峰值时命中 20%，GPU 回源约 `57,870 × 0.8 ÷ 200`，向上取整 232 台，应用入口仍接全部请求。

![进出带宽读图练习，示意图的进出方向和单位需要按正文核算](images/code-bandwidth.png)

**读图纠错。** 假设请求 3 KB、回答 1 KB，以服务端为视角，500 万 RPS 对应**入站 15 GB/s，出站 5 GB/s**，合计 20 GB/s，等于 160 Gbps。图中的方向与单位标注混用，以这里的字节数为准。日均场景则分别约 34.7 MB/s 和 11.6 MB/s。若每次另产生 4 KB 遥测，10 亿次为 4 TB/天，30 天约 120 TB，压缩、抽样和保留策略另算。

## 7 ｜ 值班情景 · 某区域 P99 涨到 800 ms

公司有 5 万开发者、三个区域。一个区域高峰 GPU 过载，结果缓存命中跌到 15%，P99 达 800 ms。先按区域、语言、模型版本查请求数和分段延迟，确认是流量激增、缓存失效、模型变慢，还是长任务抢占了短请求。

| 优先级 | 操作 | 得到什么 | 损失及验证 |
|---|---|---|---|
| 立刻 | 取消旧请求，给队列设上限，优先行内补全 | 快速减少无效计算 | 建议覆盖率可能下降，观察取消后仍消耗的 GPU 时间 |
| 立刻 | 分离解释与补全，必要时降为短上下文或小模型 | 缩短排队与首段时间 | 检查接受率、编辑量和功能正确性 |
| 立刻 | 合规范围内把增量流量转到有余量的邻区 | 缓解单区压力 | 网络更远，先查区域限制和邻区剩余容量 |
| 排查 | 比较键版本、缓存淘汰、TTL 和发布记录 | 识别是否发生批量冷启动 | 盲目延长 TTL 会引入旧建议 |
| 长期 | 高峰前预热，按队列年龄扩容，调连续批处理或 INT8 量化 | 降低长期每次成本 | 大批量可能拖慢首字，量化须复测质量 |

举例，命中率从 40% 降至 15%，总流量不变，回源比例从 60% 变成 85%，GPU 请求相对增加 `85/60 − 1 ≈ 41.7%`。把命中率突降、队列最老请求年龄和剩余容量设为先行告警，配合端到端 P95、P99 与无建议比例。不要等到所有人都在抱怨才开始扩容。

**验收别只看 Tab。** 假设 1,000 次触发只有 600 次真正展示，180 次接受，展示后接受率为 30%，全部触发中的接受比例为 18%。再看接受后编辑距离、测试通过、缺陷、评审等待、任务完成时间和部署频率。建议增加但评审堆积，团队未必更快。

> **速记 · 少发请求，精选上下文，近处推理，旧包作废，反馈异步。** 行内请求最值钱的是当前这一刻，过期就放弃。

## 8 ｜ English mock interview · Inline code completion

**Interviewer** — What does the 300-millisecond target include?  
**Candidate** — I’d measure from the last keystroke to the first useful suggestion in the editor. That includes debounce time, network latency, queueing, and rendering.

**Interviewer** — How do you decide what code to send?  
**Candidate** — I’d prioritize the surrounding function, imports, and types. I’d retrieve a few authorized repository snippets only if they fit the token and latency budgets.

**Interviewer** — What if the user keeps typing?  
**Candidate** — I’d cancel the previous request to save compute. The editor also checks the document version and cursor position before displaying any late chunks.

**Interviewer** — How would you respond to a regional overload?  
**Candidate** — I’d isolate interactive traffic, shed stale work, and shift allowed requests to warm capacity. I’d trace cache misses and queue age, then check whether useful suggestions recover without increasing review effort.
