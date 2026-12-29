# GenAI System Design 基础篇｜学习地图与 20 分钟复习

> **把模型和产品连起来看。** 模型需要把输入变成数字，知道哪些信息彼此相关，再给出用户需要的结果。产品还要决定事实去哪里查、哪些动作能执行，以及这次请求值得等多久。

## 第一次打开，从这里读

| 学习顺序 | 你会弄懂什么 | 读完能自己做的事 |
|---|---|---|
| ① [神经网络与 Attention](01-Neural-Networks-and-Attention.md) | CNN、RNN、Transformer，Q / K / V、Multi-Head、KV Cache | 算一行注意力，写对矩阵形状，估算单条请求占多少缓存 |
| ② [文本、图像、语音与视频](02-Text-Image-Speech-and-Video.md) | Tokenization、Embedding、G2P、TTS、Scene Graph、超分辨率 | 从一句故事描述画出朗读、插图和视频的生成路径 |
| ③ [后训练与推理路由](03-Post-Training-and-Reasoning.md) | SFT、RLHF、DPO、Grounding、Test-Time Compute、Routing | 判断该补资料、改行为、加计算还是调用业务系统 |

**阅读方法**　第一遍先看每节的生活例子和选型表。第二遍只动手算四道题，注意力权重、KV 显存、视频像素、推理并发。第三遍合上笔记，用每篇末尾的英文口述练一次面试。公式里的数字只用于练习，实际系统需要使用目标模型配置和测量数据。

请保留这个目录和 `images` 子目录的相对位置。GitHub 可以展示笔记中的 Mermaid 图和数学公式。若编辑器只显示流程图代码，可以用支持 Mermaid 的 Markdown 预览打开。

---

## 第 0–4 分钟　先画一张能迁移到其他题的图

```mermaid
flowchart TD
    U["用户想得到什么"] --> C{"正确答案依赖什么"}
    C -->|已有完整材料| P["整理输入"]
    C -->|外部知识| R["按权限检索现行资料"]
    C -->|实时业务状态| T["查询权威业务系统"]
    R --> P
    T --> P
    P --> D{"下一步需要什么能力"}
    D -->|规则明确| B["业务代码计算或授权执行"]
    D -->|提取或生成| M["选择模态、模型与计算预算"]
    M --> V["核对内容与依据"]
    B --> K["核验真实业务结果"]
    V --> O["交付并记录指标"]
    K --> O
    classDef source fill:#e7f0ff,stroke:#517bc2,color:#15375e
    class U source
    classDef focus fill:#fff2d8,stroke:#c28223,color:#694008
    class C,D focus
    classDef result fill:#dbf4ee,stroke:#168477,color:#104b43
    class O result
```

把图用在同一款客服产品里。用户问“这单还可以退吗”，事实来自订单和政策。用户说“用两句话念给我听”，需要摘要和语音合成。接着用户说“那帮我退掉”，必须由业务系统核实权限、资格和提交结果。如果一句请求同时包含几项任务，就分步走对应的分支。

**白板开场句**

> I’d start with the user’s expected outcome, identify the source of truth, and decide which steps need a model. Then I’d set quality, latency, and cost targets for each path.

## 第 4–9 分钟　从一个词走到一个答案

| 看到这个词 | 脑子里立刻出现的画面 | 说得更准确一点 |
|---|---|---|
| Tokenization | 切积木 | 按匹配的词表规则切分，词数不一定等于 token 数 |
| Embedding | 按编号查一张表 | ID 对应一串可学习的数，位置不同还要引入顺序信息 |
| CNN / RNN | 滑动的小窗口 / 不断更新的便签 | 前者看局部模式，后者传递历史状态 |
| Q / K / V | 搜索问题、索引卡、书里的内容 | Q 和 K 计算分数，把归一化权重乘上 V |
| Multi-Head | 多组投影并行读 | 标准等宽多头切特征维度，位置数仍保持不变 |
| FFN | 各自加工刚收来的材料 | 逐位置用同一套网络转换特征 |
| Cross-Attention | 一边写译文，一边回看原句 | Q 来自目标端，K 和 V 来自源端 |
| KV Cache | 前文已经做好的卡片 | 以显存换取少做历史位置上的重复计算 |

**两道手算题**

1. 7 个位置，宽度 512，8 个头。每个头处理 7 × 64。权重是 **7 × 7**，输出是 **7 × 64**，拼起来恢复 **7 × 512**。
2. 32 层、8 个 KV 头、每头 64 维、4,096 个 token、每元素 2 字节。K 和 V 都要存，所以单条序列约 **256 MiB**。只把已缓存长度翻倍，显存约 **512 MiB**。

## 第 9–13 分钟　同一个故事，四个验收标准

把“哈士奇坐在红椅上”读出声，然后想象四种产品各会怎样答错。

| 产品 | 错在哪里 | 从哪一层开始查 |
|---|---|---|
| 续写 | 写着写着主角换了 | 输入有没有保留角色设定，上下文是否截断 |
| 朗读 | 把“银行”的“行”念成 xíng | 发音字典、上下文消歧、G2P |
| 配图 | 椅子是白的，狗是红的 | 属性是否连到正确对象，生成结果是否遵守关系 |
| 视频 | 上一帧的哈士奇下一帧变成另一只狗 | 角色条件、时间建模与跨帧一致性 |

**第三道手算题**　5 秒短片以每秒 24 帧播放，共 120 帧。1080p 每帧 2,073,600 个像素位置，整段约 2.49 亿个。宽高一起翻倍，输出像素位置变成四倍。不能据此直接断言推理时间也变成四倍。

## 第 13–17 分钟　判断一条失败样本该怎么修

```mermaid
flowchart TD
    A["拿到一条失败样本"] --> B{"证据正确且完整吗"}
    B -->|否| R["核对检索与截断"]
    B -->|是| C{"失败主要表现在哪"}
    C -->|格式| S["校验或 SFT"]
    C -->|偏好| D["偏好优化"]
    C -->|推断| M["加预算并验证"]
    C -->|执行| T["核对业务记录"]
    C -->|时延| L["分段计时"]
    classDef source fill:#e7f0ff,stroke:#517bc2,color:#15375e
    class A source
    classDef focus fill:#fff2d8,stroke:#c28223,color:#694008
    class B,C focus
    classDef result fill:#dbf4ee,stroke:#168477,color:#104b43
    class R,S,D,M,T,L result
```

| 关键词 | 一句记忆 |
|---|---|
| SFT | 给一份理想答案，让模型学着完成任务 |
| DPO | 给一对回答，直接学哪一个更受偏好 |
| 经典 RLHF | 先用偏好训练评分员，再用得分改进策略 |
| Grounding | 让回答能追到适用且可信的证据 |
| Reasoning Budget | 为值得多算的请求分配额外计算，并限制时间和成本 |

**第四道手算题**　每秒 18 个快请求，各用 1 秒，同时约有 18 个在处理。每秒 2 个慢请求，各用 9 秒，也约有 18 个在处理。慢请求只占流量的 10%，但在此假设下占约一半活跃请求。高峰时要分别保护两条路径。

## 第 17–20 分钟　合上笔记，做一次模拟面试

**题目**　给客服助手增加语音回答和复杂订单分析，现有简单查询不能明显变慢。

| 练习时间 | 能直接讲出来的设计决定 |
|---|---|
| 第 1 分钟 | 政策查现行制度，状态查订单。输出先核实金额、资格和下一步。真正的退款要由业务服务执行 |
| 第 2 分钟 | 规则清楚就直接算，普通解释用标准模型，复杂对账再加推理预算。经核实的文字交给 TTS，重点检查数字和多音字 |
| 第 3 分钟 | 保护快路的并发，慢路有截止时间和退路。分开测事实正确率、首段音频、p99 完成时间和每个已解决工单的成本 |

**最后用英文讲一遍。**

> I’d verify the order and the applicable policy before generating an explanation. Routine lookups would use a fast path. I’d reserve extra reasoning for cases that involve conflicting rules or multiple transactions. Once the response is verified, the speech pipeline can normalize amounts and dates and stream the audio. I’d track factual accuracy, time to first audio, tail latency, and cost per resolved case separately.

**最后只记三句话。**

1. 看模型，先追踪信息如何从一个位置传到另一个位置。
2. 看多模态，先找输出里最不能丢的细节。
3. 看线上系统，先查事实、再选计算量，执行结果以业务记录为准。
