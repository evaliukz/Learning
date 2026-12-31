# 06 ｜ 实时语音助手 Real-Time Voice Assistant · 听得懂停顿，也能被打断

[六题导航](01-Cross-Conversation-Memory.md) · [对照 · 代码助手如何丢弃迟到的结果](05-AI-Code-Assistant.md)

> **打电话改预约，你说“改成周五……下午三点”。助手刚开口，你又说“等等，改周六”。**  
> 好的助手要听得出你还没说完，听到“等等”能停住，最后只执行确认过的安排。这道题同时考延迟、状态和取消。

## 1 ｜ 先选语音架构

先定目标。高峰两万路同时在线。从**用户说完最后一个音**到**耳机播放助手的第一段声音**，目标是 95% 的请求在一秒内完成这段等待（P95 ≤ 1 秒）。允许通话中查工具、纠正、打断和恢复。按授权决定录音和转写是否落盘。真实测试要覆盖口音、噪声、回声和丢包。

| 维度 | Cascaded Pipeline 分段流水线 | Speech-to-Speech 端到端语音 | 选择理由 |
|---|---|---|---|
| 实现 | ASR 听写，LLM 理解和组织回答，TTS 发声 | 同一模型直接接收和生成语音 | 首版要改预约，推荐分段式 |
| 延迟与语气 | 多个服务交接，靠重叠工作节省时间 | 可能保留更多语调信息，减少交接 | 闲聊优先自然度时可对照实测 |
| 工具与审核 | 可检查文字、日期和工具参数 | 取决于模型是否暴露可检查的中间事件 | 有外部动作时优先控制清晰的方案 |
| 排错与隐私 | 能分别查听错、理解错、发声错，按环节设置留存 | 中间状态不一定可见 | 高要求场景偏向分段 |
| 运维与成本 | 组件多，可分别扩缩容和替换 | 接口可能简单，但单一供应方依赖较重 | 以每分钟成功对话成本比较 |

端到端方案仍需要会话管理、工具授权、打断、监控和隐私控制。模型能同时听说，并不能替代这些系统职责。

## 2 ｜ 推荐总图 · 两个方向同时打开

就像两个人打电话，你说话时耳朵还在听。**Full Duplex 全双工**意味着上行麦克风和下行扬声器能同时工作。助手正在播音时，要照常接收用户声音。

```mermaid
flowchart TD
    A["客户端采音与回声消除"] --> B["区域媒体边缘"]
    B --> C["流式 ASR 产生暂定文字"]
    C --> D["会话编排器与轮次状态"]
    E["当前会话与授权设置"] --> D
    D --> F{"需要工具吗？"}
    F -->|需要| G["核实参数和授权并调用"]
    F -->|不用| H["语言模型组织回答"]
    G --> H
    H --> I["审核稳定短句"]
    I --> J["流式 TTS 合成"]
    J --> K["经媒体边缘发回并播放"]
    B -.-> L["检测用户打断"]
    L -.-> D
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

| 组件 | 自己负责什么 | 出问题时看什么 |
|---|---|---|
| Client 客户端 | 唤醒词或点击接通、采音、扬声器、回声消除 | 有没有把自己的声音传回去 |
| Media Edge 区域媒体边缘 | 验证连接、收发分包、缓冲抖动、按需抑噪 | 网络往返、丢包、播放断续 |
| Streaming ASR 自动语音识别 | 输出暂定文字、时间戳、置信度和定稿 | 是否漏掉“别”“不”等关键字 |
| Session Orchestrator 会话编排器 | 维护轮次、决定谁说话、调工具、发取消信号 | 回答是否串轮，工具是否重复执行 |
| LLM 与审核 | 选择下一步，用工具事实写出短句，在合成前检查内容 | 是否虚构成功结果，首句是否稳定 |
| Streaming TTS 文字转语音 | 尽早把完整意群变成可播放音频 | 第一声慢，还是后续一直断音 |

**传输怎么选。** 网页和 App 常用 WebRTC。音频对迟到特别敏感，较晚补回的旧声音可能已经没有播放价值。Jitter Buffer 抖动缓冲先攒少量包，抵消到达时间忽快忽慢的影响，代价是增加一点等待。电话网关可能用 SIP 接入 PSTN，传统窄带通话可能只有 8 kHz，识别要用对应音质的样本评测。控制事件可另走可靠通道，不能让资源下载阻塞实时音频。

## 3 ｜ 三个判断别混 · 有人说话、说完了、想打断

| 名字 | 要判断的事 | 生活直觉 | 判错会怎样 |
|---|---|---|---|
| VAD，Voice Activity Detection | 当前有没有人声 | 听到“嗯”也算人声 | 噪声触发无意义识别，轻声可能被漏掉 |
| Endpointing 端点检测 | 用户这一轮说完了吗 | “改到周五……下午”中间的停顿不一定代表结束 | 太早会抢话，太迟会冷场 |
| Barge-in 打断 | 助手说话时，用户是否要接过话头 | “嗯嗯”可能是附和，“等等”可能是纠正 | 误打断会频繁停播，漏打断则一直抢话 |

**推荐策略。** 客户端先做 Acoustic Echo Cancellation，利用正在播放的音频作为参考，尽量去掉扬声器漏回麦克风的部分。VAD 提供声音信号，再结合停顿时长、语句是否完整和 ASR 置信度判断。说到“改到……”可以多等一点。明确说“取消”可以更早停止。没有一个固定阈值能覆盖所有口音和语速。

```mermaid
stateDiagram-v2
    [*] --> Listening
    Listening --> Endpointing: 出现停顿
    Endpointing --> Listening: 用户接着说
    Endpointing --> Thinking: 信息足够且收尾
    Thinking --> Speaking: 首个安全短句可播
    Thinking --> Interrupted: 用户追加更正
    Speaking --> Interrupted: 确认打断
    Speaking --> Listening: 回答结束
    Interrupted --> Listening: 旧轮失效并接住新话
    Thinking --> Recovering: 工具或识别失败
    Speaking --> Recovering: 合成或网络异常
    Recovering --> Listening: 改用澄清或文字
    Listening --> [*]: 挂断
```

状态名描述**当前正在主导的工作**。处于 Speaking 时，监听仍然打开。使用会话黏性路由 Sticky Routing 或专属 Session Worker，让同一通话的事件在同一个地方有序处理。故障切换时用新的会话代次拒绝旧进程写回。

### 模型能提前做什么

```mermaid
flowchart TD
    A["音频帧与时间戳"] --> B["Partial 暂定转写"]
    B --> C["提取日期、意图和置信度"]
    C --> D{"推测错了能安全丢掉吗？"}
    D -->|能| E["获准的只读预取或试生成"]
    D -->|不能| F["等待定稿和必要确认"]
    E --> G{"Final 与推测相符？"}
    G -->|否| H["丢弃旧结果并按定稿重算"]
    G -->|是| I["复用仍有效的准备工作"]
    F --> J["核对关键字段与动作权限"]
    H --> J
    I --> J
    J --> K["执行已确认动作或生成答复"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class D,G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

听到“周五”就可以在权限允许时预取周五空位，用户说完“周五不行，周六吧”，就放弃周五的试算。真正改预约有副作用，需要确定日期、时区、时间和授权。语义缓存可以记住“查询空位”这个意图，具体空位要查新数据，不能复用其他人的预约结果。

## 4 ｜ 一次打断，四处要同步处理

下面让用户在第 7 轮听到“周五下午……”时说“等等，改周六”。每个音频包带 `session_id、turn_id、chunk_seq`。轮次编号管新旧，包序号管同一轮内的先后。

```mermaid
sequenceDiagram
    participant U as 用户端
    participant O as 编排器
    participant L as 语言模型
    participant T as 语音合成
    participant A as 预约服务
    T-->>U: 第 7 轮正在播放
    U->>U: 确认用户打断，停播并清缓冲
    U->>O: 作废第 7 轮，继续上传新声音
    O->>T: 取消旧语音流
    O->>L: 停止旧回答的解码
    T-->>U: 迟到的第 7 轮音频
    U->>U: 按轮次丢弃
    O->>A: 查询已提交操作的真实状态
    A-->>O: 返回预约状态
    O-->>U: 第 8 轮确认新的日期和时间
```

| 哪个地方要停 | 正确动作 | 不做的结果 |
|---|---|---|
| 客户端与媒体边缘 | 停播、清未播放的旧包、拦截迟到包 | 服务器停了，耳机还在说 |
| TTS 与 LLM | 传递取消信号，释放相关队列和计算资源 | 用户听不见了，显卡仍在工作 |
| 对话历史 | 标记中断，记录已确认播放到的位置 | 下一轮误以为用户听到了整段说明 |
| 工具调用 | 未提交可撤销等待，已发出则按操作编号查状态 | 重试可能订两次，或谎称已撤销 |

**取消回答不等于撤销预约。** 若写请求已提交但响应超时，用同一业务操作的幂等键查询或重试。确定周五预约已成功后，周六的改约属于新的业务操作，按最新明确意图处理。别把上一次的成功默默当作失败，也别在还没查到结果时播“已经改好了”。

![说嗯哼或麦克风收到助手回声时，助手频繁停播的场景题](images/voice-question.png)

**解法**　先消回声，再使用持续人声和意图判断。例如用约 250 ms 的持续人声作为初始实验值，结合短促的明确停止词做快速通道。只换更大的识别模型、调低文字生成温度或提高输出码率，都没有直接解决误触发。评测同时看误打断和漏打断。

## 5 ｜ 一秒延迟预算 · 从用户停嘴开始计时

![端点、识别收尾、工具、首 token、首段音频和播放六段共 950 毫秒](images/voice-budget.png)

| 阶段 | 本次假设 | 到这里累计 | 常见提速动作 |
|---|---|---|---|
| Endpointing 判断说完 | 200 ms | 200 ms | 结合语义停顿，减少错误抢话 |
| ASR Finalization 识别收尾 | 100 ms | 300 ms | 用户说话时已持续转写 |
| 编排和工具剩余等待 | 50 ms | 350 ms | 安全的只读预取，工具有截止时间 |
| LLM 首个 token | 300 ms | 650 ms | 预热、精简上下文、减少排队 |
| TTS 首段音频 | 150 ms | 800 ms | 稳定意群就开工，无须等整段 |
| 网络与播放 | 150 ms | **950 ms** | 就近媒体节点和适量抖动缓冲 |

**这张表还藏了一个假设。** 模型的第一个 token 可能只有“好”，TTS 要等足够完整的词组才能自然发音。表里假设攒出稳定短句和审核的额外等待已经重叠或算入阶段内。若另外串行花 120 ms，实际就成了 1,070 ms，超过一秒。各项预算只用于设计，最终从客户端回放事件验证端到端 P95。

```mermaid
gantt
    title 用户话音结束后的示例，横轴为秒
    dateFormat x
    axisFormat %S.%L
    section 接话
    端点等待 :a, 0, 200ms
    识别收尾 :b, after a, 100ms
    编排 :c, after b, 50ms
    section 回复
    等待初始文字 :d, after c, 300ms
    首块合成 :e, after d, 150ms
    继续生成后文 :g, after d, 400ms
    网络与播放 :f, after e, 150ms
    第一声 :milestone, after f, 0ms
```

拿到稳定前半句，TTS 就能开始合成，同时语言模型继续写后半句。若工具需要两秒，确实在查时可先说“我正在查空位”，这句也要能打断。分别记录**第一声时间**和**第一个有用答案的时间**，避免用填充语掩盖响应变慢。

## 6 ｜ 容量估算 · 两万通电话，不等于两万人同时说话

像一家客服中心，有人正在听、有人正在想、有人在说。每通都占一条连接，真正需要听写和合成的只有各自活跃的那部分。以下吞吐全是练习假设。

| 资源池 | 工作单位与推导 | 规划下限 |
|---|---|---|
| Media Edge | 峰值会话数 | 20,000 条活跃连接及中断检测 |
| ASR | 每 8 秒说 1.5 秒，占 18.75%。20,000 × 18.75% = 3,750 | 每卡 100 路，向上取整 38 卡 |
| 编排器 | 每路每分钟 2.5 个答复 | 50,000 次答复/分钟，约 833 次/秒，另计音频事件 |
| LLM | 50,000 × 60 输出 token/次 | 300 万 token/分钟，即 5 万输出 token/秒，输入另算 |
| TTS | 假设助手也有 18.75% 时间在说话，约 3,750 路 | 每进程 200 路，至少 19 个，再留余量 |

38 和 19 都是向上取整的**容量起点**。如果所有会话不管有没有人声都持续占 ASR 实例，则要按完整 20,000 路重算。若某时段助手讲话占比从 18.75% 升至 30%，需要 `20,000 × 0.30 ÷ 200 = 30` 个 TTS 进程。不要把所有池一起按相同比例扩容。

### 单位换算 · 录音存储与实时传输分两笔账

| 项目 | 计算 |
|---|---|
| 每天通话数 | 峰值 20,000，平均利用率 50%，平均在线 10,000。每通 4 分钟，`10,000 × 1,440 ÷ 4 = 360 万通/天` |
| 每通归档录音 | 假设双向各按 24 kbps 存，`48,000 bit/s × 240 s ÷ 8 = 1,440,000 B`，即 1.44 MB |
| 原音留存 | 只有 10% 获准留存，36 万通 × 1.44 MB = 518.4 GB/天 |
| 转写体积 | 假设每通 12 段文字、每段 200 B，全部产生约 8.64 GB/天。若只留 10%，约 0.864 GB/天 |
| 峰值传输 | 直播上行 24 kbps、下行 32 kbps。`20,000 × 56 kbps = 1.12 Gbps`，预留 35% 约 1.512 Gbps |

这里的直播下行比归档码率高。录音格式、网络格式和允许保存的比例可以各自配置。十进制单位里，大写 B 表示字节，小写 b 表示比特，差 8 倍。

## 7 ｜ 隐私、恢复和验收

```mermaid
flowchart TD
    A["会话与区域策略"] --> B["内存保留当前轮次与短缓冲"]
    A --> C{"允许录音留存？"}
    C -->|否| D["处理后清理临时音频"]
    C -->|是| E["按区域加密保存并设到期时间"]
    A --> F{"允许保存文字？"}
    F -->|是| G["去敏转写并记录来源关系"]
    F -->|否| H["只保留必要运行指标"]
    E --> I["按会话追踪删除和到期清理"]
    G --> I
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C,F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class B,D,H,I outcome
```

内存热状态包含最近对话、工具调用号、已播进度和中断标记。持久库保存必要的授权与用户设置。长期原音和文字分开授权。模型路由器根据地区、语言、许可和延迟选择可用实例。监控只记录必要的时序、错误和汇总指标，避免原音随日志四处复制。

| 故障 | 优先动作 | 复盘指标 |
|---|---|---|
| 网络丢包或抖动 | 适当调整缓冲，短时丢包隐藏，保持会话 | 丢包率、断音率、额外等待 |
| ASR 不确定“三点”还是“四点” | 确认关键字段，允许改用文字 | 按口音和噪声分组的词错误率 WER、时间识别正确率 |
| 工具超时 | 用操作号查状态，告诉用户仍在核实 | 未知结果、重复动作、有效答复时延 |
| TTS 失败 | 试备用音色，失败就显示文字确认 | 首音 P95、无声时长、切换成功率 |
| 区域或实例故障 | 在许可范围内重连，恢复必要状态和已播位置 | 重复播报、掉线、恢复用时 |
| 高峰排队 | 保留预热池、限制队列长度、优先现有会话 | 最老任务等待、超时率、已取消仍计费的计算量 |

> **速记 · 边听边做，稳了再说，插话就停，动作查账。** 连接按总会话数，识别按谁在说，语言模型按 token，合成按同时播放量。体验从用户停嘴计到耳机出声。

## 8 ｜ English mock interview · Real-time voice

**Interviewer** — What would you optimize first?  
**Candidate** — I’d measure from the end of the user’s speech to the first audible response on the client. I’d target under one second at p95 and track time to a useful answer separately.

**Interviewer** — How would you avoid cutting users off?  
**Candidate** — I’d combine silence with transcript cues to detect an unfinished sentence. During playback, echo cancellation and sustained speech detection help distinguish an interruption from a brief acknowledgment.

**Interviewer** — What happens when the user changes the booking mid-reply?  
**Candidate** — I’d stop playback, invalidate the old turn, and cancel synthesis and decoding. If a booking request was already submitted, I’d check its status before attempting any new action.

**Interviewer** — How do you scale the system?  
**Candidate** — Media capacity follows concurrent calls. I’d size recognition by active speakers, generation by tokens per second, and synthesis by simultaneous replies. Each pool has its own queue and warm capacity.
