# 06 ｜ 面试实战，把一条企业 RAG 请求从头讲到尾

[返回速记](README.md) · [总架构](01-System-Design.md) · [向量库](02-Embeddings-and-Vector-DB.md) · [混合检索](03-Chunking-and-Hybrid-Search.md) · [权限](04-Permission-Aware-Retrieval.md) · [上下文](05-Context-and-Prompts.md)

> **题目**　Design a multi-tenant knowledge assistant that answers employee questions using private documents, cites its sources, and respects permission changes.

## 1　第一轮先拿稳基本分

假设这是一场 40 分钟的练习。面试官如果主动改变重点，就跟着新约束调整。下面的时间分配只用来练习节奏。

| 用时 | 白板上画或写什么 | 嘴上重点说什么 |
|---|---|---|
| 0–4 分钟 | 用户、任务、成功与失败 | 第一版是只读问答。答案要有出处，证据不足可澄清或保留结论 |
| 4–8 分钟 | 负载、数据、权限和延迟 | 确认峰值、分块数、更新频率、访问边界、首字和完整答案的目标 |
| 8–15 分钟 | 上面在线请求，下面离线入库 | 源系统给事实和权限，索引负责快速找材料，异步评估负责持续改进 |
| 15–25 分钟 | 两路搜索与授权边界 | 给出实际候选和排名，讲撤权、缓存、父块和兜底 |
| 25–34 分钟 | 上下文预算和输出检查 | 把证据 ID、真实条件、版本和校验放在同一个例子里 |
| 34–40 分钟 | 延迟、质量、成本和失败分支 | 指出最值得压测的假设，给出监控和回滚方式 |

**我的首选方案。** 某个租户内部既有编号查询又有口语描述，先做结构化切块、受权限限制的混合检索和有界重排。若公司现有数据库在真实过滤条件下能达标，先沿用它。到容量和尾延迟达不到要求时，再单独扩展向量服务。

## 2　同一个问题在系统里怎样变化

**用户原话**　「X2 升级后一直报 E417。哪一版开始有这个提示？能清空待同步订单吗？」

| 阶段 | 此时真实持有的内容 | 不能丢的约束 |
|---|---|---|
| 入口 | 租户 A、用户 u17、店员组、只读问答 | 身份来自可信会话，不能靠自报角色 |
| 意图 | 查提示首次出现的版本，查是否允许清空 | 保留 X2、E417 和问句中的条件 |
| 获准候选 | R 发布说明、S 同步手册、M 市场简报、L 其他型号说明 | 经理附件和租户 B 的工单不得进入交给重排器的集合 |
| 关键词榜 | R、M、L | 精确词有帮助，但不代表每条都回答问题 |
| 语义榜 | S、M、R | 口语能找到 S，仍要排除泛文档 |
| RRF 合榜 | R、M、S、L | 先保留足够候选，不能在第二位就截断 |
| 逐对重排 | 假设得到 R、S、M、L | 版本和操作两问都有证据 |
| 最终上下文 | R 的版本句，S 的条件和步骤 | 来源、版本、型号、限定词一起保留 |
| 模型和校验 | 标注出处的两个结论 | 不得虚构已完成设备检查或队列操作 |

**最终可交付的答复**

> X2 从 3.2 版开始用 E417 提示有待同步订单（`RN32#4`）。不要清空待传队列。请先检查连接，若仍未恢复，请联系值班支持（`KB17#2`）。

**如果只拿到 R 呢？**

> 我能确认 X2 从 3.2 版开始显示 E417，表示存在待同步订单（`RN32#4`）。目前没有足够的操作依据确认能否清空队列，建议先联系值班支持核实。

第二份答复仍然帮助了用户。它区分了已确认的事实、未解决的部分和建议，且没有透露任何受限材料是否存在。

## 3　用一次链路追踪回答「慢在哪」

**Trace** 代表一次端到端请求，**Span** 是其中一个带时间的步骤。假设两条检索分支在鉴权后同时启动，向量分支必须先编码才能搜索。计时从 0 开始，以下均为课堂示例。

| 工作 | 起止时间（ms） | 本段耗时 |
|---|---:|---:|
| 入口、身份及权限范围 | 0–30 | 30 |
| 关键词分支 | 30–75 | 45 |
| 向量分支先编码 | 30–55 | 25 |
| 编码后查向量库 | 55–110 | 55 |
| 合榜、去重、权限复查 | 110–130 | 20 |
| Cross-encoder 重排 | 130–210 | 80 |
| 组装与计数 | 210–225 | 15 |
| 模型排队、读输入到首 token | 225–525 | 300 |
| 生成其余内容 | 525–1,425 | 900 |
| 完整结构和依据检查 | 1,425–1,460 | 35 |

**并行分支看关键路径（Critical path）。** 两路合计等待 `max(45, 25 + 55) = 80 ms`。所以从网关收到请求到模型首 token 是 `30 + 80 + 20 + 80 + 15 + 300 = 525 ms`，完整验收是 **1,460 ms**。若必须验完整份 JSON，用户或下游就要等到验收结束。单次请求的 525 ms 不能直接叫 p95。

**追问。** 把关键词搜索从 45 ms 优化到 15 ms，会省 30 ms 吗？这个例子中合并仍要等 80 ms 的向量分支。优先看处在关键路径上的延迟，以及优化后是否会损失证据。

### 一份可用于排查的脱敏记录

以下记录用虚构 ID，保留必要的版本和计数，不保存用户问题全文、整份材料或真实身份信息。审核记录应另做访问隔离。

```json
{
  "trace_id": "demo-017",
  "tenant_ref": "A",
  "principal_ref": "u17",
  "membership_version": 41,
  "policy_version": "access-v9",
  "bundle_id": "support-b17",
  "model_id": "writer-v4",
  "embedding_id": "emb-v1",
  "index_id": "idx-v1",
  "reranker_id": "rank-v3",
  "schema_id": "answer-v2",
  "candidate_counts": {"sparse": 3, "dense": 3, "unique": 4, "packed": 2},
  "evidence_ids": ["RN32#4", "KB17#2"],
  "tokens": {"instructions": 420, "schema": 220, "history": 90, "query": 38, "evidence": 310, "output": 61},
  "retries": 0,
  "time_ms": {"first_model_token": 525, "validated_result": 1460},
  "outcome": "answered"
}
```

两榜各 3 条，R 和 M 重复，所以合并是 4 条。实际输入 `420 + 220 + 90 + 38 + 310 = 1,078` tokens。这里按一条短请求模拟实际用量，预算上限不等于每轮要把窗口装满。

## 4　面试官说「答案质量下降了」，按这张图走

```mermaid
flowchart TD
    A["核对失败样本的身份与时间"] --> B{"当时有可读答案吗"}
    B -->|没有| C["检查是否正确澄清或拒答"]
    B -->|有| D{"证据进了候选吗"}
    D -->|没有| E["查版本、切块、过滤与召回"]
    D -->|有| F{"重排后仍在吗"}
    F -->|没有| G["查合榜、截断点与重排器"]
    F -->|有| H{"模型看全了吗"}
    H -->|没有| I["查去重、预算与上下文裁剪"]
    H -->|看到了| J["查生成、引用与输出校验"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,D,F,H check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class C,E,G,I,J outcome
```

如果出现了未授权内容，优先阻断相关路径并开展受控排查，不能当作普通排序问题继续调参。若投诉集中在某个新版本，先比较同一批输入在稳定版和候选版的中间结果，找到第一个出现分歧的阶段。

## 5　八个高频追问

| 面试官追问 | 两句话回答 |
|---|---|
| 能否全用向量搜索 | 产品号、条款号等要求精确命中，语义相近的型号不一定适用。我会在编号题与口语题上对照 BM25、Dense 和 Hybrid |
| 为什么加了重排还没变好 | 看目标证据是否进入重排池。没有就修入库、切块和召回，有候选再检查排序 |
| 为什么不直接把整章送进模型 | 可能混有不同权限、重复描述和过期版本。先小段定位，再按权限恢复必要的条件 |
| 同一个问题为什么两人答案不同 | 先比较有效权限、时间和来源版本。如果范围不同，答案不同可能正是预期结果 |
| 索引改了，怎么仍能看到旧资料 | 查旧缓存、组成员快照、父块和对话摘要。把「已禁止新读取」和「副本已清理」分别验证 |
| 新向量模型如何无中断切换 | 新建独立索引，追平增删改，影子对照后成对切换编码器与索引。回退也保留当前权限与删除状态 |
| 峰值时哪一步可以降级 | 在测过质量后减少改写分支或缩小重排池，保住授权与必要证据。缺证据就说明缺口 |
| 接入能建工单的 Agent 后多什么 | 增加工具权限、用户确认、持久化状态、幂等操作号和回执检查。模型规划不能替业务系统批准动作 |

## 6　英文模拟面试，约 90 秒

**Interviewer** — How would you design an internal assistant for private company documents?

**Candidate** — I’d start with read-only questions and source-backed answers. I’d clarify who can access each document, how quickly permission changes must take effect, and whether the latency target applies to the first visible text or a fully validated answer.

**Candidate** — Offline, I’d split documents along section and permission boundaries. Each chunk would keep its source ID, revision, and access metadata. I’d build keyword and vector indexes and keep batch embedding work separate from online queries.

**Candidate** — Online, the gateway resolves the user and tenant. Both search branches operate within the authorized scope. Keyword search helps with exact error codes, and vector search helps with paraphrases. I’d fuse their rankings, rerank a small pool, and pick evidence for each part of the question. Before calling the model, I’d reserve output space. Before returning the answer, I’d validate its claims and citations.

**Interviewer** — What if a user loses access in the middle of a conversation?

**Candidate** — I’d recheck access before reusing evidence, including saved summaries. I’d invalidate affected caches and measure revocation lag across replicas. If I can’t verify current permissions, I won’t use the restricted material.

**Interviewer** — How would you know the system is improving?

**Candidate** — I’d measure authorized evidence recall, claim support, task completion, and tail latency by query type. I’d also run cross-tenant and revocation tests on every release.

[返回 20 分钟速记](README.md)
