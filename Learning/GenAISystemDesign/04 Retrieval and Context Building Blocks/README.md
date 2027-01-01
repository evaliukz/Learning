# GenAI 系统设计入门 ｜ 企业 RAG 从检索到回答

> **一句话记住 RAG。** 把它想成开卷考试。先确认可以翻哪些书，再找对页、抄全条件、写出答案，最后核对每条结论有没有依据。

**RAG（Retrieval-Augmented Generation，检索增强生成）** 让大语言模型在回答之前，先拿到这次问题需要的资料。整套笔记用一家虚构奶茶连锁店做例子。店员小林问「X2 收银机升级后报 E417，哪一版开始有这个提示？能清空待同步订单吗？」

这句话里藏着两道题。第一道靠发布说明查版本，第二道靠操作手册查限制。只搜到错误码，答不完整。把经理专用附件也交给店员助手，又超出了权限。

## 先选一条阅读路线

| 打开笔记 | 初学时重点看 | 面试时可以回答 |
|---|---|---|
| [01　系统全貌与在线、离线分工](01-System-Design.md) | 找资料、组织证据、生成、检查分别由谁负责 | 同一套架构怎样用在知识库、客服 Copilot 和 Agent |
| [02　Embedding 服务与向量数据库](02-Embeddings-and-Vector-DB.md) | 用坐标找邻居、分片合并、换新模型 | HNSW、IVF、PQ 怎么选，五千万条向量如何省内存 |
| [03　切块、混合检索与重排](03-Chunking-and-Hybrid-Search.md) | 读维恩图，亲手把两张榜合并 | 为什么搜到关键词仍会答错，哪一步值得加重排 |
| [04　多租户、权限与撤权](04-Permission-Aware-Retrieval.md) | 拿员工调岗的时间线理解分布式一致性 | 为什么缓存命中也要复核，怎么验证撤权 |
| [05　上下文组装与 Prompt 管理](05-Context-and-Prompts.md) | 分配 10,000 个 token，挽救被截断的 JSON | 长记忆、版本发布、有限重试和回滚 |
| [06　综合案例与英文模拟面试](06-Case-and-Interview.md) | 看同一条请求的候选、耗时、脱敏追踪和答案 | 设计一套企业助手，接住八个常见追问 |

第一次学可以按 **01、03、05** 走完一条问答，再读 **02、04** 深入数据库和权限，最后用 **06** 模拟面试。这个顺序只用于学习，真实系统从入库和请求入口就要控制权限。

完整解压后，保留 `images` 文件夹，用支持 Mermaid 的 Markdown 预览器打开。流程图中的条件分支可以沿箭头逐条练习。示例的设备、文档编号、业务数据和阈值均为教学假设。

---

## 20 分钟面试速记

### 0–4 分钟 ｜ 白板上先画一张通用图

```mermaid
flowchart LR
    A["文档、版本与权限"] --> B["离线解析，按权限与结构切块"]
    B --> C["关键词索引"]
    B --> D["向量编码与索引"]
    E["用户问题"] --> F["在线验身份与权限"]
    F --> G["查精确词"]
    F --> H["查相近语义"]
    C --> G
    D --> H
    G --> I["合榜、复核权限、重排"]
    H --> I
    I --> J{"必要证据齐吗"}
    J -->|齐| K["预留输出，组装证据"]
    J -->|缺| L["回答已知部分或澄清"]
    K --> M["生成并核对引用和格式"]
    M --> N["交付或安全回退"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class L,N outcome
```

**画图时说两条线。** 离线流程负责「书如何到架上」，在线流程负责「人来借时如何找」。再补后台抽样评估、删除和撤权传播。用户只问制度，画到答复就够了。要查订单当前状态，接业务 API。真要修改数据，再加动作权限、确认、幂等与回执。

**英文开场。** “I’ll separate offline indexing from online serving. I’ll apply the same access policy to both retrieval branches and build answers only from authorized evidence.”

### 4–8 分钟 ｜ 把五个动词和五种故障配对

| 动作 | English | 小林的例子 | 失败时先修 |
|---|---|---|---|
| 切 | Chunking | 「有待同步订单」要和「保留队列」放在一起 | 按标题、段落切，保留适用条件 |
| 找 | Retrieval | E417 靠关键词，「订单卡住」靠语义 | 关键词和向量并行，核对授权范围 |
| 排 | Fusion & Reranking | 把真正讲处理办法的手册排到市场简报前面 | 分数不可比就先按名次融合，再用问题和段落一起打分 |
| 装 | Context assembly | 一段讲版本，一段讲操作，各带一个来源 | 先保留输出空间，再去重、补条件 |
| 验 | Validation | 两个结论各有依据，没虚构已操作 | 查身份、出处、事实和格式，缺依据时停止猜测 |

权限贯穿五个动作。只检查最后输出，可能已经让无关人员的资料进入模型、缓存和日志。

**一分钟手算。** 真正需要的资料只有 R 与 S。关键词榜给 R、M、L，语义榜给 S、M、R。按名次融合后为 R、M、S、L。前三名已经找齐两份证据，Recall@3 是 100%。前两名只有 R 有用，Precision@2 是 50%。如果重排把 S 提到第二，前两名就都有效。**先确保入围，再争取排前。**

### 8–12 分钟 ｜ 记住三个容易混淆的选择

| 选择 | 适合的做法 | 一句话理由 |
|---|---|---|
| 小库和大库 | 小库或很小的获准子集试 Exact，大库压测 ANN | 逐条算距离很准，规模大时太贵 |
| 搜索速度和内存 | 内存充足优先试 HNSW，规模大且内存紧对比 IVF 加 PQ | 图上走、分区找、压缩存，可以组合 |
| 找不到和排不准 | 候选里没有正确资料，查切块和召回。候选里有却没送进模型，查排名和预算 | 重排器只能处理它见过的内容 |

**两个同名指标。** ANN Recall 看近似搜索找回了多少精确近邻。Evidence Recall 看找回了多少真正能解题的获准材料。即使第一个很高，第二个也可能很低。

**三句英文。**

- “I’d use exact search as a baseline and benchmark ANN under realistic permission filters.”
- “I’d start with hybrid retrieval because exact codes and natural-language descriptions fail in different ways.”
- “I’d rerank a bounded candidate pool and check coverage of each subquestion.”

### 12–16 分钟 ｜ 面试官开始追问权限和记忆

| 突然改变的条件 | 当场回答 |
|---|---|
| 经理刚问过同一句，店员能直接拿缓存吗 | 先核对当前租户、身份和来源权限。相同文字不保证可读材料相同 |
| 员工调岗后，文档 ACL 没变化 | 用户组关系也会改变权限。旧缓存、父块和摘要都要核验，不能只看文档版本 |
| 全库最相似的二十条用户都无权看 | 在授权集合内检索。获准子集很小时可直接精确查，不能为了凑数放宽权限 |
| 权限服务暂时不可用 | 对不能确认权限的内容停止读取，提示暂时无法核实 |
| 模型每次写到一半就丢了 JSON 右括号 | 看窗口和输出上限，先给答案留位置，减少重复历史与证据，最后做结构和内容校验 |

**预算口算。** 10,000 个 token 的窗口，预留 1,500 输出，输入最多 8,500。已经拼了 10,300 的输入，就要减 1,800。限制要按整个请求计算，包括工具和消息格式。

**权限口述。** “A cached answer can outlive a permission grant. I recheck access before reuse, invalidate derived content after revocation, and verify the result with negative tests.”

### 16–20 分钟 ｜ 遮住答案讲一遍

**第一分钟**，画出上下两条路径。**第二分钟**，拿 E417 解释混合检索与重排。**第三分钟**，说清撤权后还要处理哪些副本。**最后一分钟**，挑一个故障，讲你要查哪些数据。

| 现场症状 | 优先查看 |
|---|---|
| 昨天改了规则，今天仍答旧版 | 来源版本、索引更新延迟、缓存与会话摘要 |
| 搜得准但生成慢 | 关键路径、重排候选数、分段 token 量、模型队列与首字延迟 |
| 调高检索数量反而变差 | 重复率、冲突段落和被裁掉的关键条件 |
| 发布后格式错误突然上升 | Prompt 包、模型、Schema、输出上限和解析器版本 |
| 一组人的空结果率突然升高 | 组关系同步、过滤范围、分片状态及过滤后候选数 |

**面试收尾。** “I’d measure authorized evidence recall, citation support, task success, p95 latency, and cost per request. I’d verify tenant isolation and revocation separately. A good average quality score can hide a serious access-control failure.”

[开始第一篇](01-System-Design.md) · [直接练完整面试](06-Case-and-Interview.md)
