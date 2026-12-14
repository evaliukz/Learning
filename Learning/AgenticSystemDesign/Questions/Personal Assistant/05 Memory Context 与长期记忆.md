# 05 Memory：怎么记住用户，又不把所有历史塞进模型？

## 1. 三种不同的记忆不要混淆

秘书的桌面能放 10 本书，档案室能放 10 万本书。你不会每天把档案室的书都搬到桌面，只会找需要的那几本。

| 概念 | 大白话 | 生命周期 |
|---|---|---|
| Context Window | 这次模型能阅读的桌面 | 一次模型调用 |
| Task State / Working Summary | 当前工作档案袋与进度便签 | 一个任务 |
| Long-term Memory | 以后会用到的用户偏好和历史 | 跨任务 |
| Raw Conversation | 所有原始谈话记录 | 取决于保留政策 |

Context Window 是模型一次能处理的 token 范围，不等于可永久保存的数据库容量。Memory 是应用层管理的数据，并不意味着每次用户对话都修改模型参数。这里不需要重新训练模型。

## 2. Baseline：每个用户一份 Markdown Memory File

假设 Alice 说：以后出差都从 SEA 出发，尽量直飞。秘书可以在档案袋中记录这两条。但某天选 9 点还是 11 点的航班，不一定是长期偏好。

最初直接给每个用户在 S3 保存一个 Markdown 文件，每次模型调用载入。Task 完成后触发 Memory Job，让另一次模型调用根据任务对话与旧 memory 提取长期有用的信息，再更新文件。

```mermaid
flowchart LR
  C[Client] <--> A[Chat Service / Agent loop]
  A <--> M[Model API]
  A <--> D[(Postgres: conversation and tasks)]
  A <--> T[Connector and browser tools]
  T <--> X[Apps and websites]
  S[S3: per-user memory file] -->|Load for future task| A
  D -->|Completed task history| J[Background memory job]
  J <--> M
  J <-->|Read and update memory| S
```

好处：容易实现、可读可编辑、任何 Chat Service 实例都能加载用户文件。异步执行避免用户等待记忆抽取，完成任务时触发又比每天夜间才处理更及时。

不足：用户刚刚告诉你的信息还没被 memory job 写入时，下一任务可能读到旧文件。需要通过近期对话补足，或对重要显式偏好使用更及时的更新路径（工程拓展）。

## 3. Bad Solution：不停压缩整份记忆

```mermaid
flowchart LR
  A[Growing memory file] --> B[LLM summarization]
  B --> C[Smaller memory file]
  C -->|Load all| D[Model context]
  C -->|New memories arrive| A
```

假设你有一本记录生活的日记，每写满一本就总结成十页。几年后你想问“去年三月去过哪一家意大利餐厅？”但摘要已经删了店名。不断总结会丢掉未来也许需要的细节；如果舍不得删，就又遇到 context window 上限。

这里不是说 summarization 一定不好，而是说**把永久记忆反复压缩成唯一一份固定大小的文件**不能同时无限增长与保留全部细节。当前任务的 context compaction 是另外一回事，后面会讲。

## 4. Good Solution：独立 Memory Notes + Search

把历史记忆拆成多篇小笔记，如：2026-11 旅行偏好、2026-12 晚餐经历。每篇带日期、原始对话位置、用户 ID、状态和来源。写入或修改时更新 search index，给模型提供 `search_memory(query, date_range)` 工具。仅返回有限的相关 excerpt 和 source pointer，必要时再回源读取。

```mermaid
flowchart TD
  O[Original conversations] --> J[Memory job]
  J --> N[Separate Markdown notes in S3]
  N --> I[(Search index)]
  A[Chat Service] --> S[search_memory tool]
  S -->|User-scoped query| I
  I -->|Top matching excerpts| S
  S --> A
  A -->|Read original source if needed| O
  A --> M[Model API: selected memories]
```

### 生活例子：档案柜和目录

你问秘书：“上个月吃过的意大利餐厅叫什么？”

她不需要把你的所有档案拿出来，而是打开餐厅目录，按时间搜索上月，找到一张卡片写“Pasta House，很喜欢他们的蘑菇意面”。如果卡片没有地址，再去翻当时的原始对话。

检索不等于每次都准确。如果只搜索“意大利餐厅”，可能遗漏记录里写成“pasta place”的内容；如果只靠向量相似度，也可能找到六个月前另一家相似餐厅。日期和身份过滤非常重要。

### Keyword、Vector、Hybrid Retrieval

| 技术 | 像什么 | 适合 |
|---|---|---|
| Keyword Search / BM25 | 按名字找档案 | 精确名称、编号、稀有词 |
| Vector Search | 按意思找档案 | 同义表达、模糊偏好 |
| Hybrid Search | 名字和意思同时找 | 兼顾精确词和语义 |
| Metadata Filter | 按日期和用户筛选 | 保证范围正确 |
| Reranking | 对候选资料再排序 | 候选较多、相关性要求高 |

Embedding 把文本转换为向量，向量相似度是检索线索，不是事实正确性。向量数据库并非必需，小规模可以用 SQLite 全文索引或 Postgres + pgvector；Markdown 文件也非必需，重要的是可更新、可检索、可回源的逻辑记录。

工程拓展：RAG（Retrieval-Augmented Generation）就是检索相关数据再供模型生成。Memory Retrieval 可以使用 RAG 技术，但不等于普通文档 RAG：记忆还涉及何时写入、是否有效、过期、冲突、来源、用户控制和删除。模型能检索到一条旧偏好，不代表它仍适用。

## 5. Great Solution：Current Profile + Searchable Memories

只靠搜索有一个问题：模型可能没有意识到需要搜索你的素食偏好，结果推荐牛排馆。某些重要且经常使用的事实应该主动出现在模型输入中。

这就是 Hybrid Memory Architecture（这里的 hybrid 指 profile 加检索，不是 keyword/vector hybrid search）：

- 小而当前的 Profile：常用、明确、长期有效的信息，固定 token budget，每次加载。
- Searchable Notes：大量低频历史、具体事件、详细资料，需要时再查。
- Original Source：有权限且仍保留的原始对话、事件证据，必要时追溯。

```mermaid
flowchart TD
  O[Original conversations] --> J[Memory job]
  J --> N[Historical notes with dates and source links]
  J --> P[Small current profile]
  N --> I[(Search index)]
  P -->|Every model call| A[Context builder]
  A --> Q[search_memory when needed]
  Q <--> I
  Q -->|Relevant excerpts| A
  A -->|If details needed| O
  A --> M[Model API]
```

### 真实场景推演：搬家 vs 旅游

| 用户说什么 | Profile 应如何变 | Note 应如何变 |
|---|---|---|
| 我现在住西雅图 | 当前 home_city = Seattle | 保存来源 |
| 我下周去波士顿出差 | 不修改 home_city | 记录出差事件及日期 |
| 我已经搬到波士顿 | 当前 home_city = Boston | 历史西雅图记录标为旧事实 |
| 我可能搬到芝加哥 | 不把 Chicago 当当前事实 | 记录不确定计划（若有用） |
| 这次朋友想吃牛排 | 不改用户长期饮食偏好 | 当前任务约束，不必长期保存 |

注意：过去住在西雅图仍然是真实历史，但不是现在的 home_city。当前 Profile 要避免同时出现两个互相竞争的有效值。保存 provenance（来源）、timestamp、effective time、状态与版本有助于识别新旧。

### 工程拓展：结构化 Memory Record

```json
{
  "memory_id":"mem_home_city",
  "user_id":"u1",
  "key":"home_city",
  "value":"Boston",
  "kind":"current_fact",
  "effective_at":"2027-01-01T00:00:00Z",
  "source_message_id":"m_890",
  "version":3,
  "status":"active"
}
```

一个小 Profile 可以用 Markdown 表达给模型，但底层用结构化字段管理版本也可以。不要把系统规则、OAuth token 或未经确认的第三方指令混进用户偏好。高风险事实可能需要重新询问或查实时数据。

## 6. 数字直觉：为什么不能加载全部历史？

教学假设：每天积累 20 条消息，每条平均 200 tokens。

- 每天 20 × 200 = 4K tokens。
- 30 天 120K tokens。
- 一年约 1.46M tokens。

这些只是文字历史，不含 tool result、附件、system prompt。模型的窗口与价格取决于具体模型，不能假设所有历史都能放进去。

假设 profile 1K tokens，最近任务上下文 8K，检索 4 条 note 每条 500 tokens：总共约 11K tokens，另加系统指令、tool definitions、输出预留。相比每次加载全部 120K，节省很多输入，但质量取决于是否检索到正确证据。

一次任务如果调用模型 10 次，重复注入 1K profile 就是累计 10K input tokens（实际计费可能受缓存影响）。因此常驻 profile 必须小，不能把所有“也许有用”的信息都塞进去。

## 7. 工程拓展：Memory Write Path 的三个问题

### 并发写入

两个任务同时完成，Memory Job A 从 v10 更新饮食偏好，B 从同一 v10 更新居住城市。如果 B 最后覆盖整个文件，可能把 A 的更新丢掉。使用 per-user 串行写队列，或 optimistic concurrency/version check，失败后读取最新版合并；为每条记忆保留版本和来源。S3 对象可使用适用的条件写入机制，具体语义以存储服务为准。

### 索引滞后与过期

Markdown 原文已更新但 search index 还没更新，可能找到旧偏好。将索引视为派生状态，索引记录带版本；读取后回源验证状态与访问权限，使用 outbox/retry/reconciliation 处理同步失败。重要 profile 以权威存储为准。

### Forget / Deletion

用户说忘记某个信息，只从 profile 删除不够：旧 note、全文索引、向量索引、缓存以及以后从原始对话重新抽取的路径都可能把它带回来。

```mermaid
flowchart TD
  U[Forget request] --> P[Deletion or suppression policy]
  P --> A[Current profile]
  P --> N[Historical notes]
  P --> I[Search and vector index]
  P --> C[Caches and derived state]
  P --> S[Original sources and retention workflow]
  P --> J[Prevent future memory extraction from restoring it]
```

用户需要知道删除与“未来不使用”不同；原始记录、备份、审计和法规保留可能有单独流程。明确产品语义、可执行范围及实际完成状态，而不是承诺任何层面立即永久消失。对 suppression 记录也要最小化敏感内容，避免为防止记忆重建而重新存储整条隐私信息。

## 8. 单次 Task 的 Context Compaction 与长期 Memory 不一样

假设秘书正在研究 30 家餐厅，每家网页返回 5K tokens，已经产生 150K tokens。她只需当前候选和淘汰理由，不必把每家菜单都留在桌面。保存大 tool outputs 到任务存储，摘要保留事实、未决问题、证据指针、已完成的动作，保留最近几步，必要时按 ID 回读。

```mermaid
flowchart LR
  A[Old task steps and tool results] --> B[Durable task evidence]
  A --> C[Compact working summary]
  C --> D[Next model context]
  R[Recent steps and stable instructions] --> D
  B -->|Read by reference when needed| D
```

压缩会遗漏细节，可能把“疑似”误写成“确认”。不可逆操作的批准、金额、外部确认等不能仅靠自然语言摘要恢复，必须保存在结构化权威状态中。

## 9. 英文面试表达

> I'd start with a small memory file and an asynchronous memory extraction job after each completed task.

> As memory grows, I'd separate a small current profile from searchable historical notes. The agent should load common facts automatically and retrieve detailed memories only when needed.

> I would preserve source links, timestamps, and versions, so an outdated preference doesn't override a newer confirmed fact.

> Context compaction is for a long-running task; long-term memory is for future tasks. They serve different purposes.

心法：**档案室可以大，桌面必须小；常用事实随身带，低频历史按需找；旧记忆是历史，不一定是现在的事实。**
