# 00 | Agentic System Design 从零开始

> 学习目标：看到任何 Agentic System Design 题目，能主动确定需求、画出一个最简单的可用系统，解释模型如何获得信息和执行工具，最后证明系统安全、好用且值得上线。

## 1. 先用一个生活例子理解四种系统设计

想象你经营一家旅行社。

- **Infrastructure System Design**：设计电话线路、档案系统、服务器，确保每天大量客户打电话不会崩溃。例如 Rate Limiter、Inference Service。
- **Product System Design**：设计客户如何搜索酒店、下单、支付、取消订单。重点是 API、数据库、业务流程、扩展能力。
- **ML System Design**：设计一个酒店推荐模型。训练数据怎么来，特征怎么提取，怎样验证推荐是否有效。
- **Agentic System Design**：设计一个会帮客户规划行程的助手。它理解自然语言，查日历、查酒店、比较价格，必要时询问，获得批准以后才预订。

![四种系统设计的交叉关系](images/system-design-overlap.png)

四类面试相互交叉，而不是互相取代。Agentic 面试通常借用 Product Design 的交付流程、Infrastructure 的可靠性知识、ML 的评价思维，再加上 Agent Loop、Harness、Context Engineering、Permissions 和 Recovery。

| 题目 | 面试官最想听什么 | 不必默认深挖什么 |
|---|---|---|
| Design an inference service | GPU scheduling、batching、KV cache、throughput | 用户个人记忆 |
| Design Dropbox | metadata、上传、同步、一致性 | 模型训练 |
| Design a recommendation system | training、features、ranking、metrics | 工具审批 |
| Design a personal assistant | loop、context、tools、safety、evals | 从零训练模型或 GPU kernel |

实际岗位的考察重点会变化；开场先确认模型是不是现成的 Model API。不要把某个固定时间比例或评分比例当成所有公司的标准。

## 2. 什么是 Agent？为什么普通 Chatbot 不一定是 Agent？

普通 Chatbot：你问餐厅几点营业，模型根据已有文字回答。

RAG（Retrieval-Augmented Generation）：先从餐厅资料库找营业时间，把资料交给模型，再回答。

Agent：你说「帮我找周五晚上有空的素食餐厅」。系统可能需要查询日历、搜索餐厅、判断菜单是否合适，再问你是否要预订。下一步依赖上一轮的观察结果。

```mermaid
flowchart TD
    U[User goal] --> H[Harness]
    H --> M[LLM]
    M -->|Final answer| H
    M -->|Tool proposal| H
    H -->|Authorized execution| T[Tool]
    T -->|Observation| H
    H -->|Answer or progress| U
```

一个 Agent 不一定要使用多个模型，也不一定需要 Multi-Agent System。最简单的 Agent 可以是一个普通服务中的循环，加上模型 API 和几个工具。

**心法：LLM 是负责提出下一步的脑子，Harness 是真正掌控双手和规则的程序。**

### Agent 和 Workflow 的区别（工程拓展）

假设要处理退款：

- 固定工作流：先查订单，再检查规则，再请求审批，再退款。程序预先写好了路径。
- Agent：用户的问题可能不同，模型根据已有信息决定先查订单还是先查政策，可能还要追问用户。
- 实际系统经常混合两者：允许模型灵活搜集信息，关键动作仍由确定性的状态机控制。

不要为了显得智能，把每个确定性步骤都交给 LLM。能用 `if` 明确判断的事情，通常不需要模型猜。

## 3. 为什么这种设计比普通 CRUD 难？

CRUD 系统中 `GET /orders/123` 通常有清楚的契约。模型调用却不是这样的：同一句话可能输出不同措辞、不同工具调用序列，甚至给出错误答案。这个性质叫 Non-determinism（非确定性）。

四个常见事故：

| 事故 | 根本问题 | 系统要做什么 |
|---|---|---|
| 正确政策已经找到，模型仍说错 | Grounding / reasoning failure | 检查引用与结论、Evals |
| 模型请求不存在的工具 | Invalid tool call | allowlist、schema validation、有限重试 |
| 已经退款却因为网络超时重试 | Unknown outcome | 持久化 Action、Idempotency、Reconciliation |
| 一个简单问题花了 30 次模型调用 | Unbounded loop | deadline、step/token/cost budget |

模型输出是建议，不是系统事实。一个 JSON 格式正确的 `refund` 请求也不意味着它有权限或金额正确。

## 4. 45 分钟面试：六步 Delivery Framework

| 时间 | 阶段 | 白板要留下什么 |
|---|---|---|
| 0–5 min | Requirements | 三个功能 + 优先级最高的 NFR、时间与成本约束 |
| 5–7 min | Core Entities | 业务名词、Conversation / Run、Action audit |
| 7–12 min | API / System Interface | 2–3 个端点和 stream |
| 12–27 min | High-Level Design | 按功能逐步搭建，不要一开始画十几个组件 |
| 27–37 min | Deep Dives | 针对 NFR 的改进及 trade-offs |
| 37–42 min | Evals | success criteria、test cases、grading、compare、feedback |
| 42–45 min | Buffer / wrap-up | 面试官追问、总结风险与选择 |

这是可调整的练习时间表。HLD 也可以用 10 分钟，API 若不重要可简化；不能因为前面聊数据库太久而完全没有时间做 Evals。

```mermaid
flowchart LR
    R[Requirements] --> E[Entities] --> A[API] --> H[High-level design] --> D[Deep dives] --> V[Evals]
```

中文口诀：**问需求、定名词、定接口、走主路、补漏洞、验效果。**

## 5. 面试最重要的五个方向

1. Agent Loop and Harness：谁负责提出工具、谁执行、谁决定停止？
2. Context and Retrieval：模型每一步看到什么、信息是否足够且新鲜？
3. Permissions and Recovery：模型说错或服务宕机后，如何防止不可逆错误？
4. Cost and Latency：模型要调用多少次，token 如何增长，多久给用户结果？
5. Evals：升级模型或 Prompt 后，怎样知道效果没有退步？

这五条是后面章节的主线，而非要求你每次都设计同样的架构。

## 6. 面试开口训练

**Question: How would you approach this problem?**

> I'll start by clarifying the user goal and the actions the agent is allowed to take. Then I'll sketch a simple end-to-end design, discuss the key failure modes, and reserve time for evaluation.

意思：先确定用户目标和动作边界，画最小设计，再讨论失败和评估。说完这段话你就有了整场面试的导航。

**Question: Are you going to design the model itself?**

> I'll assume we have access to a capable language model API unless model serving is explicitly in scope. I'll focus on the surrounding system: context, tools, execution, and evaluation.

**Question: Why not use a multi-agent architecture?**

> I'd start with one agent loop. I'd introduce separate agents only if there is a clear benefit, such as isolating context or parallelizing independent investigations.

## 7. 如何使用这套教程

- 01：先练 Requirements 和 API，不要一听题目就画数据库。
- 02：理解 Agent Loop 的每一步，并练习画三张逐步增长的白板图。
- 03：练 Context、Retrieval、Memory、Token 和时间成本的数字题。
- 04：学权限、恢复、审批和 sandbox，练两个并发或失败场景。
- 05：练 Evals，理解如何检测回归。
- 06：用个人助理完整模拟，再迁移到客服、代码审查、Incident Investigation。

每章中的「工程拓展」是在基础框架上增加的设计练习与工程细节；具体数字都是教学假设，不是某家产品的真实内部设计或固定面试要求。

## 8. 先动手，再背答案

最小练习：用一个本地 Python 程序接模型 API（也可以先用假模型），实现查询订单工具、工具参数校验、三步上限、日志、五条测试。故意让工具报错、让模型给出错误参数、让响应超时，再看自己的代码怎么办。

真正有价值的是能讲述「哪里坏了、为什么坏、如何修、如何证明修好了」，而不只是说自己用了 LangChain、向量数据库或 Kubernetes。
