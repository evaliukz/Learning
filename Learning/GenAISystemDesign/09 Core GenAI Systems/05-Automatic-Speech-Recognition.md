# 05 ｜ 自动语音识别 ASR · 从一段录音到不反复跳动的字幕

[总览与复习](00-Problem-Solving.md) · [下一篇 · 文生视频](06-Text-to-Video.md)

> **ASR，Automatic Speech Recognition，就是听写。** 下载录音做会议稿，可以听完整段再落笔。直播字幕要求边听边写，听到后半句才发现前半句的词选错了，还得知道哪些字允许改。

![自我介绍录音与对应转写文本](images/asr-example.png)

先确认用户要哪一种交付。**Transcription** 保留原语言，**Translation** 把意思转成另一种语言，**Diarization** 标出谁在什么时候说话，**Summarization** 提炼结论。会议逐字稿要保留“不要发布”里的“不”，即使摘要模型觉得删掉后更顺口。

## 1 ｜ 先选模型和交付方式

| 方案 | 工作直觉 | 优点 | 局限与推荐 |
|---|---|---|---|
| CTC | 每个时间位置给出符号或空白，再折叠重复、去除空白 | 解码快，配流式编码器可在线识别 | 直接建模输出词之间关系的能力较弱，低延迟基线 |
| RNN-T / Transducer | 一边听新声音，一边参考已写文字决定出字或继续等 | 适合持续流式、低延迟 | 训练和在线状态管理较复杂。严格实时优先评估 |
| Whisper 式 Encoder–Decoder | 先听一个窗口，再结合已有文字写下一词 | 便于支持多语言、时间戳和指定任务 | 原生按窗口工作，准实时需处理重叠与修订。录音和容许短延迟的字幕首选 |

本题先交付**多语言文件转写**，再增加准实时字幕。复用 Whisper 式模型起步。若产品规定非常低的稳定出字时延，量出窗口等待和重复计算成本，再与原生流式模型比较。

### 一条音频怎么进入系统

```mermaid
flowchart TD
    A["鉴权并确认录音用途"] --> B{"音频来自哪里？"}
    B -->|文件| C["对象存储与任务编号"]
    B -->|直播| D["WebSocket 接收有序音频块"]
    C --> E["解码、单声道与重采样"]
    D --> E
    E --> F["检测语音区间并保留原始时间"]
    F --> G["分窗和计算 Log-Mel"]
    G --> H["GPU 转写并生成时间戳"]
    I["语言、任务与版本配置"] --> H
    H --> J["合并重叠区并检查置信度"]
    J --> K{"交付形态"}
    K -->|文件| L["定稿并保存可定位文本"]
    K -->|直播| M["发送暂定或定稿事件"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,K check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class L,M outcome
```

**存什么。** 文件放 Blob Store，表里放 `recording_id、owner、duration、language、status`。每个片段登记 `chunk_id、start_ms、end_ms、attempt、model_version`。文件批处理可并行，拼接时按原始时间排序。直播保留短时音频缓冲和最近确认位置，重连后补缺片。中间特征若要复用，设置短期过期，别把每个窗口永久存一份。

## 2 ｜ Whisper 怎样“听见”声音

拿手机拍一架钢琴。波形显示每个采样时刻的振幅，很难直接看出哪几个音在响。频谱像每隔一小会儿拍一次键盘，横轴是时间，纵轴是频率，颜色深浅表示该频段的能量。

| 变换 | 做了什么 | 为什么需要 |
|---|---|---|
| 解码与重采样 Resampling | 把 MP3、WAV、FLAC 等解成模型接受的波形，例如 16 kHz 单声道 | 保证一秒对应相同数量采样点 |
| 规范化与 VAD | 适度调音量，检测 Voice Activity Detection 语音区间 | 减少静音开销。边缘留少量余量以免切掉轻声 |
| STFT 短时傅里叶变换 | 例如一次看 25 ms，每 10 ms 滑动一次 | 把复杂振动拆成各频段能量 |
| Mel 滤波 + Log | 按听觉尺度合并频带，再压缩能量动态范围 | 减少特征维度，保留有用差别 |

**手算一次输入大小。** 30 秒 × 16,000 = 480,000 个单声道采样点。每 10 ms 走一步，约 3,000 个时间位置，确切数量受填充和截断影响。若用 80 个频带，就是约 80 × 3,000 个数。Whisper large-v3 使用 128 个 Mel 频带，要读取实际模型配置，不能把 80 写死。25 ms 在 16 kHz 下对应 400 个采样点，10 ms 对应 160 个。

```mermaid
flowchart TD
    A["Log-Mel 时间频率特征"] --> B["两层一维卷积与 GELU"]
    B --> C["加入正弦位置编码"]
    C --> D["音频 Encoder 汇总上下文"]
    E["起始、语言、任务与时间戳选项"] --> F["已输出文字与可学习位置编码"]
    F --> G["Decoder 因果自注意力"]
    D --> H["交叉注意力读取声音证据"]
    G --> H
    H --> I["预测下一个 token"]
    I --> J{"到结束标记？"}
    J -->|否| F
    J -->|是| K["得到带时间信息的文字"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

- **Encoder 编码器** 先通过一维卷积沿时间提取局部模式，再综合前后文。例如前面是“开户”，听到后面的“银行”就更有把握。
- **Decoder 解码器** 一手看已写出的字，一手通过 Cross-Attention 回听音频。开头给 SOT（Start of Transcript）、语言、转写或翻译任务等特殊 token。模型能据此切换行为。Whisper 的语音翻译常指译成英语，其他目标语言需要另设方案。
- **区分额外能力**。时间戳能告诉你何时说，不能单独证明谁说。若要“发言人甲、乙”，加说话人分离与时间对齐。会议纪要在逐字稿之后独立生成，保留回听入口。

| 解码 | 优点 | 代价 | 推荐 |
|---|---|---|---|
| Greedy 贪心 | 每次只留最高分，快 | 早期错词可能连带后文 | 实时初稿优先 |
| Beam Search 束搜索 | 留几条候选，可能找到更好的整句 | 多算几条路径，未必对所有口音更好 | 离线定稿可试宽度 5，与贪心做同集比较 |

## 3 ｜ 流式字幕最容易出错的地方 · 边界和修订

**为什么要重叠。** 假设第一个窗口覆盖 0–30 秒，听到“明天下午三点开会”，第二个覆盖 28–58 秒，听到“三点开会，在三楼”。直接拼接会重复“三点开会”。按原始时间对齐后，在重叠区内匹配相同词，保留一次。两处时间不同的“好，好”可能是说话人真的讲了两遍，不能全局去重。

| 方案 | 优点 | 风险 | 建议 |
|---|---|---|---|
| 固定窗口硬拼 | 便于并行 | 切断词、遗漏边界 | 初始对照 |
| 按停顿切段 | 语义较完整 | 连续讲话迟迟不切 | 加最长窗口保护 |
| 停顿切段 + 窗口重叠 + 稳定前缀 | 边界有上下文，可修订尾部 | 多做一些推理和状态管理 | 准实时字幕推荐 |

```mermaid
flowchart TD
    A["接收音频块与序号"] --> B{"序号连续？"}
    B -->|缺片| C["短暂等待补发或标记缺口"]
    B -->|连续| D["短窗口识别并对齐历史"]
    C --> D
    D --> E{"前缀稳定或检测到句尾？"}
    E -->|未稳定| F["同一段发送更高版本的 Partial"]
    F --> G["保留尾部音频和文字"]
    G --> D
    E -->|稳定| H["写入 Final 与确认时间"]
    H --> I["客户端固定已确认区间"]
    I -->|还有音频| A
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,E check
```

**具体协议**　同一段的 Partial 是可覆盖的草稿，Final 才写入稳定稿。下面三行按照到达顺序演示，客户端不能依次把三个字符串拼起来。

| segment_id | revision | 类型 | 这个位置显示的内容 |
|---|---|---|---|
| 17 | 1 | Partial | 明天下午三 |
| 17 | 2 | Partial | 明天下午三点开会 |
| 17 | 3 | Final | 明天下午三点开会。 |

客户端按 `stream_id + segment_id` 更新，忽略更旧的版本。定稿后如允许人手纠错，走单独的修订记录。断线时携带最后确认的事件号，服务端补发缺失的定稿，未确认尾部可从音频缓冲重算。直播首字用更短窗口触发，不要强迫用户等满 30 秒。窗口越短，前后文越少，修订次数可能越多。

## 4 ｜ 识别完以后 · 不确定就给回听位置

```mermaid
flowchart TD
    A["载入并预热模型版本"] --> B["按指定或检测语言识别"]
    C["任务配置与领域词表"] --> B
    B --> D["去掉控制标记并恢复标点"]
    D --> E{"有低置信度、重复或静音出字？"}
    E -->|是| F["回听对应时间或有限重解码"]
    E -->|否| G["保留文字和时间戳"]
    F --> H{"仍不确定？"}
    H -->|是| I["标注听不清或转人工"]
    H -->|否| G
    G --> J["按权限返回可见版本"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class E,H check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class I,J outcome
```

模型仓库记录版本，实例启动时加载 FP16 或经验证的量化模型。自动检测语言失败可由用户覆盖。对行业缩写使用领域词表辅助，保留原始识别结果，避免把所有近音词强行改成品牌名。置信度分数要在留出集校准。若公共展示需脱敏，另生成展示版，保留受控的原稿或按约定删除。日志只记录必要的片段编号、耗时和错误类型。

## 5 ｜ 数据和容量 · 声音按秒算，流量按字节算

```mermaid
flowchart TD
    A["录音与已核对的文字"] --> B["统一采样、整理语音和静音"]
    A --> C["规范文字与语言标记"]
    B --> D["音频放对象存储"]
    D --> E["按样本编号记录路径与时长"]
    C --> E
    E --> F["按说话人分组再按长度分批"]
    F --> G["编码声音并预测下一个词"]
    G --> H["比较参考文字并同步更新"]
    H --> I["按口音、噪声与语速评测"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class I outcome
```

**训练过程**　Common Voice 等许可合适的语料可作为起点。每条关联录音、准确文字、语言、时长和来源。剔除错配与重复，保留真实口音和适量背景声。对齐采样率、音量和转写规则，按说话人或整场录音切训练集、验证集、测试集。把不同分片交给训练进程，按目标文字算交叉熵，同步更新并保存检查点。避免同一个人相邻两段一句进训练、另一句进测试。

每条按录音处理 100 ms、文字 1 ms、入库 1 ms 算，200 万条串行约 56.7 小时。若全局每步平均处理 100 条，一轮约 2 万步。实际训练优先按总音频时长分桶，测每秒能处理几秒录音。静音要保留一部分作负样本，专门测试无声时乱出字幕。

![语音识别的容量面板，音频上传远大于转写文字下载](images/asr-load.png)

每天 10 亿段，平均约 11,574 段/秒。每段 30 秒，256 kbps × 30 ÷ 8 = 960 KB。以下按 1 MB 整数估算，使用十进制单位。

| 项目 | 计算结果 | 留意 |
|---|---|---|
| 静态权重 | 假设 1B 参数 FP16 约 2 GB，1.5B 则约 3 GB | 这是两种配置，不含运行时内存 |
| 音频存储 | 全保存加 25% 开销，1.25 PB/天，30 天 37.5 PB | 只保留转写或缩短原音保留时间可显著降低成本 |
| 平均进出带宽 | 每次 1 MB 入、0.5 KB 出，约 92.6 Gbps 入、46.3 Mbps 出 | 直播的多次草稿另算 |
| 面板卡数 | 假设单卡每秒完整识别 20 段，平均约 579 卡 | 以 579 为基数多留 20%–30%，向上取整约 695–753 卡 |

**反问假设值。** 每秒 20 段，每段 30 秒，意味着每卡每秒吃下 600 秒音频。要在相同语言、窗口、批量和解码策略下证明这个速度。假设只有 100 路持续直播，每路实时产生一秒音频，每副本实测每秒能处理 8 秒，则至少 13 个。若每 28 秒反复处理 30 秒，放大系数约 1.07，重算为 14 个。再留峰值和故障空间。

## 6 ｜ 会手算 WER，也会解释它看不见的错误

`WER = (替换 S + 删除 D + 插入 I) ÷ 参考文字的词数 N`。先对大小写、标点和数字格式做一致处理，用最少编辑次数对齐。

| 对齐项 | 1 | 2 | 3 | 4 | 5 | 额外 |
|---|---|---|---|---|---|---|
| 参考 | we | meet | at | five | today | — |
| 识别 | we | meet | at | nine | today | please |

“five”被换成“nine”，结尾多出“please”，WER = (1 + 0 + 1) ÷ 5 = **40%**。插入很多时 WER 可以超过 100%。中文可看 **CER 字错误率**，“明天开会”识别成“明天开”，漏一个字，CER = 1/4 = 25%。

| 验收维度 | 建议指标 | 要防的误判 |
|---|---|---|
| 内容 | WER、CER、数字与专名准确率 | 一百字只错一个“不”也可能完全反义 |
| 体验 | 首次出字、句尾到定稿的 P95、修订率 | 出字快但不停跳动也很难读 |
| 处理速度 | RTF = 处理耗时 ÷ 音频时长 | 30 秒录音花 6 秒，RTF 0.2，仍要另看排队 |
| 鲁棒性 | 按语言、口音、噪声、多说话人分组 | 总平均可能掩盖某组退化 |

翻译任务可补 BLEU，语言流畅性可看 Perplexity。句子再通顺也可能听错词，转写先看音文是否对应。

> **速记 · 听声音，切窗口，对时间，稳了再定稿。** 漏字查切分，重字查重叠，静音出字查 VAD，字幕乱跳查版本和定稿边界。

## 7 ｜ English mock interview · Live captions

**Interviewer** — Can we use the same model for files and live captions?  
**Candidate** — I’d start with a windowed encoder-decoder for files and near-live captions. If the delay to stable text is too high, I’d evaluate a native streaming transducer.

**Interviewer** — How do you avoid repeating words across chunks?  
**Candidate** — I’d overlap the audio slightly and align tokens within the shared time interval. I’d preserve repeated words spoken at different times.

**Interviewer** — What happens on reconnect?  
**Candidate** — The client sends its last confirmed event ID. We replay missing final segments and reprocess the uncommitted tail if the audio is still available.

**Interviewer** — How would you evaluate the system?  
**Candidate** — I’d report word or character error rate by language and noise level. For live captions, I’d also measure time to first text, time to final text, and revision frequency.
