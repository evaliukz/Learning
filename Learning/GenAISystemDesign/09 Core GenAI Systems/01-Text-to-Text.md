# 01 ｜ 文生文 Text-to-Text · 设计一个能接住追问的聊天助手

[总览与复习](00-Problem-Solving.md) · [下一篇 · 文生图](02-Text-to-Image.md)

> **先记一句。对话系统负责把这一轮的题目补完整，语言模型负责接着往下写。**  
> 你问“瑞士的首都是什么？”助手答“伯尔尼”。你再问“那日本呢？”能不能答“东京”，取决于系统有没有把上一轮的“首都”带回来。

## 1 ｜ 先定目标，再选模型

第一版支持多轮问答、按偏好调整表达、逐段显示、随时停止。对实时问题可以查工具，对无依据的问题允许说不知道。开场先确认历史能否跨会话保存、敏感信息能否外发、首字多久要出现，以及高峰流量。模型规模要等这几项明确才好选。

| 方案 | 优点 | 代价 | 推荐条件 |
|---|---|---|---|
| 大模型托管 API | 上线快，复杂问题通常有更高上限 | 每次调用付费，有数据边界和配额 | 先建质量基线，流量不确定时好用 |
| 自托管小模型，如 Llama 3.2 3B | 权重小、版本可控，适合重复任务 | 要运维，复杂推理可能答不好 | 这里假设内网、短问答为主，优先验证 |
| 小模型主答 + 大模型路由 Routing | 把预算留给难题 | 路由会错，两次串行调用会拖长尾 | 确认难题集中且允许调用第二模型后再加 |

**推荐起点**　先用一套代表性对话比较成功率和成本。假设小模型在内网任务通过验收，就让它走主路。涉及实时事实时查工具，复杂问题才升级。不能外发的请求只能转批准的内部模型或人工。

### 一次请求怎么走

```mermaid
flowchart TD
    A["消息、会话号、轮次号"] --> B["网关鉴权、限流与敏感信息处理"]
    B --> C["读最近对话并补全问题"]
    C --> D{"需要哪类信息？"}
    D -->|续聊| E["选取历史和授权偏好"]
    D -->|实时事实| F["调用获准的查询工具"]
    D -->|内部资料| G["按权限检索知识库"]
    E --> H["组装有限长度的 Prompt"]
    F --> H
    G --> H
    H --> I["模型服务分批推理"]
    I --> J{"输出片段检查通过？"}
    J -->|是| K["发送并记录轮次状态"]
    J -->|否| L["停止输出并安全收尾"]
    M["版本仓库与模型加载器"] -.-> I
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class D,J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K,L outcome
```

1. **理解 NLU，Natural Language Understanding**。把“伦敦明天天气如何”拆成意图 `查天气`、地点实体 `London`、时间实体 `tomorrow`。还要把“明天”按相应时区落到日期。“真盼着伦敦明天出太阳”带正向情绪 Sentiment，本身不能证明明天晴。
2. **管理对话 Dialogue Management**。收到“那日本呢”先查上一轮问的是什么。若刚才同时聊过人口和首都，追问要哪一项。发送消息带 `conversation_id + turn_id`，重试同一轮时返回已有状态，避免产生两份回复。
3. **组织答案 NLG，Natural Language Generation**。例如“地球是恒星吗”，问答场景答“地球是行星”。给孩子讲故事可以多加一句“它绕着太阳跑”。风格影响表达，事实保持一致。
4. **发布与保护**。负载均衡器把请求送到有容量的实例。模型加载器从仓库取指定版本，预热后再接流量。分段审核需要保留前后文，敏感场景整段过审再发。用户点停止要把取消信号送到推理服务，及时释放显存。

### 口头推演 · 同一句“那日本呢”，为什么不能只做语义匹配

```mermaid
flowchart TD
    A["收到追问「那日本呢」"] --> B["抽取地点实体 Japan"]
    B --> C{"上一轮讨论什么？"}
    C -->|首都| D["补成询问日本首都"]
    C -->|天气| E["补成询问日本的天气"]
    C -->|上下文不清| F["先问用户要查什么"]
    D --> G["核对事实后回答东京"]
    E --> H{"城市和日期明确吗？"}
    H -->|否| I["确认城市与日期"]
    H -->|是| J["查天气工具再回答"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C,H check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class F,G,I,J outcome
```

这也解释了为什么不能只用新消息作回复缓存的键。同一段文字在两段对话里，连要调用的服务都可能不同。

## 2 ｜ 三种“记住”容易混

想象每次轮班都换一名客服。桌面便签记着这通电话说过什么，客户档案写着偏好，店内手册写着退货规则。只把三样里与当前问题有关的部分交给接班人。

| 信息 | 放在哪里 | 读取规则与风险 |
|---|---|---|
| 最近几轮 Session | 持久消息表 + Redis 热缓存 | 按会话、轮次排序，缓存过期可从表恢复 |
| 长期偏好 Long-term Memory | 结构化档案，必要时用向量索引找相关记忆 | 用户可查看、更新、删除，旧摘要可能失真 |
| 业务知识 Knowledge Base | 文档库 + 关键词或向量索引 | 带权限、有效期和版本，不能拿个人偏好替代制度 |
| 模型内部临时状态 KV Cache | 当前推理实例的显存 | 加速生成，随请求结束回收，不能当持久对话库 |

```mermaid
flowchart TD
    A["当前提问"] --> B["确认用户和会话范围"]
    B --> C["读取最近轮次"]
    B --> D{"允许跨会话记忆？"}
    D -->|是| E["检索用户档案和相关摘要"]
    D -->|否| F["仅用本轮与本会话"]
    C --> G["按相关性和时效分配上下文"]
    E --> G
    F --> G
    G --> H["预留答案空间后生成"]
    H --> I{"值得长期记住且获授权？"}
    I -->|是| J["去重并更新可删除的偏好"]
    I -->|否| K["保持会话范围"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class D,I check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J,K outcome
```

**上下文预算实操**　假设窗口共 4,096 token。预留 600 给输出，系统规则与当前问题占 496，剩 3,000。最近对话用 1,200，证据最多 1,800。超长就先移除不相关历史，保留当前问题中的数字、否定词和明确更正。

**缓存哪一步最稳。** Embedding 是用来比较语义的数字向量。重复句子可按规范化文本和编码器版本缓存向量，用 LRU 优先淘汰最久未访问的条目。缓存整段回答更危险，“我的余额是多少”对两人几乎完全相同。只对公开、稳定且版本明确的问答考虑复用最终答案。敏感或带时效的请求绕开它。

## 3 ｜ 模型里面发生什么 · 一次只决定下一个 token

一本填空练习册中，每道题都让你读前文，猜紧接着的一个小片段。答案填进去后，下一题又多了一个已知条件。这种循环叫 **Autoregressive 自回归**。

```mermaid
flowchart TD
    A["Tokenizer 把文字切成编号"] --> B["查词向量 Embedding"]
    B --> C["进入一层 Transformer"]
    C --> D["RMSNorm 与带位置的因果注意力"]
    C --> E["第一次残差相加"]
    D --> E
    E --> F["RMSNorm 与门控前馈网络"]
    E --> G["第二次残差相加"]
    F --> G
    G -->|还有下一层| C
    G -->|最后一层| H["归一化与词表打分"]
    H --> I{"选出的 token 是结束符或已到上限？"}
    I -->|否| J["输出新 token 并更新缓存"]
    J --> B
    I -->|是| K["结束本轮"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class I check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

以 Llama 3.2 3B 的结构帮助读图。记清每步用途比背维度有用。

| 部件 | 在做什么 | 为什么影响系统 |
|---|---|---|
| Tokenizer + Embedding | 约 128,256 个词表项，编号映射为 3,072 维向量 | 不同语言相同字数可能消耗不同 token |
| 28 层 Decoder-only Transformer | 每层先向前文找线索，再加工信息 | 层数和上下文影响计算与缓存 |
| Causal Mask + RoPE | 遮住将来位置，用旋转位置编码表达相对顺序 | “猫追狗”和“狗追猫”顺序不同 |
| Grouped-Query Attention，GQA | 多个查询头共享一组 Key 与 Value | 保留多种提问角度，减少 KV 存储 |
| RMSNorm + Residual | 调整数值尺度，并把原信号加回去 | 多层传递时保留原信息 |
| SwiGLU 前馈层 | 两路投影到 8,192 维，其中一路经 SiLU 当门，再逐元素相乘并投回 | 每个位置都能对刚读到的内容再加工 |
| LM Head | 把向量投到词表，得到未归一化打分 Logits | 可选最高分，或按温度采样，直至 EOS |

**首字慢和后面慢要分开诊断。** Prefill 一次处理已知输入，存下每层的键和值。Decode 每步只处理新位置，仍要读取有关的历史 KV。像查阅已经做过的摘录，省掉重新做摘录的时间，摘录越多翻阅也越贵。

| 现象 | 先看 | 优先尝试 | 代价 |
|---|---|---|---|
| 首字慢 TTFT（Time to First Token） | 排队、工具、输入长度和 Prefill | 精简历史、复用安全公共前缀 | 过度截断会丢证据 |
| 每个 token 慢 TPOT（Time per Output Token） | 活跃序列数、KV 占用、读显存压力 | 限长、调并发和连续批处理 | 并发太小会降低吞吐 |
| 整体完成慢 | 输出 token 数 | 限制冗长回答，提供继续生成 | 可能截断必要步骤 |

## 4 ｜ 真需要训练时 · 先修数据，再加算力

预训练用大量连续文本预测下一 token。监督微调 SFT 用“问题、理想回答”配对，常把问题部分的损失遮掉，让模型重点学怎么答。仅有一份业务手册时，先做检索更新知识。

```mermaid
flowchart TD
    A["获准的文本与问答对"] --> B["去重、去敏、统一格式"]
    B --> C["按来源分开训练、验证和测试"]
    C --> D{"训练集有什么问题？"}
    D -->|稀有主题太少| E["补真实例或审核合成例"]
    D -->|重复主题太多| F["下采样高频样本"]
    D -->|含有害或错误标签| G["过滤或人工改写"]
    E --> H["分词并保存训练分片"]
    F --> H
    G --> H
    H --> I["多卡训练并同步梯度"]
    I --> J["验证选版本再做独立测试"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class D check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J outcome
```

比如主题 A 有两条，B、C 各一条。可以只保留一条重复的 A，或给 B、C 各补一条经核验的新例。若 A 的两条覆盖不同情境就不该盲删。再按人群、语言、情绪检查，避免把方言误当低质。用户反馈先进入审核队列，不能收到差评就直接改模型。

### 训练用样本和在线检索用向量怎么分开

```mermaid
flowchart TD
    A["清洗好的授权文本"] --> B{"这份数据的用途？"}
    B -->|训练| C["分词并写成数据分片"]
    C --> D["各训练进程读取不同批次"]
    D --> E["同步梯度与保存检查点"]
    B -->|检索| F["切块、编码并保留访问权限"]
    F --> G["构建向量和关键词索引"]
    H["线上查询"] --> I["找相关段落"]
    G --> I
    I --> J["把证据放进当前输入"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class E,J outcome
```

**训练数据和检索数据分开算。** 假设 50 GB 内有 2 亿短样本，平均每条约 250 字节。若另做语义索引，每条清洗 1 ms、向量化 1 ms、写入 0.1 ms，串行共 420,000 秒，约 116.7 小时。训练通常读分词后的分片，无须把每个训练样本都写进向量库。

另一组独立算例，假设 3B 稠密模型全量训练累计见到 2,000 亿 token，单卡有效速度假设为 156 TFLOP/s。`6 × 3×10⁹ × 2×10¹¹ ÷ (156×10¹²)` 约为 267 天，32 卡完美线性扩展约 8.35 天。实际需计通信、存盘和验证。学习率控制一步改多少，Batch Size 控制一次看多少样本，Epoch 表示完整看几遍数据。验证损失变差时不要机械增加轮数。

## 5 ｜ 容量和验收 · 先算流量，再看 token

以 1 亿日活、每人每天 10 次为练习。日量 10 亿次，平均约 11,574 QPS。使用十进制单位。

| 项目 | 算例 | 面试提醒 |
|---|---|---|
| 权重与档案 | 3B × FP16 的 2 字节 = 6 GB。1 亿份 10 KB 档案约 1 TB | 6 GB 还没包括 KV、激活和运行空间 |
| 每日存储 | 每次只留 2 KB 摘要，再加 25% 开销，约 2.5 TB/天，30 天 75 TB | 全文保留要重算 |
| 平均带宽 | 2 KB 进、10 KB 出，约 185 Mbps 入、926 Mbps 出 | 网络输出和存储摘要大小不同 |
| 每秒生成 | 若平均输出 300 token，约需 347 万输出 token/s | 还要单独看输入量与高峰 |
| 推理副本 | 假如代表性负载下实测每副本 104 QPS，平均需 112 个 | 若实测 18 QPS，用未取整的 11,574.07 除以 18，约 643.004，向上取整 644 个，另计峰值和容灾 |

离线用 **Cross-entropy** 衡量正确 token 得分，**Perplexity** 可理解成模型下一步有多犹豫，比较时要统一分词与数据。BLEU 偏向短语匹配精度，ROUGE 常看参考内容覆盖。开放对话有多种好答案，补测人工偏好、事实正确、多轮指代、拒答和越权。线上跟踪首字 P95、每次成功会话费用与用户纠正率。

**考前反例**　缓存命中率涨了，用户却收到别人偏爱的风格。立刻隔离或停用该缓存，检查租户、身份、会话和个性化版本是否进入键，清理旧数据并回放两名用户交叉请求。

> **速记 · 补上文，查事实，控长度，逐字出，分段验。** 慢在第一个字，先看排队和读题。慢在后面，先看生成和显存。

## 6 ｜ English mock interview · Conversational assistant

**Interviewer** — How would you handle “What about Japan?”  
**Candidate** — I’d read the latest turns in the same session and resolve the missing subject. If the last question was about capitals, I’d answer Tokyo.

**Interviewer** — Would you put all previous messages in the prompt?  
**Candidate** — I’d keep recent turns and retrieve only relevant, authorized memories. I’d reserve space for the answer and prioritize explicit corrections over older summaries.

**Interviewer** — The first token is slow. What would you inspect?  
**Candidate** — I’d break down queueing, retrieval, tool calls, and prefill. If long prompts dominate, I’d trim irrelevant history and check multi-turn accuracy again.

**Interviewer** — What would stop a rollout?  
**Candidate** — Any cross-user disclosure would stop it. I’d also compare task success, first-token latency, and cost per successful conversation against the previous version.
