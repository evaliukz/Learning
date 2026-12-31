# 04 ｜ 企业统一查询 Unified Query Engine · 一次搜邮件、聊天、文档和日历

[六题导航](01-Cross-Conversation-Memory.md) · [对照 · 联网搜索](03-LLM-Powered-Search.md) · [下一篇 · 代码助手](05-AI-Code-Assistant.md)

> **产品经理问“周二评审后，Phoenix 项目的发布时间到底改成哪天了？”**  
> 群聊有人提议周五，文档还是周四，审批邮件批准下周一，日历也移到下周一。搜索必须分清“有人建议”和“已经批准”，还得保证提问人有权看见用来回答的每条信息。

像公司前台帮你找资料。前台有各部门的目录，可以很快找到东西。目录里写着材料的位置，借阅时仍要检查你现在的门禁卡。转组或退群后，旧目录里的权限印象可能已经过时。

## 1 ｜ 先决定哪些资料能搬进统一索引

| 模式 | 怎么做 | 优点 | 代价与推荐 |
|---|---|---|---|
| Centralized 中心索引 | 后台同步各数据源，查询只查本地检索集群 | 快，容易全局排序和去重 | 复制内容带来更新、驻留和撤权压力。常用且允许复制的数据优先 |
| Federated 联邦查询 | 收到问题后，实时向各原系统发请求 | 数据新，原系统可执行原生权限 | 慢源、限流和不同排序规则拖累体验。高敏感档案优先 |
| Metadata-only 仅元数据 | 只索引允许保存的标题、日期或标识，正文回源 | 减少正文副本 | 正文召回弱，标题也可能敏感。仅在元数据获准时用 |
| Hybrid 混合 | 常用源中心化，特殊源保留实时查询 | 可为每个源平衡速度、时效和权限 | 接入与运维更复杂。**本题推荐** |

示例目标为 5 万员工，峰值每秒 150 问。已授权的排名结果 P95 在数百毫秒内返回。聊天和邮件变化 1 分钟内可搜，文档和日历 5 分钟内可搜。撤权要比新增内容同步更快。**先返回搜索结果，生成式摘要可以稍后补**，两者分别约定延迟。

### 推荐总图

```mermaid
flowchart TD
    A["用户与查询"] --> B["网关认证并解析当前用户组"]
    B --> C["Query Mediator 分配来源和时限"]
    C --> D["中心索引并行查分片"]
    C --> E["联邦适配器实时查敏感源"]
    D --> F["合并、去重与初排"]
    E --> F
    F --> G{"逐条核实当前权限"}
    G -->|拒绝或未知| H["剔除该候选"]
    G -->|通过| I["组成已验证证据集"]
    I --> J["快速返回排名结果"]
    I --> K{"需要摘要且证据充分？"}
    K -->|是| L["生成带引用的回答"]
    K -->|否| M["只提供证据或追问"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G,K check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class H,J,L,M outcome
```

查询协调器 Query Mediator 像总机，理解“周二之后”和“Phoenix”是筛选条件，决定搜哪些系统、等多久、怎样合并。它可以无状态扩容。连接器 Connector 像各部门负责整理新资料的人，平时在后台工作。联邦适配器 Wrapper 则在用户提问时直接去原系统查。

## 2 ｜ 接入四种来源 · 先统一格式，再谈统一排序

不同系统对同一件事叫法不同。邮件用 Subject，文档用 Title，日程用 Summary。先映射到统一结构 Canonical Schema，同时保留原始出处。

| 字段组 | 示意值 | 用处 |
|---|---|---|
| 归属和定位 | `tenant_id、source_app、item_id、version` | 不同组织、不同系统可能出现相同编号 |
| 对象与参与人 | `item_type、author、participants、channel` | 支持“某人发的”“在某个群里” |
| 时间与内容 | `created_at、updated_at、event_time、title、snippet` | 会议举行时间和邮件发送时间用途不同 |
| 权限与追踪 | `acl_ref、acl_version、region、source_uri` | 回原系统查权限、打开证据、执行区域策略 |

**生活直觉。** 邮件附件和文档库文件即使内容一模一样，能够打开它们的人也可能不同。可以按内容指纹把重复项归组，但每份副本仍要保留自己的权限和引用。只展示用户可读的那一份。

### 连接器怎么保证更新不丢

| 同步方法 | 好处 | 坑 | 推荐 |
|---|---|---|---|
| Full Sync 全量 | 第一次能建完整目录，可修历史偏差 | 大量重复读取，不能一直全量跑 | 初次接入与必要的补偿 |
| Polling 轮询 + Watermark 水位 | 对缺少事件接口的系统最通用 | 无变化也要查，频率决定延迟下限 | 低频源、事件遗漏补查 |
| Webhook / Change Stream | 变化后迅速得到通知 | 可能重复、乱序、漏送，需重放和背压 | 高频邮件与聊天结合增量补查 |

```mermaid
flowchart TD
    A["最小权限的 Connector"] --> B{"首次还是增量？"}
    B -->|首次| C["记录起始游标并枚举存量"]
    B -->|增量| D["按游标读取变化和回放缺口"]
    C --> E["标准化对象与来源版本"]
    D --> E
    E --> F{"是什么变化？"}
    F -->|新增或修改| G["解析、附件检查、按需 OCR"]
    F -->|删除或撤权| H["优先阻断访问并失效缓存"]
    F -->|移动| I["重算继承权限和目录归属"]
    G --> J["按新旧版本更新索引"]
    H --> J
    I --> J
    J --> K["确认落地后推进检查点"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,F check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

**举例。** 连接器已处理到事件 105，读取 106–110。若 108 尚未可靠处理就记录 110，重启可能永远漏掉 108。按顺序只提交已完成的连续位置，或把每条变化先可靠写入可重放日志，再提交来源游标。消费端按来源、对象和版本幂等更新，重复 106 无副作用，旧版不能盖住新版。

首次全量扫描期间也会有人发邮件。扫描前拿到增量起点，扫完回放此后的变化，最后校验。附件解压、扫描和 OCR 会放大内部流量。给高频聊天和大文件解析分队列，限制并发、批量写入。撤权单独走优先级更高的路径，避免卡在大文件后面。

## 3 ｜ 查询执行 · 先弄清用户要“找文件”还是“解释变化”

“找 Phoenix 周二纪要”倾向返回一个链接。“评审之后改了什么”需要比较多个来源和时间点。问题解析提取项目、参与者、日期范围、目标类型。若“周二”可能指两周中的任一场同名会议，先核实。

```mermaid
flowchart TD
    A["拆出项目名、日期和意图"] --> B["限定租户、来源和可见范围"]
    B --> C["精确词检索项目代号"]
    B --> D["向量检索相同意思的说法"]
    B --> E["远端原生查询"]
    C --> F["按来源统一字段与名次"]
    D --> F
    E --> F
    F --> G["去重分组并保留各副本权限"]
    G --> H["按任务、时效和权威性重排"]
    H --> I["批量核实真实权限后取前 N 条"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class I outcome
```

**三个 Hybrid 别混淆。** 中心索引配联邦查询，决定去哪里查。BM25 关键词配向量，决定如何找。多个来源的名次融合，决定谁排前面。聊天系统和文档系统的原始分数不一定可比，可先按名次融合，再用同一组特征重排。

| 找到的材料 | 能确认什么 | 证据权重 |
|---|---|---|
| 周二上午旧版方案，写周四 | 评审前的基线 | 可说明原计划 |
| 周二下午聊天，有人建议周五 | 单个人的提议 | 不能当正式批准 |
| 周三负责人邮件，批准下周一 | 已做出的决定 | 在当前用户有权读时优先 |
| 周三更新的会邀，改到下周一 | 实际排期已调整 | 可独立佐证排期，无法证明审批原因 |

**回答演练。** 有全部权限时可说“原计划是周四（方案），评审后获批改为下周一（审批邮件），日历已经同步（会邀）。”若只看得见会邀，就只说“当前日历显示下周一，无法从可用资料确认批准原因”。不要告诉无权用户“还有一封你不能看的批准信”。

## 4 ｜ 本题得分点 · 为什么要查两次权限

| 方式 | 优点 | 风险 | 选择 |
|---|---|---|---|
| 只用索引里的 ACL 快照 | 速度快 | 群成员变化还没同步时可能越权 | 不可单独作为最终依据 |
| 所有文档实时回源验权 | 权限接近当前状态 | 检查量太大，慢系统牵制整条请求 | 仅在小候选集可用 |
| Early Filter + Late Binding | 先粗筛，少量候选再精确核对 | 需要独立权限服务和批量接口 | **推荐**。先压低候选量，再守住交付边界 |

ACL 即 Access Control List，记录资源允许谁访问。Early Filter 根据租户、可见级别、缓存组信息排除明显不合格的候选。Late Binding 用当前身份、用户组和资源规则做最终判定。**在内容送给模型、外部重排服务或展示给用户之前，必须验证相应访问权。** 受信检索区内的预排序可只使用编号和获准特征。

```mermaid
sequenceDiagram
    participant U as 用户
    participant Q as 查询协调器
    participant I as 索引
    participant P as 权限服务
    participant L as 生成模型
    U->>Q: 刚退出项目群后查询
    Q->>I: 按租户与索引权限初筛
    I-->>Q: 旧群消息甲和公开文档乙
    Q->>P: 批量验证当前访问权
    P-->>Q: 甲拒绝，乙允许
    Q->>L: 只发乙的授权片段
    L-->>Q: 只引用乙的回答
    Q-->>U: 展示已核实依据
```

**撤权事件比索引刷新优先。** 用户退出群组后，权限服务更新成员关系版本，使旧权限缓存和依赖该访问范围的答案失效。即使全文索引稍后才更新，读路径仍会挡住旧消息。缓存 TTL 应短于撤权目标，并配合主动失效。打开引用时原系统再次验证。不能在命中条数、标题、预览、自动补全或日志中泄露未授权内容。

### 失败决策表 · 数据缺一块和权限缺一块如何处理

| 发生什么 | 怎么做 | 用户看到什么 |
|---|---|---|
| 一个联邦来源超时或中心分片失败 | 截止后停止等待，熔断异常来源 | 已验证的部分结果与覆盖范围提示 |
| 重排服务挂了 | 使用第一阶段排序，仍然验权 | 顺序可能差些 |
| 生成模型不可用 | 跳过摘要 | 有权限的链接、出处和片段 |
| 某一条精确权限检查失败 | 丢弃该候选，预算足够再从候补补齐 | 看不到该候选的任何信息 |
| 整体身份、组关系或权限服务不可确认 | Fail Closed，整次不返回资料 | 可重试的权限验证错误 |
| 审计通路故障 | 受控缓冲并重试，无法缓冲时停用摘要 | 若策略要求每次访问均可审计，则相应访问也须停止 |

## 5 ｜ 答案与追踪 · 可以追溯，又不多存一份敏感正文

```mermaid
flowchart TD
    A["已获授权的证据"] --> B["遮盖多余敏感字段并标记时间与出处"]
    B --> C{"结论有充分支持吗？"}
    C -->|有| D["生成带稳定引用编号的答案"]
    C -->|弱或冲突| E["说明已知范围或追问"]
    D --> F["核对引用、输出和当前可见范围"]
    F --> G["交付"]
    E --> G
    G -.-> H["审计来源版本、权限判定与返回引用"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C check
```

审计记录可包含 `trace_id、source、item_id、item_version、acl_decision、policy_version、evidence_ids、citation_ids` 和阶段耗时。区分“发给模型的证据”与“最终引用的证据”。证据 ID 加不可变版本能帮助复核，若正文已按政策删除，就不要承诺可以还原全文。连接器最小授权并轮换凭据，索引、缓存和副本遵守加密、地域和保留要求。

## 6 ｜ 容量 · 数量最多的来源可能只占一小部分空间

按 5 万员工，先粗略按人累加，共享文件实际要按对象去重。假设每项都计入可搜索文字、ACL 元数据和平均向量空间，索引系数 2，保存三份。十进制单位。

| 来源 | 每人条数 | 总量 | 每项文字 + ACL + 向量 | 总存储 | 更新目标 |
|---|---|---|---|---|---|
| 邮件 | 5,000 | 2.5 亿 | 2 + 0.5 + 1 KB | 5.25 TB | 1 分钟内 |
| 聊天 | 20,000 | 10 亿 | 0.5 + 0.2 + 0.3 KB | 6 TB | 1 分钟内 |
| 文档 | 2,000 | 1 亿 | 50 + 1 + 5 KB | 33.6 TB | 5 分钟内 |
| 日历 | 500 | 2,500 万 | 1 + 0.3 + 0.5 KB | 0.27 TB | 5 分钟内 |
| 合计 | 27,500 | 13.75 亿 | 单项大小各异 | **45.12 TB** | 撤权单独考核 |

文档的 33.6 TB 来自 `1 亿 × 56 KB × 2 × 3`。还要独立估热分片、连接器检查点、重试队列和可选原附件。聊天和邮件更新更密集，主要影响写入速度和刷新延迟。

- **读放大**　峰值 150 QPS，每问 20 分片，合计 3,000 次分片读取/秒。可先估邮件 900、聊天 1,200、文档 700、日历 200。若都再查 4 个远端，还有最多 600 次远端调用/秒。
- **验权放大**　每问精验 40 条，每秒 6,000 个候选。一次批量检查 40 条可以把接口调用降至每秒 150 次，内部的 6,000 项判定仍然要做。
- **延迟预算**　假设身份解析 30 ms，中心检索 90 ms、远端限时 180 ms 并行，合并排序 45 ms，验权 45 ms，回传 30 ms。排名结果预算 `30 + max(90,180) + 45 + 45 + 30 = 330 ms`。生成另计，实际验收看整链 P95。

**监控重点。** 按来源看索引落后时间、增量积压、授权差异、撤权到不可见的时间、分片超时和部分结果比例。离线对同一个问题换用在组、离组和从未加入过的三个账户回放。若越权率升高，先阻断受影响来源。若只有召回下降，优先查同步水位和解析失败。

![企业邮件聊天要快速更新，高敏感档案要求保留原生权限的选型题](images/enterprise-question.png)

**选 3。** 常用来源通过增量同步进入中心索引，限制严格的档案通过联邦适配器查询。单纯为了速度复制所有敏感资料，或让所有来源都承担最慢后端的延迟，都不合算。

> **速记 · 常用集中搜，敏感回源查。先粗筛，后精验。缺资料少答，缺权限不答。** 知道“哪条信息存在”本身也可能是敏感信息。

## 7 ｜ English mock interview · Unified enterprise search

**Interviewer** — How would you search across email, chat, documents, and calendars?  
**Candidate** — I’d build a central index for sources we’re allowed to copy. For a restricted archive, I’d query the source directly under the user’s identity and a strict deadline.

**Interviewer** — What if someone just left a private channel?  
**Candidate** — Indexed permissions are only a prefilter. I’d verify current membership and item access before any snippet reaches the model or the user.

**Interviewer** — What if a source or the permission service times out?  
**Candidate** — A slow content source can yield labeled partial results. If we can’t establish the user’s permissions at all, we return no results and offer a retry.

**Interviewer** — Can you still meet a few hundred milliseconds?  
**Candidate** — I’d run retrieval in parallel, batch authorization checks, and return ranked results first. Answer synthesis would have its own latency target.
