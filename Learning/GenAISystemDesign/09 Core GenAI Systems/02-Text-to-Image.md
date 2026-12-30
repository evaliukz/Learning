# 02 ｜ 文生图 Text-to-Image · 让刚才那只猫下棋

[总览与复习](00-Problem-Solving.md) · [下一篇 · 看图写话](03-Image-Captioning.md)

> **心法先行。文字管要求，参考图管延续，随机种子管起点，迭代步数影响等待时间。**  
> 用户说“画一只猫”，接着说“让它下棋”。第二次的难点是“它”。模型若只收到第二句话，连“它”是什么都不清楚。

![第一轮画猫，第二轮要求它下棋，可比较两次的毛色与场景](images/cat-edit.png)

看两张图时分别打分。第二张有棋盘吗？猫的外观还像第一只吗？第一项是 **Prompt Alignment 指令符合度**，第二项是 **Identity Consistency 主体一致性**。即使图很漂亮，也可能只通过其中一项。

## 1 ｜ 三类模型怎么选

第一版接受文字、可选的上一张图、尺寸和风格，输出一张可下载的图片。先问清可接受延迟、分辨率、能否排队和有无局部编辑要求。假设优先满足复杂提示，用户能等几秒并接受预览。

| 路线 | 大白话 | 优点 | 代价 | 推荐判断 |
|---|---|---|---|---|
| GAN 生成对抗网络 | 画师和鉴定员相互出题 | 训练好后一次前向就能出图 | 训练难平衡，可能只会画少数样式 | 固定品类、极低延迟可试，开放提示首版不优先 |
| VAE 变分自编码器 | 先压成草图，再复原 | 潜空间连续，便于压缩与采样 | 单独使用时细节容易变软 | 推荐当编解码器，单独承担复杂文生图较吃力 |
| Latent Diffusion 潜空间扩散或相关流模型 | 从杂乱底稿分多轮修图 | 条件灵活、细节和多样性好 | 反复运行大网络，排队和算力压力大 | 复杂描述与可控编辑首选，需权衡速度 |

### 用相同的手写数字看出差别

| 训练或生成示意 | 输入或参照 | 得到的样子 | 看哪里 |
|---|---|---|---|
| GAN | ![真实手写数字三四五](images/real-digits.png) ![生成器的随机噪声](images/gan-noise.png) | ![生成器生成的数字三](images/generated-digit.png) | 鉴定员看真样本和生成样本，生成器学着骗过它 |
| VAE | ![压缩前的手写三](images/vae-input.png) | ![从潜变量复原的三](images/rebuilt-digit.png) | 形状相近，笔画已变化 |
| 扩散训练示意 | ![用于加噪的干净三](images/diffusion-input.png) | ![逐步生成的三](images/diffused-digit.png) | 训练时有干净目标，纯文生图上线时从随机噪声开始 |

```mermaid
flowchart TD
    A["随机噪声"] --> B["生成器 G"]
    B --> C["生成样本"]
    D["真实样本"] --> E["判别器 D"]
    C --> E
    E --> F["学习区分真实与生成"]
    F -.-> E
    E --> G["计算生成器的损失"]
    G -.-> B
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
```

GAN 中两边交替更新。假如画师发现画某一种“3”最容易骗过鉴定员，此后只画这种字，这叫 **Mode Collapse 模式崩溃**。只看最漂亮的几张样本容易错过这个问题。

```mermaid
flowchart TD
    A["训练图片"] --> B["VAE 编码器"]
    B --> C["潜变量均值"]
    B --> D["潜变量尺度"]
    E["随机扰动"] --> F["采样潜变量 z"]
    C --> F
    D --> F
    F --> G["解码器复原图像"]
    A --> H["比较复原误差"]
    G --> H
    B --> I["约束潜分布靠近先验"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class H,I outcome
```

VAE 给出的像是“中心位置和可变化范围”。在这个范围抽一个点，解码回图像。重建误差让图像保留内容，分布约束让潜空间更适合采样。把大图先压成小得多的表示 **Latent**，方便下一步反复修改。

## 2 ｜ 推荐路线 · 训练学修图，上线从噪声画图

```mermaid
flowchart TD
    A["真实图片"] --> B["VAE 压缩成干净潜变量"]
    B --> C["按随机时刻混入噪声"]
    D["配对文字"] --> E["文本编码器"]
    C --> F["带时间和文字条件的网络"]
    E --> F
    F --> G["预测噪声或速度"]
    H["已知训练目标"] --> I["计算误差"]
    G --> I
    I -.-> J["更新允许训练的权重"]
    J -.-> F
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
```

**训练 Training** 像老师保存原画，再随机盖上一层深浅不同的雾。雾是老师加的，因此知道正确的修正方向。常见扩散训练随机挑一个时间点构造带噪样本，用均方误差 MSE 训练噪声预测器。流匹配 Flow Matching 可以学从噪声走向数据的速度。两者的时间定义、目标和采样器要配套。

```mermaid
flowchart TD
    A["用户的文字与可选参考图"] --> C{"有获准参考图？"}
    C -->|无| D["按种子初始化噪声"]
    C -->|有| E["编码参考图与可编辑区域"]
    D --> F["当前潜变量"]
    E --> F
    F --> G["结合时间预测更新"]
    A --> B["文本编码器"]
    B --> G
    G --> H["采样器推进一步"]
    H --> I{"完成设定步数？"}
    I -->|否| F
    I -->|是| J["VAE 解码成像素"]
    J --> K["审核、保存并交付"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C,I check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

**推理 Inference** 拿不到用户脑海中的目标图。文字编码器把“虎斑猫、棋盘、暖色台灯”变成模型能用的数字。每一轮都让当前画面参考这些条件，采样器决定具体走多远。图像、遮罩、语义分区图也可以当条件，但需要模型或适配器支持。

**U-Net 和 Transformer 怎么说。** 经典潜空间扩散常用 U-Net，可通过 Cross-Attention 让图像区域关注提示词。以 Stable Diffusion 3.5 Large 为例，核心可按约 8.1B 的多模态扩散 Transformer（MMDiT）理解，文字与图像特征参与联合建模。CLIP 可提供文本特征，具体模型可能有多个文本编码器。不要把所有模型都画成同一个 U-Net。

| 第二轮需求 | 选择 | 为什么 | 风险 |
|---|---|---|---|
| 只要画面有猫和棋 | 补全提示后重新生成 | 便宜直接 | 换了一只猫 |
| 尽量保留花纹和脸型 | Reference Conditioning 或 Image-to-Image | 让上一张图参与生成 | 约束太强会摆不出新姿势 |
| 只添加桌上的棋盘 | Inpainting 局部重绘 | 遮罩限定允许改的区域 | 交界光影可能不协调 |

**实操顺序**　先取上轮 `asset_id` 并检查所有权，把“它”补成具体主体。再选择参考图模式，固定模型版本和种子，比较两档编辑强度。若必须保持某个区域不动，用遮罩并验证区域差异。相同 Seed 只固定随机起点的一部分条件，换模型、分辨率或实现都可能改变结果。

## 3 ｜ 系统怎么把一次生成送到用户手上

```mermaid
flowchart TD
    A["网关接收 Prompt"] --> B["语言识别、清洗与安全检查"]
    B --> C["分词与文本编码"]
    B --> D["提取主体、动作和风格"]
    C --> E["合并条件并检查冲突"]
    D --> E
    F["会话参考图与授权偏好"] --> E
    E --> G["创建任务并按尺寸和版本排队"]
    G --> H["GPU 工作进程生成"]
    I["版本仓库与加载器"] -.-> H
    H --> J{"内容安全且符合规格？"}
    J -->|是| K["对象存储与限时下载地址"]
    J -->|否| L["阻止交付或限定次数重试"]
    K --> M["记录反馈并抽样回看"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class L,M outcome
```

1. **处理提示 Prompt Processing**。识别语言、主体、数量和关系。“猫在棋盘后面”和“猫在棋盘上”要分开。风格偏好只填用户没指定的地方。可选美学评分器 Aesthetic Scorer 用于候选排序，不能替用户偷偷改成另一种画风。
2. **上下文 Context**。短期会话存当前图片编号、明确指令与风格。可用向量检索相似概念，用词表或规则库处理风格术语。编码、概念和风格缓存包含对应模型或规则版本。复用同一文字向量通常比复用整张成图合理，用户点“再来一张”期待变化。
3. **执行和交付 Serving**。请求附 `request_id`，网络重试复用任务。工作进程按兼容的尺寸、模型和步数凑批，设最久等待时间。输入和成图分别审核。审核未过不能通过 CDN 取图。反馈先落库，审过的样本才用于偏好学习。
4. **延迟调优**。先量 `排队 + 文本编码 + 每步耗时之和 + 解码 + 审核`。假设每步 100 ms，固定开销 500 ms，30 步约 3.5 秒，20 步约 2.5 秒。减掉 1 秒后，盲测构图和手部细节。兼容的扩散模型可试 DDIM 或 DPM-Solver。也可试半精度、优化注意力、低分辨率预览，再按需放大。

### 追问 · 用户改了要求，怎么避免把上一次偏好带错

```mermaid
flowchart TD
    A["这次要水彩风格"] --> B["提取主体与新风格"]
    C["上轮图片和编辑记录"] --> D["检查会话权限与图片版本"]
    B --> E["合并当前条件"]
    D --> E
    F["用户长期偏好写实"] --> G{"本次有明确要求？"}
    G -->|有| H["忽略冲突的旧偏好"]
    G -->|无| I["只补缺失的风格"]
    H --> E
    I --> E
    E --> J["复用兼容特征后运行生成"]
    J --> K["记录新图片与父图片编号"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

如果用户在两个标签页同时改图，只按“最近一张”查会串图。把 `parent_asset_id` 作为明确输入，两次改图各自生成新版本。反馈关联实际展示的版本，才能分清用户不喜欢的是主题、风格还是改图幅度。

## 4 ｜ 数据与训练 · 图片旁边那句话值多少钱

![三组图文训练对，椅子、桌子和鹦鹉让相似的猫图有了区分](images/image-pairs.png)

如果三张都只写“一只猫”，模型很难靠这三条学到“旁边”“坐在”“鹦鹉”。公开数据补广度，自有授权数据补产品和风格细节。清除模糊、重复、错配和不适合训练的图片，裁切后确认文字描述仍成立。例如裁掉鹦鹉后继续保留原标签，会教错关系。

```mermaid
flowchart TD
    A["授权图文对与样本编号"] --> B["图像解码、纠正方向和尺寸"]
    A --> C["清洗描述并核对语言"]
    B --> D{"图文相符且无跨集重复？"}
    C --> D
    D -->|否| E["隔离或重新标注"]
    D -->|是| F["图像进对象存储，描述与路径进表"]
    F --> G["按来源切分并分发数据"]
    G --> H["训练进程同步梯度"]
    H --> I["保存权重和固定提示集评测结果"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class D check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class E,I outcome
```

1,000 万张 × 1 MB 约 10 TB 原图。每对处理图像 10 ms、文字 1 ms、写库 1 ms，串行 120,000 秒即 33.3 小时。训练若全局 Batch 250，一轮有 40,000 次更新。假设实测每步 0.5 秒，一轮约 5.56 小时，另加存盘和评估。**去噪时间轴有 1,000 个刻度，不代表训练每张图都要串行跑 1,000 次网络。**

## 5 ｜ 估算与验收

![文生图容量练习面板，包含存储、假设卡数和进出带宽](images/image-load.png)

**读图练习 · 先检查 61 这个数。** 一亿人每天各生成 10 张，平均每秒约 11,574 张。图中 61 卡隐含每卡每秒约 192 张的乐观假设。用理论浮点速度推算的 5.2 ms 不能直接当整张图耗时。若实测单卡一批 4 张共用 4 秒，吞吐只有 1 张/秒。同样的日量按未取整均值 11,574.07 向上取整就要 11,575 卡，峰值还需另算。两种口径不能混用。

| 资源 | 假设和计算 | 设计决定 |
|---|---|---|
| 权重 | 8.1B × 2 字节约 16.2 GB | 加入文本编码器、VAE、激活和批量显存后再选卡 |
| 存储 | 每张 1 MB，全存并加 25% 为 1,250 TB/天，30 天 37.5 PB | 预览图短期保留，成品按策略过期 |
| 网络 | 每次 2 KB 进、1 MB 出，日均约 185 Mbps 入、93 Gbps 出 | 大文件走对象存储，编辑时另算参考图上传 |

| 指标 | 看什么 | 看不出什么 |
|---|---|---|
| FID ↓ | 同一评测协议下，生成图集合与真实图集合的特征分布差距 | 单张图有没有听话 |
| 生成 Precision / Recall ↑ | 前者看生成样本像不像真实分布，后者看覆盖是否丰富 | 具体指令有没有少一只猫 |
| CLIP Score ↑ | 文字与画面语义是否接近 | 精确计数、左右位置和否定常需另测 |
| MOS 与人工对比 | 盲评美观、自然、遵循指令和主体保持 | 成本高，需固定打分规则与样本 |

![从 CLIP、MOS、BLEU、ROUGE 中挑出适合文生图的指标](images/image-quiz.png)

**选 A、B。** CLIP 量图文相关，MOS（Mean Opinion Score）汇总人工评分。BLEU 和 ROUGE 通常比较两段文字。实际还要测用户重画率、每张被接受图片的费用和完成时间 P95。

> **速记 · 文定要求，图定主体，步数换时间，验收看三件事。** 有没有画对、画得好不好、多次生成是否丰富。遇到改图题再加“该保留的有没有变”。

## 6 ｜ English mock interview · Image generation

**Interviewer** — A user says, “Make it play chess.” What do you send to the model?  
**Candidate** — I’d resolve “it” to the previous image, verify access, and pass both the reference image and the new instruction to an editing model.

**Interviewer** — Why choose latent diffusion?  
**Candidate** — It gives us flexible conditioning while doing most of the work in a compressed representation. The trade-off is repeated model calls during sampling.

**Interviewer** — How would you cut latency?  
**Candidate** — I’d separate queue time from sampling time. I’d compare 20 and 30 steps on matched prompts and seeds, then check whether users still recognize the same cat.

**Interviewer** — How would you size the fleet?  
**Candidate** — I’d benchmark completed images per GPU-second at the target resolution, batch size, and quality. I’d size for peak demand and validate tail latency under load.
