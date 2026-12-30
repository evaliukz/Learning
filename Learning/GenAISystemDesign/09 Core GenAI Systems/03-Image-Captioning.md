# 03 ｜ 看图写话 Image Captioning · 让语言模型只描述看得见的东西

[总览与复习](00-Problem-Solving.md) · [下一篇 · 文字转语音](04-Text-to-Speech.md)

> **先把三件事分清。** 分类给标签“猫”，检测告诉你“猫在哪里”，图像描述要说“一只虎斑猫正看向镜头”。第三件事还要处理物体之间的关系，并且写成自然语言。

![一张虎斑猫照片与一句英文描述](images/caption.png)

假设给相册做一键配文，同时提供给屏幕阅读器使用的替代文字 **Alt Text**。输入是图像、语言和可选长度要求，输出是一两句能被画面支持的文字。互动场景可先约定普通图片在上传完成后 P95 一秒内出短描述，再用压测判断。批量整理历史相册更重视吞吐和单价。

## 1 ｜ 选型先看输出自由度

| 方案 | 适合做什么 | 优点 | 缺点与建议 |
|---|---|---|---|
| 目标检测 + 模板 | 商品种类少，句型固定 | 可控、快、容易验收 | 关系和动作容易漏。封闭场景推荐作基线 |
| 双编码器检索候选句，如 CLIP | 从已有文案挑最相近的一句 | 文案可审核，选择快 | 新场景可能没有正确候选，单独的相似度模型不能自由写句子 |
| BLIP-2 式视觉语言模型 VLM | 开放相册、风格和语言可调 | 复用现成视觉与语言能力，只训练小部分也能适配 | 仍会编造，要做视觉核验。这里推荐 |
| 全量微调多模态模型 | 大量专有标注、明显领域差距 | 可共同调整看图和写作能力 | 成本、回归风险都高，先确认瓶颈再用 |

### 先看一个容易答过头的例子

| 用户上传的图片 | 把注意力放到物体上 |
|---|---|
| ![猫在棋盘后面](images/caption-input.png) | ![猫脸和棋子所在区域被标出](images/caption-control.png) |
| 先从整体确认场景与相对位置 | 再逐个核对猫脸、棋盘和棋子，别把想象加进描述 |

**用户要求**　Describe the image in two sentences.

**合格答案**　A dark, long-haired cat sits behind a chessboard. Light and dark chess pieces stand in front of it.

**看似生动却越界**　“The cat is planning its next winning move.” 一张照片能支持猫、棋盘、棋子和相对位置，无法确认猫的计划或输赢。右图方框帮助人理解局部证据，模型可以直接使用整图特征，未必需要一个独立的检测器。

## 2 ｜ 推荐方案 · BLIP-2 的三位搭档

想象一个看得懂照片的摄影师、一名负责挑重点的编辑和一个擅长写作的记者。摄影师交出许多局部观察，编辑挑出一小叠有用线索，记者把线索写成两句话。编辑如果漏掉棋盘，记者再会写也很难挽救。

```mermaid
flowchart TD
    A["纠正方向并标准化图片"] --> B["视觉编码器 ViT"]
    B --> C["一组局部视觉特征"]
    D["可学习的查询向量"] --> E["Q-Former 读取视觉特征"]
    C --> E
    E --> F["线性投影为语言模型可读的向量"]
    G["指令与语言要求"] --> H["语言模型生成描述"]
    F --> H
    H --> I{"事实与格式通过？"}
    I -->|是| J["返回两句描述"]
    I -->|否| K["收窄描述或标记人工复核"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class I check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J,K outcome
```

1. **Image Encoder 视觉编码器**。CNN 擅长提取局部图案。ViT（Vision Transformer）把图片切成小块 Patch，再让各块相互参考。举例，224 × 224 的图切成 16 × 16 的块，得到 14 × 14 = 196 个图块，另有些模型会加特殊标记。单看一块像毛，合起来才知道是猫。
2. **Q-Former，Querying Transformer**。放入一组可学习向量。向量通过 Cross-Attention 从大量图像特征读取信息。把它们想成负责摘录的若干张便签。它们由训练学会要看什么，没有人预先规定第一张只能找猫。
3. **Projection 投影层**。视觉向量的宽度和语言模型的输入格式未必相同。投影像转接头，把例如 32 个查询输出变成 32 个可供语言模型读取的连续向量。这样语言端少读很多位置，也有可能丢失小字和远处物体。
4. **Language Model 语言生成**。把这些向量作为视觉提示，结合“只说两句”等文字条件生成描述。可用 FLAN-T5 这类编码器—解码器语言模型，或 OPT 这类自回归语言模型。文字条件进语言模型最直观，支持指令感知桥接的变体也能更早影响视觉提取。

**一条有用的追问**　如果图片中小票的金额特别重要，优先增加文字识别 OCR 和字段核验。盲目要求语言模型写得更长，只会给它更多猜数字的机会。

## 3 ｜ 从上传到返回 · 把模型放回系统

```mermaid
flowchart TD
    A["鉴权并接收图片和指令"] --> B["检查格式、像素上限和隐私"]
    B --> C["纠正旋转、缩放与标准化"]
    C --> D{"同一用户有兼容特征缓存？"}
    D -->|命中| E["复用视觉特征"]
    D -->|未命中| F["视觉编码并按需检测对象"]
    E --> G["视觉语言桥接"]
    F --> G
    H["允许的风格、措辞与元数据"] --> I["生成短描述"]
    G --> I
    I --> J["事实、长度和敏感内容校验"]
    J --> K{"可以使用？"}
    K -->|是| L["交付并允许用户修改"]
    K -->|否| M["更保守的描述或人工处理"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class D,K check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class L,M outcome
```

**交互和批处理分开。** 一次上传走网关与负载均衡，模型在 GPU 上预热。批量相册按图片编号排队，失败只重做该张。结果按 `tenant + asset_id + revision + model_version + instruction` 关联，避免上一版图片的描述覆盖新图。

**缓存边界是常考点。** 用户把同一张图从“英文两句”改成“中文一句”，可以复用不依赖指令的图像特征。若模型的某层已融合文字，就只能复用该层以前的结果。键包含访问域、图像内容摘要、裁切与预处理版本、视觉编码器版本。相同图片精确复用可用键值库，需要语义找相似图才考虑向量库。相似的两只猫不能直接共用一句带具体颜色的描述。

| 要增加的能力 | 具体做法 | 边界 |
|---|---|---|
| 场景理解 Scene Understanding | 提取桌面、背景、主体之间的位置 | 不能从“旁边”推断所有权 |
| 元数据与知识检索 | 经权限检查后用商品库校验产品名称 | 元数据可能过期，冲突时不能强行覆盖画面 |
| 个性化 Personalization | 把语言、长短和用途写进指令 | 不凭脸猜身份或敏感属性 |
| 文案精修 Refinement | 删除重复、限定句数、核对主体 | 改写后再做事实与内容检查 |

**例子**　用户喜欢幽默文案，普通相册可以写“棋盘前多了一位毛茸茸的观众”。无障碍替代文字优先提供主体、位置、可见动作。若照片模糊到看不清棋子，就说“猫前面有一块方格板”，必要时注明看不清。

### 用户纠正了描述，系统下一步做什么

```mermaid
flowchart TD
    A["用户把黑猫改成深棕色猫"] --> B["保存该图片的新文案版本"]
    A --> C{"允许用作改进样本？"}
    C -->|否| D["只更新用户自己的记录"]
    C -->|是| E["复核图像、文字与用途"]
    E --> F{"属于哪种纠正？"}
    F -->|表达偏好| G["更新已授权的风格设置"]
    F -->|视觉事实| H["加入错误分析与评测候选"]
    H --> I["离线验证新版本是否减少同类错误"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C,F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class B,D,G,I outcome
```

把“偏好短句”和“把猫认成狗”分开统计。前者可通过提示词解决，后者需要检查图片裁剪、视觉特征或模型能力。用户纠正某一张图，不代表他希望以后所有猫都被描述成同一种颜色。

## 4 ｜ 训练怎么省 · 冻结参数仍然要运行

| 训练路线 | 更新哪些参数 | 优点 | 推荐时机 |
|---|---|---|---|
| 只训桥接层 | Q-Former 与投影层 | 保存通用看图与语言能力，优化器状态小 | 经典 BLIP-2 思路，优先尝试 |
| 解冻部分视觉层 | 桥接层 + 部分或全部视觉编码器 | 可适应特殊图像 | 若经常认不出工业零件，可加标注后评估 |
| 语言侧适配 | 语言模型的少量适配参数 | 改善固定术语或格式 | 已经看对、经常写错时尝试 |

```mermaid
flowchart TD
    A["授权图片和多条人工描述"] --> B["去重、配对检查、相似图同组切分"]
    B --> C["视觉模型提取特征"]
    B --> D["参考描述"]
    C --> E["第一阶段学习图文对应"]
    D --> E
    E --> F["第二阶段把视觉提示接到语言模型"]
    F --> G["预测参考描述中的下一个词"]
    D --> H["比较正确词的预测损失"]
    G --> H
    H --> I["只更新允许训练的模块"]
    I --> J["固定测试集与人工盲评"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J outcome
```

第一阶段用匹配和不匹配的图文对学对应关系，例如分辨“猫在椅子上”和“猫在桌子上”。第二阶段让语言模型根据视觉提示把句子写出来。训练集按图片或近重复组切开，同一张图的五个不同描述不能跨训练和测试集。训练进程各读一份分片，同步更新后保存版本。线上用户改写进入候选反馈库，审核后再用于下一轮。

用一个**假设的变体**做资源题。总参数 4B，视觉侧加桥接共训练 1B，语言侧冻结 3B。冻结表示权重不更新。语言模型仍需前向运行，若损失需要传回桥接层，还要对输入求梯度。不能按 1B 直接估算整个系统的显存和训练时间。假设 1,000 万图文对、全局批量 200，每轮 50,000 步。若整组设备实测每步 0.4 秒，约 5.56 小时一轮，另加评测和存盘。

## 5 ｜ 看容量 · 图片进来，短句出去

![看图写话的容量面板，上传图片占主要网络流量](images/caption-load.png)

假设每天 10 亿次，平均约 11,574 次/秒。每次上传 250 KB，输出 200 字节，按十进制计算。

| 项目 | 结果 | 解释 |
|---|---|---|
| 输入 | 约 23.1 Gbps | 图片上传常比返回文字重得多 |
| 输出 | 约 18.5 Mbps | 图中取整约 19 Mbps，注意单位差一千倍 |
| 存储 | 全存原图再加 25% 约 312.5 TB/天，30 天约 9.375 PB | 若图片已在相册，复用引用可避免再存一份 |
| 权重 | 4B × 2 字节 = 8 GB | 另计图片特征、激活和解码缓存 |
| 副本 | 若一个单卡副本能处理 391 张/秒，均值需 30 个 | 这是面板的假设。若实测只有 25 张/秒，同一均值要 463 个 |

若目标是 1 秒，可先给解码图片和预处理 100 ms、排队 100 ms、视觉和桥接 250 ms、语言生成 400 ms、检查及回传 150 ms。分项是**设计预算**，要再实测端到端 P95。长描述变慢时先限制输出长度，超大图变慢时先看解码和像素数。

## 6 ｜ 评估 · 漏说与乱说要分开算

假设人工标注三件可见物体“猫、棋盘、棋子”。模型说“猫、棋盘、杯子”。说出的三个里有两个正确，Precision = 2/3。该说的三个里覆盖两个，Recall = 2/3。模型若只说“猫”，Precision 变成 100%，Recall 降到 1/3。只要求别说错，系统可能变得过于保守。

| 指标 | 主要回答 | 盲点 |
|---|---|---|
| BLEU | 输出短语有多少和参考相符 | 同义表达可能被低估 |
| ROUGE | 参考的重要文字覆盖多少 | 写得长可能占便宜 |
| CIDEr | 和多位标注者常写的有区分度的内容是否一致 | 要有高质量参考描述 |
| 物体幻觉率、关系准确率 | 有没有凭空写杯子，前后左右是否说反 | 需要足够细的标注 |
| 人工与在线体验 | 是否有用、是否需要编辑、P95 是否达标 | 最好按语言、用途和图像类型拆开 |

> **速记 · 看图块，挑证据，接语言，验事实。** 认错物体查视觉端，遗漏小字查分辨率与 OCR，看对写错查桥接和生成，语句流畅仍要查幻觉。

## 7 ｜ English mock interview · Accessible image captions

**Interviewer** — Why use BLIP-2 for this feature?  
**Candidate** — We need natural captions for unfamiliar scenes. A small bridge lets us reuse a strong image encoder and a language model without updating every weight.

**Interviewer** — What does the bridge do?  
**Candidate** — Learned queries attend to image features. A projection converts the selected information into a short visual prompt the language model can use.

**Interviewer** — What if the user asks for a different style?  
**Candidate** — I’d reuse image features computed before the instruction was introduced. I’d regenerate the caption and check that the style change didn’t add unsupported facts.

**Interviewer** — How do you measure quality?  
**Candidate** — I’d measure object precision and recall, relationship errors, and human usefulness for screen-reader users. I’d track latency and edits separately.
