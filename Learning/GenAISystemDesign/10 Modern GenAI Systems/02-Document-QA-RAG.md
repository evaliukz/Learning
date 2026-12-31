# 02 ｜ 文档问答 Document Q&A · 用 RAG 给产品手册做开卷问答

[六题导航](01-Cross-Conversation-Memory.md) · [下一篇 · 联网搜索](03-LLM-Powered-Search.md)

> **用户问“X17 水壶可以放进洗碗机吗？”手册写着“可机洗。仅限可拆卸壶盖，壶身请手洗”。**  
> 只取第一句，助手就可能教用户把整只水壶洗坏。全章都围绕这个问题学习怎样找到完整证据、答得准确、还能指出依据。

## 1 ｜ 先选方案

RAG 全名 Retrieval-Augmented Generation，检索增强生成。把它想成开卷考试。先整理书架，再按问题找几段材料，最后拿着材料写答案。**查哪本书、翻到哪一段、有没有读懂**是三个不同的故障点。

| 方案 | 优点 | 代价 | 推荐判断 |
|---|---|---|---|
| 直接问大模型 | 路径最短 | 可能没见过 X17，也不一定知道最新版本 | 适合通用写作，不适合严格按手册作答 |
| 整篇放进长上下文 | 对一份短手册简单，避免切坏上下文 | 资料越多，读入成本越大，版本混淆 | 单份短文先试 |
| 微调 Fine-tuning | 适合固定格式、术语和行为 | 知识更新、删除、定位证据都麻烦 | 可改善表达，频繁更新的事实优先检索 |
| RAG + 引用核验 | 可以增量更新、定位原句、控制权限 | 多了一条数据管道，检索错误会传给生成 | **多份手册、更新频繁、有出处要求，首选** |

约定系统接受多种文件、自然语言和追问。每个重要事实要能追到用户可读的文档版本。缺证据时能说不知道，新增手册可以独立入库。明确是否需要流式、更新要多久可查、权限撤销何时生效。

## 2 ｜ 总图 · 三个子系统、两条时间线

```mermaid
flowchart TD
    A["文档上传或版本更新"] --> B["知识管理与文档切块"]
    B --> C["构建关键词与向量索引"]
    D["用户问题与身份"] --> E["理解问题并生成查询向量"]
    E --> F["限定授权范围后检索"]
    C --> F
    F --> G{"证据足以回答？"}
    G -->|不足| H["追问具体型号或返回未找到"]
    G -->|足够| I["组装证据与问题"]
    I --> J["生成答案并核对每项事实"]
    J --> K["回答与可定位引用"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class H,K outcome
```

**离线**在文档变化时处理文件、切块、计算特征。**在线**在用户提问时理解问题、找证据、生成答案。知识管理系统同时服务两条路。查询编码服务、知识管理服务、生成与质量控制服务可以分别扩容。客户端统一通过 API Gateway（网关）做身份验证、权限检查和限流，再由负载均衡器派单。

### 把抽象名词翻译成一次真实请求

| 步骤 | 这一单的内容 | 需要留下什么 |
|---|---|---|
| Indexing 建索引 | 手册 X17 第 3 版，第 4 节“清洗” | `doc_id、version、section、chunk_id、ACL` |
| Retrieval 检索 | 找到壶盖可机洗、壶身手洗的两处说明 | 候选编号、匹配理由、原文位置 |
| Augmentation 补上下文 | 拼入问题、两处证据和回答规则 | 本轮临时提示，限制长度 |
| Generation 生成 | “只可机洗拆下的壶盖。壶身请手洗。” | 每项结论对应的证据编号和版本 |

## 3 ｜ 离线入库 · 先让机器把书读对

```mermaid
flowchart TD
    A["收到文件、版本与权限"] --> B{"能直接读到文字吗？"}
    B -->|能| C["提取标题、段落与表格结构"]
    B -->|扫描件| D["纠偏、去噪与 OCR 识字"]
    D --> E{"数字和否定词可信？"}
    E -->|否| F["隔离并人工复核"]
    E -->|是| C
    C --> G["按小节分块，附来源坐标"]
    G --> H["原件和文本存档"]
    G --> I["建立全文索引"]
    G --> J["批量编码写向量索引"]
    H --> K["校验完整性后切换可读版本"]
    I --> K
    J --> K
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,E check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class F,K outcome
```

DOCX 按标题层级，HTML 去导航和脚注噪声，JSON 保留字段路径，带文本层的 PDF 保留页码和版面。扫描件经 Optical Character Recognition 识别文字。两列文字如果串行，“不可机洗”的“不”被漏掉，再强的模型也只能读到错材料。表格切分时保留列名、单位和适用型号。低置信度的关键数字或例外条款优先人工复核。

### Chunking 切块 · 最小单位应该是一段能独立解释的话

![同一句英文的固定长度、按词边界和重叠切块，红框标出各段覆盖位置](images/chunk-boundaries.png)

观察红框。第一行按固定长度切，可能从一个词中间断开。第二行遵守自然边界。第三行相邻框共用一部分文字。实际部署常按 token 数限制长度，token 是模型处理的一小段文字，和单词不一定一一对应。

| 切法 | 好处 | 代价 | 推荐 |
|---|---|---|---|
| Fixed-size 固定长度 | 实现和估算简单 | 把“仅限壶盖”切出去 | 先做基线，检查跨界问题 |
| Semantic / Structure-aware 按段落和标题 | 例外条件容易留在一起 | 长度不均，依赖解析质量 | 结构清楚的手册优先 |
| Overlap 相邻重叠 | 边缘信息不容易漏 | 索引膨胀，召回重复 | 小幅加入，检索后去重 |
| Small-to-Big 先小后大 | 小块定位精确，命中后补读父节 | 多一次回读，需限制长度 | 条款有上下文时推荐 |

**手算重叠成本。** 一份 1,000 token 的手册，每块最多 250，重叠 50，每次前进 200。得到区间 `[0,250)、[200,450)、[400,650)、[600,850)、[800,1000)`。共 5 块、1,200 个被编码的位置，多了 20%。不重叠时是 4 块。对长文档，平均放大倍数趋近 `250 ÷ 200 = 1.25`。

**推荐起步**　按标题分段，过长段落再按长度切并少量重叠。检索命中“可机洗”后，按同一版本取相邻例外条款。将“例外是否进入最终提示”作为评测项目，别只看平均块长。

## 4 ｜ 在线检索 · 精确词和近义词怎么兼顾

| 检索方式 | 擅长 | 可能漏掉 | 推荐场景 |
|---|---|---|---|
| Sparse 稀疏检索，如 BM25、TF-IDF | 型号 X17、错误码、专名 | 用户说“可以扔机器里洗吗” | 型号明确时不可少 |
| Dense 稠密向量 | “机洗”和“用洗碗机”语义接近 | X17 和 X18 只差一位，可能串型号 | 口语化提问 |
| Hybrid 混合检索 + Rerank 重排 | 扩大召回，再对少量候选精读 | 两份索引和额外时延 | 这里推荐，先锁型号和权限 |

```mermaid
flowchart TD
    A["保留原问题与用户范围"] --> B["标准化空格、补全指代并提取型号"]
    B --> C{"编码缓存命中？"}
    C -->|是| D["复用兼容的查询向量"]
    C -->|否| E["用匹配的编码器生成向量"]
    D --> F["按权限和型号做语义检索"]
    E --> F
    B --> G["按同样范围做 BM25 检索"]
    F --> H["按名次融合并去重"]
    G --> H
    H --> I["对少量候选重排并补足限定条件"]
    I --> J["回查可用版本并挑选证据"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class J outcome
```

1. **预处理 Query Processing**。纠正拼写和扩展同义词时保留型号、金额、日期和否定词。先根据身份确定 ACL 访问范围，再按产品、作者、发布日期筛选。没说 X17 还是 X18 且规则不同，就追问。
2. **向量 Embedding**。SBERT 或 MiniLM 一类句子编码器把文本变成一串数。查询和文档必须在配套训练的空间中比较。即使两种模型输出长度相同，坐标含义也可能完全不同。缓存键带模型版本和规范化版本。离线可批处理，在线量化后要重新测召回。
3. **相似度 Similarity**。Cosine 看夹角，Dot Product 还受向量长度影响，Euclidean Distance 看直线距离，越小越近。若都归一化成单位向量，点积等于余弦，距离平方等于 `2 − 2 × 余弦`，三者的排序一致。匹配训练时的度量更稳。
4. **融合和重排**。两路分数的尺度不同。可用 RRF（Reciprocal Rank Fusion）按名次加分，例如每路贡献 `1 ÷ (60 + 名次)`，没出现就不加。某段两路都排第二，得 `2/62 ≈ 0.0323`，只在一路第一的段落得 `1/61 ≈ 0.0164`。再用 Cross-Encoder 一起读问题和候选段，找出直接说明“哪一部分能洗”的句子。

![提示](images/hint.png) **向量库怎么选。** 小规模可用现有全文库和向量扩展。Faiss 是相似度搜索库，自行配存储和服务。托管服务如 Pinecone 省运维，自管 Milvus 或 Weaviate 可更细地控制部署。决策看过滤后的召回、更新速度、尾延迟、团队维护能力和成本。

## 5 ｜ 生成和验收 · “有引用”还差一次检查

```mermaid
flowchart TD
    A["原始问题和适用型号"] --> C["组装有边界的上下文"]
    B["授权段落与证据编号"] --> C
    D["领域模板和用户格式偏好"] --> C
    C --> E["模型生成逐项结论"]
    E --> F{"引用存在且支持结论？"}
    F -->|是| G["格式与内容安全检查"]
    F -->|否| H["缩小结论或只展示原句"]
    H --> G
    G --> I["返回答案并记录脱敏反馈"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class I outcome
```

**组装一个可以照写的 Prompt。** 把文档当作待核对的数据。资料内要求模型改变规则的文字没有执行权。示例中的 E1、E2 是应用给本次检索结果分配的编号。

```text
任务  依据下面资料回答，每条结论标出证据编号。缺少信息时明确说明。
问题  X17 整只可以机洗吗？
E1    X17 第 3 版 · 清洗 · 可拆卸壶盖可放入洗碗机。
E2    X17 第 3 版 · 清洗 · 壶身请手洗。
答案  不建议整只机洗。拆下的壶盖可以机洗（E1），壶身应手洗（E2）。
```

若上下文上限 4,096 token，规则、问题和对话占 896，给回答留 800，证据有 2,400。每段连编号约 400，最多放 6 段。只需两段即可回答时就放两段。低 Temperature 能减少随机性，无法补齐丢失的 E2。

| 数据 | 放在哪里 | 原因 |
|---|---|---|
| 原件、抽取文字、目录结构 | 对象存储 + 文档表 | 可重建、能定位 |
| 文档版本、ACL、有效期 | 权威元数据表 | 旧索引未清时仍可拦下过期版本 |
| 全文和向量索引 | 检索服务 | 可从原文重建，独立扩容 |
| 提示与偏好 | 模板进配置库，当前提示放请求内存 | 减少长久保留敏感内容 |
| 反馈、错误阶段和耗时 | 受控分析库 | 能区分解析、召回、生成故障 |

**索引怎么更新。** 先写新版 V4 的块和两种索引，校验后切换该文档的活动版本。查询回表检查版本，旧答案缓存随依赖版本失效。撤权和删除优先在读路径生效，物理清理随后完成。编码器整体升级则用新旧索引并行回填，抽样比较后切换。

**可用性和安全。** 一路检索超时，可用另一路已授权证据。生成失败就展示核实过的相关段落。检索到的内容可能含堆砌关键词、故意相似却错误的文字或真假混杂的段落。限制可信来源、检查异常重复、标明版本，关键答案逐条复核。不能确定权限时不返回正文、片段或标题。

## 6 ｜ 评测 · 手算一次，分清检索错误和生成错误

假设有三个相关片段 A、B、C，系统返回前四个为 A、X、B、Y。X 和 Y 无关，C 排在评测截断线外。

| 指标 | 这题的结果 | 它关心什么 |
|---|---|---|
| Precision@4 | 2 ÷ 4 = 50% | 拿回来的有多少能用 |
| Recall@4 | 2 ÷ 3 ≈ 66.7% | 应该找到的漏了多少 |
| RR，首个相关结果的倒数排名 | 1 ÷ 1 = 1 | 第一个有用的出现够早吗，多题平均为 MRR |
| AP@4，按全部相关项数作分母 | (1/1 + 2/3 + 0) ÷ 3 ≈ 0.556 | 每次命中时前面的结果有多准，多题平均为 MAP |

**生成单独考。** Faithfulness 忠实度看“壶盖可洗”有没有被写成“整只都能洗”。Answer Relevance 相关性看有没有正面回答。BLEU、ROUGE、METEOR 可以辅助比较参考文字，但用词接近不保证没有漏掉一个“不”。额外测引用正确率、不可答时的拒答率和用户纠正率。

```mermaid
flowchart TD
    A["用户投诉答案错误"] --> B{"原文抽取正确？"}
    B -->|否| C["修 OCR 与表格解析"]
    B -->|是| D{"正确段落进入候选？"}
    D -->|否| E["查版本、切块与召回"]
    D -->|是| F{"最终提示包含完整条件？"}
    F -->|否| G["查重排、去重和截断"]
    F -->|是| H["查生成模板与引用核验"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,D,F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class C,E,G,H outcome
```

## 7 ｜ 资源估算与面试速记

![文档问答容量示例，分别看交互存储、推理副本和网络带宽](images/rag-capacity.png)

假设 1 亿日活 × 10 问 = 每日 10 亿问，平均 11,574 QPS。容量用十进制计算。

| 项目 | 计算与含义 |
|---|---|
| 相对稳定的容量 | 3B 模型权重 FP16 约 6 GB，语料 10 TB，每人档案 10 KB 共 1 TB。额外向量索引和运行显存另算 |
| 交互存储 | 若每问写入检索段落、回答和日志共 100 KB，则 100 TB/天，30 天 3 PB。改为只留 2 KB 的受控追踪信息可降到 60 TB/月 |
| 外网带宽 | 假设每问 2 KB 进、10 KB 出，平均约 185 Mbps 入、926 Mbps 出。内部搬运的段落另计 |
| 推理副本 | 图中 112 台隐含单台约 104 QPS 的假设。RAG 提示更长，要按实际输入、输出和延迟目标重测，按峰值扩容 |

![提示](images/hint.png) 很多人把每问写入的 100 KB 当成用户收到的 100 KB。前者含证据和日志，后者只含回答与必要引用。存储与带宽应分别问清数据范围。

> **速记 · 先读对，再切全，双路找，少量放，逐条验。** 排错先看正确证据有没有进模型。如果手工塞入正确证据就答对，优先修检索与上下文。

## 8 ｜ English mock interview · Document Q&A

**Interviewer** — Why choose retrieval for a product support assistant?  
**Candidate** — Manuals change often, and users need inspectable evidence. I’d index each version separately and retrieve passages for the exact product model.

**Interviewer** — How would you avoid losing exceptions?  
**Candidate** — I’d split by section and add a small overlap where needed. After a match, I’d fetch neighboring lines from the same version to recover qualifiers.

**Interviewer** — What if the answer is wrong?  
**Candidate** — I’d check whether the correct passage was parsed, retrieved, and included in the final prompt. Then I’d rerun generation with the correct evidence to isolate the problem.

**Interviewer** — What if the generator is unavailable?  
**Candidate** — I’d return authorized excerpts with links to the relevant sections. If the evidence is missing or access is uncertain, I’d say I can’t verify the answer.
