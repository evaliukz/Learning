# 04 ｜ 文字转语音 Text-to-Speech · 让助手开口快、读得准、说得顺

[总览与复习](00-Problem-Solving.md) · [下一篇 · 语音识别](05-Automatic-Speech-Recognition.md)

> **TTS 就像给配音员一份稿子。** 先确定“念什么”，再决定“怎么念”，最后把声音按时送到耳机。三个问题分别对应文本处理、声学建模、波形生成与播放。

![用户提交一句自我介绍，系统返回一段可播放音频的示意](images/tts-example.png)

语音助手念“您的订单号是 1024，预计 3:05 到”。订单号通常逐位读，时间要读成“三点零五分”。两处数字都能转换成声音，读错一种就可能让用户记错信息。

## 1 ｜ 第一版怎么选

先确认支持语言和音色、是否要实时对话、能否被打断、长文章需要哪些输出格式。这里假设中英混读、授权音色、边合成边播放。离线有声书可以等整章完成再做全局校验。

| 方案 | 主要机制 | 优势 | 局限和推荐条件 |
|---|---|---|---|
| Tacotron 2 + Vocoder | 文本预测梅尔频谱，再转成声音 | 容易拆开听错与发声问题 | 自回归对齐容易出现漏读、重复，可作传统基线 |
| WaveNet 类声码器 | 经典实现逐采样点预测波形 | 能刻画波形细节 | 原始逐点生成很慢，通常作为波形环节理解 |
| XTTS 类多语种模型 | 文字结合说话人条件生成语音 | 便于快速验证多语种和音色 | 核对语言覆盖、可用授权和目标硬件的首包表现 |
| Fish Speech 式 Dual-AR | 跨时间和时间步内分层预测离散音频码 | 兼顾上下文与局部声音细节 | 模型、编解码器和流式衔接需配套。本题选它讲解 |

不同语种、说话人和听评标准下的 MOS 不能当成统一排行榜。先用同一批人名、金额、外语词和长句子，在同一套回放条件下盲测。

## 2 ｜ 推荐系统 · 走一遍“银行行长来了”

```mermaid
flowchart TD
    A["文本、语言、音色与输出规格"] --> B{"内容与音色权限通过？"}
    B -->|否| C["拒绝或征求同意使用默认音色"]
    B -->|是| D["语言识别与文本规范化"]
    D --> E["分词、读音和停顿规划"]
    F["授权音色与语速偏好"] --> G["建立声学条件"]
    E --> H["分段生成音频表示"]
    G --> H
    I["模型仓库与预热实例"] -.-> H
    H --> J["解码、平滑与分段检查"]
    J --> K{"交付方式"}
    K -->|实时| L["按序播放并响应打断"]
    K -->|离线| M["整段检查后保存文件"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,K check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class C,L,M outcome
```

| 处理步骤 | 用生活语言解释 | 错误排查 |
|---|---|---|
| Language Detection 语言识别 | “明天 review 一下 API”里有两种语言 | 混读时按片段判断，保留用户明确要求 |
| Text Normalization 文本规范化 | 把 `¥12.50` 转成“十二元五角”，把编号逐位读 | 日期 `03/04` 要先知道地区习惯，歧义严重就确认 |
| Phoneme 音素与 Lexicon 词典 | “银行行长”的两个“行”都读 háng，“长”读 zhǎng。换成“行走”就读 xíng | 专有名词查发音词典，结合上下文解决多音字 |
| Syllable 音节与 Prosody 韵律 | “吃饭了？”和“吃饭了。”结尾语调不同 | 按意群停顿，保留问句语气、重音和语速 |
| Speaker Conditioning 说话人条件 | 同一句可以用不同获准声音来读 | 用户选择的声音、语言和模型要兼容 |

```mermaid
flowchart TD
    A["标准化后的文字"] --> B{"有歧义或专名？"}
    B -->|是| C["查词典、地区发音和上下文"]
    B -->|否| D["默认发音预测"]
    C --> E["组织音节、重音与停顿"]
    D --> E
    F["语速和语气偏好"] --> E
    E --> G["供语音模型使用的语言条件"]
    H["授权音色库"] --> I{"授权仍有效？"}
    I -->|是| J["提取或读取说话人向量"]
    I -->|否| K["停止使用该音色"]
    J --> L["结合发音、节奏与声音特征"]
    G --> L
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,I check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K,L outcome
```

这些是**逻辑步骤**。在一体化模型里，语言模型可以隐式完成很多步骤。对于金额、日期和高频专名，保留可测试的规范化规则很划算。词典、音节规则和地区口音配置可以按版本加载，没必要为每个步骤单独部署一个服务。

## 3 ｜ Dual-AR 拆开看 · 一条时间轴，多套音频码本

先理解 **Codec 音频编解码器**。它能用少量离散编号表示一小段声音，也能把编号还原成波形。每套备选编号叫一个 **Codebook 码本**。模型为每个编号打分，分数叫 Logits，选定编号后才得到音频 token。

想象一秒动画有很多格。导演负责前后几格能不能接上，画师负责把同一格里的颜色、光影补完。Slow Transformer 像导演，Fast Transformer 像画师。这里“慢”和“快”主要描述分工，不能把它理解成两档播放速度。

```mermaid
flowchart TD
    A["文本向量与已生成的音频码"] --> B["Slow Transformer 沿时间建模"]
    B --> C["当前时刻的隐藏状态"]
    B --> D["主 token 的候选分数"]
    C --> E["Fast Transformer 处理当前时刻"]
    D --> E
    E --> F["预测并选出一个码本编号"]
    F --> G{"本时刻的码本齐了吗？"}
    G -->|未齐| E
    G -->|齐了| H["汇集这一帧的离散音频码"]
    H -->|下一时刻| A
    H -->|累积够一块| I["音频解码器恢复波形"]
    I --> J["送入播放缓冲区"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J outcome
```

1. **跨时间**。文字嵌入和历史码本嵌入提供上下文。慢网络经过多层 Transformer 和 RMSNorm 得到隐藏状态与主 token 的分数，帮下一小段声音接住前面的语气。
2. **同一时刻内**。快网络读当前隐藏状态和已经选出的码本编号，依次补齐这一小段的声学细节。假设每帧有 4 个编号，3 帧总共 12 个编号，时间轴仍只有 3 帧。
3. **解码成声**。把足够多的音频码送给匹配的解码器，例如某些 Fish Speech 配置中的 Firefly-GAN。得到波形后再做必要的音量、衔接和传输编码处理。

| 常见路线 | 模型中间产物 | 怎样到耳机 |
|---|---|---|
| 传统声学模型 | Mel-spectrogram，显示不同时间和频带上能量有多强 | Vocoder 声码器把频谱合成为波形 |
| 离散音频模型 | Codec Tokens，一组表示声音的小编号 | 配套 Codec Decoder 把编号还原为波形 |

同一个系统里有了从音频码到波形的解码器，就无需机械地再接一个频谱声码器。波形是扬声器真正需要的随时间变化的采样值。

## 4 ｜ 实时播放 · 快速开口与持续不断是两场考试

| 交付方式 | 优点 | 容易踩的坑 | 选择 |
|---|---|---|---|
| 合完再播 | 全文韵律与审核好控制 | 长文等很久 | 下载、有声书 |
| 固定字数硬切 | 实现简单 | 切断金额、姓名和意群 | 只作长度保护 |
| 按意群切块 + 短缓冲 | 开口快且较自然 | 需要控制拼接、积压和取消 | 交互首选 |

```mermaid
flowchart TD
    A["上游文字不断到达"] --> B{"形成可安全朗读的意群？"}
    B -->|未形成| C["短暂等待更多文字"]
    C --> B
    B -->|已形成| D["合成并标记轮次和块序号"]
    D --> E["检查后进入有上限的缓冲区"]
    E --> F{"用户打断了上一轮？"}
    F -->|否| G["按序播放并补充下一块"]
    F -->|是| H["取消旧任务并清空未播音频"]
    H --> I["切换轮次并丢弃旧包"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class G,I outcome
```

**TTFA，Time to First Audio** 从提交到第一段可播放声音。假设文本准备 60 ms、排队 70 ms、首块生成 160 ms、传输与缓冲 110 ms，串行预算为 400 ms。要区分服务端首包和用户实际听到第一声。

**RTF，Real-Time Factor** 等于处理秒数除以生成音频秒数。合成 10 秒语音花 2 秒，RTF = 0.2，平均比实时播放快 5 倍。但若第一块等了 1.8 秒，用户仍会觉得迟钝。还要跟踪播放中断率、块间空隙和打断后残留的声音时长。

**播放故障实例**　用户说“停”，屏幕已经停了，耳机却继续播。原因可能是只停了服务端生成，客户端还有旧包。服务端取消推理，客户端同时清空已排队的声音，用 `turn_id + chunk_seq` 丢弃迟到的旧包。若网络变慢，限制缓冲上限并向上游减速，避免白做几分钟音频。

### 工程追问 · 让语音助手听得见“停”

```mermaid
sequenceDiagram
    participant U as 用户端
    participant S as 会话服务
    participant T as 语音合成
    participant P as 播放缓冲
    S->>T: 启动第 7 轮
    T->>P: 交付第 7 轮音频块
    U->>P: 检测到用户开口，立即停播
    U->>S: 请求打断第 7 轮
    S->>T: 取消计算并释放资源
    S->>P: 标记第 7 轮已作废
    T-->>P: 迟到的第 7 轮音频
    P->>P: 丢弃旧块
    S->>T: 准备第 8 轮
```

本地先停播，不用等服务器确认。要是用户只咳了一声，系统可根据后续语音活动决定恢复或重新响应。分开记录“误打断”和“打断后还在说”两类问题。

## 5 ｜ 训练数据与成本

![句子、语言和对应录音组成训练样本](images/voice-pairs.png)

每条样本需要文字、语言、录音路径，另记时长、样本率、说话人和用途授权。Common Voice 这类朗读语料可以作为候选，筛选时检查文本是否逐字对应、录音是否清晰、用途是否允许。能用于识别的嘈杂录音未必适合教模型模仿声音。

```mermaid
flowchart TD
    A["获准的文字与录音配对"] --> B["清除噪声过大或错读样本"]
    B --> C["统一采样率、音量并修剪首尾静音"]
    B --> D["规范文本并验证语言与读音"]
    C --> E["音频进对象存储"]
    D --> F["文本与元数据进 SQL"]
    E --> F
    F --> G["按说话人切分并分发训练数据"]
    G --> H["学习音频码或频谱"]
    H --> I["留出说话人听评后发布"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class I outcome
```

- **预处理**　200 万对语料，每条按音频 100 ms、文字 1 ms、写入 1 ms，串行约 56.7 小时，8 个工人理想约 7.1 小时。保留句中停顿，避免教出一口气念到底的声音。
- **学习目标**　预测离散码可用交叉熵，预测连续频谱可用均方误差。若某个配置每秒 100 个声学时间步，10 秒是 1,000 步。若最终波形采样率为 24 kHz，同一段有 240,000 个采样点。这两个数分别描述模型和播放器。
- **规模**　可先用 1B 的小规模训练试验测速度。若部署改用 2B 权重，FP16 约 4 GB，吞吐要重新压测。假设 200 万条、全局批量 100，一轮 20,000 步。每步 0.8 秒约 4.44 小时，长短句需按音频秒数分桶复核。

![十秒语音请求的存储与网络容量练习面板](images/voice-load.png)

假设日量 10 亿次，每次 10 秒，平均 11,574 次/秒。音频大小约为 `码率 × 秒数 ÷ 8`。

| 资源 | 算例 | 怎么用 |
|---|---|---|
| 输出文件 | 160 kbps × 10 ÷ 8 = 200 KB，64 kbps 时 80 KB | 弱网可选低码率，先听是否失真 |
| 每日存储 | 高码率全存加 25% 约 250 TB/天，30 天 7.5 PB | 只播放不保存时可少很多 |
| 平均带宽 | 输入 2 KB 约 185 Mbps。若含额外封装共传 0.3 MB，输出约 27.8 Gbps | 只传 0.2 MB 时约 18.5 Gbps |
| 图中卡数 | 用假设的 78.125 请求/秒算，11,574 ÷ 78.125 ≈ 148.15 | 面板取近似 148，满足负载至少向上取到 149，尚未留余量 |

实际更稳的是按**每秒需要合成多少秒声音**估算。假设高峰 50 请求/秒，平均每次 8 秒，每秒需生成 400 秒音频。若压测一个副本满足首包目标时每秒能出 20 秒声音，需要 20 个副本，再加容灾。单请求 RTF 不能直接当多路并发吞吐。

## 6 ｜ 验收与速记

| 指标 | 用法 | 盲点 |
|---|---|---|
| MOS 平均主观评分 | 听众按统一尺度评价自然、清楚和韵律 | 读得顺也可能把金额读错 |
| ASR 回转写 + WER | 用识别系统听一遍生成语音，和规范化目标文字比 | 识别器本身会犯错，数字和专名单独抽听 |
| PESQ | 有可对齐参考音频时辅助衡量感知退化 | 自由韵律的两次朗读未必可直接比较 |
| TTFA、RTF、断音率 | 分别看启动、持续合成和真实播放 | 单个延迟指标覆盖不了完整体验 |

> **速记 · 先读对，再读顺，早开口，别断音，能打断。** 错读找文字和发音，机械感找韵律，杂音找波形与编码，停不住查轮次和缓冲。

## 7 ｜ English mock interview · Streaming TTS

**Interviewer** — What matters most for a voice assistant?  
**Candidate** — It should pronounce names and numbers correctly, start speaking quickly, and stop when interrupted. I’d measure first playable audio and playback gaps separately.

**Interviewer** — How does Dual-AR help?  
**Candidate** — One transformer models the sequence across time. A smaller transformer fills in codebook details within each time step. A decoder turns those codes into a waveform.

**Interviewer** — How would you stream a long response?  
**Candidate** — I’d split at natural phrase boundaries and keep a short playback buffer. Each chunk carries a turn ID and a sequence number so the client can discard late audio.

**Interviewer** — How do you size capacity?  
**Candidate** — I’d multiply peak requests per second by average spoken duration, then divide by measured audio seconds per second per replica under the first-audio target.
