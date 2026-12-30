# 05 ｜ 完整白板演练 企业制度问答助手

[学习地图](README.md) · [上一章　容量与成本](04-Estimation.md) · [模式速查](01-Pattern-Recognition.md)

**面试题**　Design a multilingual support chatbot over internal company documents. Employees need current answers with citations. The system must respect access permissions and improve from corrections.

员工用不同语言查询内部制度，需要现行答案、可核实的出处和正确的访问控制。系统还要能从员工纠错中持续改进。

## 1. 开场先说一段能落地的结论

我会先做一个只读的制度问答助手。员工只能查询当前有权看的资料。我会把现行制度按条款建立索引，提问时找到适用的证据，再让模型用员工的语言解释。发布答案前要核对人群、地区、日期和金额。缺信息就补问，资料不支持结论时明确说明缺口并提供人工入口。

**为什么这么排序**　题干要求根据经常变化的内部文档作答，主线是 RAG。要求引用和权限，核验与访问控制必须进主路径。用户纠错放在回答后的流程。缓存和模型分流等有了负载与费用证据再决定。

### 45 分钟可以这样安排

| 时间 | 白板动作 | 要说清楚的决定 |
|---|---|---|
| 0–5 分钟 | 写用户、范围、硬约束 | 只查制度，不发起实际业务操作 |
| 5–9 分钟 | 快算流量和长度 | 日均 43.2 万题，峰值 40 QPS，单次输入与输出量级 |
| 9–15 分钟 | 画在线主路径和离线入库 | 用户等哪些步骤，哪些可以后台做 |
| 15–23 分钟 | 深挖检索与版本 | 权限、新鲜度、跨语言、例外条款 |
| 23–31 分钟 | 深挖回答核验 | 有引用却答错、流式展示、拒答和转人工 |
| 31–38 分钟 | 估算资源，讨论缓存和热点 | 20% 命中如何影响吞吐，缓存失效如何应对 |
| 38–45 分钟 | 指标、改进与事故复盘 | 同时看质量、覆盖、延迟和每次成功成本 |

这是练习用的时间分配。面试官指定深入某项时，先沿那条线讲，最后留时间回到验收标准。

## 2. 先选最小版本，解释后续再加什么

| 候选 | 好处 | 代价 | 这道题的判断 |
|---|---|---|---|
| 搜索加原文链接 | 简单、快、可追溯 | 用户要自己读长文档 | 保留为安全降级方案 |
| 权限内检索 + 一个生成模型 + 必要规则核验 | 可解释答案，能定位证据和错误 | 要维护索引与评测集 | **推荐第一版** |
| 多级模型路由 + 独立核验模型 + 回答缓存 | 高频简单题可省成本，复杂题可强化检查 | 可用性、缓存失效、路由与监控更复杂 | 测出明确瓶颈后按需加 |
| 自主多 Agent 持续搜索 | 适合需要动态分工的调查类任务 | 调用次数和延迟难控 | 固定流程已有明确完成标准，暂不引入 |

选模型时先比较候选在相同证据、不同语言和例外条款上的表现。用已有模型做基线，数据边界允许时可尝试托管服务。若材料必须留在自有环境，选择符合使用许可和预算的自托管候选。只要问题出在资料缺失，先修检索，别急着微调。

## 3. 推荐架构分三张小图讲

### 第一张，制度变动时做什么

```mermaid
flowchart TD
    A["制度正文和访问规则"] --> B["提取章节、版本和生效时间"]
    B --> C["带标题和例外条件切块"]
    C --> D["更新关键词索引"]
    C --> E["计算向量并更新向量索引"]
    B --> F["保存原文与适用范围"]
    D --> G{"新版本完整且可访问吗"}
    E --> G
    F --> G
    G -->|通过| H["切换当前索引并更新缓存"]
    G -->|失败| I["标记缺口并重建"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class H,I outcome
```

以 P17 为例。先留文档编号和第 4 版，再给每一条分配片段编号。新旧版可以共存，在线按生效日期和访问权限选择。若新规已经生效但索引未就绪，回查获准的现行原文或暂缓判断。权限撤回不能等整批向量重建。

### 第二张，用户正在等的路径

```mermaid
sequenceDiagram
    participant U as 员工
    participant O as 网关与编排器
    participant R as 检索服务
    participant M as 生成模型
    participant V as 核验服务
    U->>O: 提问并携带登录会话
    O->>R: 限定企业、可见范围和生效日
    R-->>O: 返回条款、版本、来源和适用条件
    alt 缺少用户可补的信息
        O-->>U: 只追问必要条件
    else 有候选材料
        O->>M: 在长度预算内提供问题与证据
        M-->>O: 返回草稿、主张与引用编号
        O->>V: 对照现行证据核验
        alt 关键主张均被支持
            V-->>O: 通过
            O-->>U: 答案及可见的引用
        else 冲突或证据不充分
            V-->>O: 返回缺口
            O-->>U: 已知事实与人工入口
        end
    end
```

无可见资料时可以直接给出“没有找到足够依据”的答复。不要向提问者透露无权访问文件的文件名和内容。可按需提供转人工入口，接手人员还要用自己的权限查阅。

### 第三张，回答之后怎样变好

```mermaid
flowchart TD
    A["记录脱敏的请求和版本"] --> D["按请求编号合并事件"]
    B["员工修订和接受情况"] --> D
    C["工单最终结果与抽检"] --> D
    D --> E{"错误首先出现在哪里"}
    E -->|没找到| F["改索引或检索"]
    E -->|读错了| G["改提示、模型或核验"]
    E -->|调用过多| H["改路由和预算"]
    F --> I["固定样本回放"]
    G --> I
    H --> I
    I --> J{"关键指标是否达标"}
    J -->|是| K["小流量验证后逐步发布"]
    J -->|否| L["保留旧版本"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class E,J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K,L outcome
```

例如员工修改了英文回答中的金额。回看发现检索器只返回第 3 版，那么首要修复是版本过滤或索引发布。如果第 4 版已进模型输入，模型却把上限译错，才应转向生成与数字核验。**先找出第一次出错的位置。**

## 4. 接口和数据结构讲到能排错

| 接口或对象 | 最少包含的内容 | 用途 |
|---|---|---|
| `POST /answers` | 问题、会话 ID、希望的语言，身份来自服务端会话 | 创建一次可追踪的问答请求 |
| `GET /answers/{id}/events` | 通过鉴权后按事件序号读取进度与已验证内容 | 可用 Server-Sent Events（SSE）推送，断线按序号继续 |
| `POST /feedback` | 回答 ID、事件 ID、反馈类型、获准记录的纠正内容 | 将用户反馈连回当次模型与证据，按事件 ID 去重 |
| `POST /escalations` | 回答 ID、未决条件、用户确认的交接范围 | 生成可追踪的人工工单，避免重复提交 |
| Document / Chunk | 文档、版本、条款、语言、适用地区、生效时间、权限引用 | 保证能回读当时的原文 |
| Answer Trace | 请求编号、候选与选中片段、模型和提示版本、核验结果、阶段耗时与 token | 判断错误来自搜索、上下文组装、生成还是展示 |

**示例响应**　用户已经明确是实习生和第二台设备，继续追问相同条件没有价值。已有的正式员工条款足以说明查到了什么，不能支持本次报销结论。

```json
{
  "answer_id": "ans-42",
  "status": "insufficient_evidence",
  "answer": "查到的条款只说明正式员工首次购置的情况，暂时无法确认你的申请。",
  "citations": [
    {"doc_id": "P17", "version": 4, "section": "3"}
  ],
  "missing_evidence": ["intern_eligibility", "second_monitor_rule"],
  "next_action": "offer_human_review"
}
```

引用指向真实的已授权条款。展示层根据核验通过的编号生成可见出处，避免模型编造链接。用户点击时再次鉴权。状态字段告诉前端和后续系统，现有证据还不足以作出判断。

## 5. 面试官追问时，现场走两条请求

| 属性 | 请求甲 | 请求乙 |
|---|---|---|
| 用户 | 北区正式员工，首次购置显示器 | 北区实习生，第二台显示器 |
| 问题 | 价格 1,200 元是否在条款额度内 | 价格 1,200 元能否报销 |
| 可用资料 | P17 第 4 版第 3 条 | 同一份条款 |
| 核验 | 身份、地区、首次、金额均匹配 | 身份和购买次序缺依据 |
| 交付 | 在 1,500 元额度内，可依规定申请。实际审批另算 | 说明适用范围，暂不承诺，提供人工核实 |
| 说明了什么 | 能把有证据的结论说到恰当程度 | 同样的检索结果，可能需要不同的回答 |

**跨语言细节**　英文问题里的 “additional monitor” 可能指第二台，不能只因有 “monitor” 就套首购条款。比较多语言向量检索和先翻译再检索时，观察两者对制度编号、数量词、否定和地区限定的保留情况。引用尽可能保留可回查的原始条款位置。

| 跨语言方案 | 优点 | 风险 | 建议 |
|---|---|---|---|
| 多语言向量 + 原词关键词 | 可跨语言找语义相近资料，又保留编号 | 小语种的检索效果可能不稳 | 作为基线，按语种分别评测 |
| 翻译后再检索 | 可复用单语检索系统 | 翻译可能丢限制条件，多一次调用 | 跨语言召回薄弱时对照测试，保留原始问题 |
| 两路检索再合并 | 不同信号可以互补 | 额外费用和尾延迟 | 有明确质量收益的语种或高风险问题再启用 |

## 6. 估算与验收放在一起

沿用 [容量手算](04-Estimation.md) 的假设。每天 432,000 题，高峰 40 QPS。第一版没有回答缓存，单次 1,500 输入、250 输出，所需吞吐为每秒 60,000 输入和 10,000 输出 token。若后续证明 20% 的问题能安全复用已核验答案，降至 48,000 和 8,000。需要单独估算新增核验模型和重试的负载。

### 给每个承诺配一个验证办法

| 开场承诺 | 白板上写的指标 | 出问题先查 |
|---|---|---|
| 找得到对的条款 | 有标准依据的测试题中，前 K 条包含正确依据的题目比例，Hit@K | 清洗、切块、语言、索引与权限 |
| 答案有依据 | 含至少一项无依据关键主张的实质回答数 ÷ 全部实质回答数 | 选入上下文的条款、过期信息、生成与核验 |
| 引用真的支持结论 | 受引用支持的关键主张数 ÷ 全部应附依据的关键主张数 | 引用 ID、条款内容和适用条件 |
| 不用拒答掩盖问题 | 可回答题中获得实质回答的比例，另算应拒答题的正确处理比例 | 阈值、误拒、证据缺口 |
| 权限正确 | 跨企业、撤权、旧缓存和链接重开测试 | 搜索前过滤、缓存读权限和来源复查 |
| 高峰也能用 | 完整答复 p95、超时比例、首段可展示内容的时间 | 排队、重排、模型和核验 |
| 成本可持续 | 同一批请求的总费用 ÷ 解决的问题数 | 失败重试、调用次数、转人工与输入长度 |

**一次排错练习**　100 道都有标准答案的题，90 道在检索前 10 名内出现了正确条款，80 道最终输入包含该条款，最终有 70 道回答正确且有依据。假设后一组都是前一组的子集，前三处各损失了 10 道。分别补看漏召回的 10 道、组装时丢失证据的 10 道、模型看到了却未正确交付的 10 道。把所有错误都交给大模型重答，很可能只碰到最后一类。

## 7. 面试自查表

- [ ] 我说清了哪些事系统不能替用户做。
- [ ] 我能用一条具体问题走过检索、生成、核验和交付。
- [ ] 我给出了模型选择依据，区分训练数据、检索资料和评测样本。
- [ ] 我把用户 QPS、模型调用数、输入和输出 token 分开估算了。
- [ ] 我解释了资料更新、权限撤回和旧缓存命中同时发生时怎样处理。
- [ ] 我区分了“没查到”“查到了却不支持结论”和“用户条件没说清”。
- [ ] 我解释了为什么不能在完整核验前流式展示高风险承诺。
- [ ] 我用同一批任务的质量、覆盖率和总成本比较方案，并说明撤回改动的条件。

## 8. 英文模拟面试 ｜ 约两分钟

**Interviewer**

Design a support chatbot that answers questions from internal company documents.

**Candidate**

I’d start by clarifying the scope. Can the assistant approve a request, or should it only explain the policy? How fresh do the answers need to be?

**Interviewer**

It only explains policies. Employees need the latest version, and every answer needs a source.

**Candidate**

I’d use retrieval-augmented generation. When a policy changes, we index its sections with version, effective date, and access rules. At request time, we search only the documents the employee can read. We combine keyword and semantic search, select the relevant passages, and ask the model to cite them.

**Interviewer**

What if the citation is real but the answer is wrong?

**Candidate**

I’d check whether the passage actually supports each key claim. For example, a spending limit for a full-time employee’s first monitor doesn’t tell us whether an intern can expense a second one. I’d explain what the policy covers and offer human review for the missing case.

**Interviewer**

How would you size the system?

**Candidate**

At 40 queries per second, with 1,500 input tokens and 250 output tokens per query, we need about 60,000 input and 10,000 output tokens per second before caching. I’d benchmark the model with a realistic mix of request lengths and a target for end-to-end latency.

**Interviewer**

How would you improve it over time?

**Candidate**

I’d link corrections to the passages, prompt, and model version used for each answer. I’d replay failure cases before a limited rollout. I’d track unsupported answers, coverage, latency, and cost per resolved question.

## 9. 换三道题，检查能否迁移

| 面试官临时改题 | 应该保留的思路 | 白板上应该改什么 |
|---|---|---|
| 只需要润色一封用户给出的邮件 | 先确认目标、比较模型、定义好坏 | 省掉制度索引，重点保护原意、评估修改接受率与事实保留 |
| 根据提示生成商品宣传图 | 先定质量和交付时间，再算成本 | 比较图像模型，按分辨率和采样步数压测，长任务用队列、进度和对象存储 |
| 做实时语音客服 | 同样要做授权、检索与失败回退 | 加流式语音识别、对话生成、语音合成和打断处理，测说完到首次可听回应的时间 |

**最后一遍只看这行复述**　用户要什么 → 最怕哪种错 → 数据从哪来 → 模型怎么用 → 高峰扛不扛得住 → 证据不足怎么办 → 用什么数字证明改好了。

[回到首页与 20 分钟复习路线](README.md)
