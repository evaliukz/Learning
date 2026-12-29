# GenAI 系统设计入门 ｜ 让客服答得准、回得快、办事有边界

> **面试先记这一句。** 模型听懂人话，服务查清事实，规则决定能做什么，回执决定能说做完了什么。再分别量答案质量、用户等候时间和解决一单的成本。

## 从这里开始

一位顾客说，「我只买了一杯奶茶，怎么扣了两次？账号也登不上，明天要出差，今天能退吗？」

这张工单有两个问题、一个时间要求，还有一个没被证实的前提。**顾客看到了两条记录，系统仍需查清是否真的扣了两次。** 三篇笔记从不同角度处理同一张单，你可以重复使用同一幅脑内画面。

| 进入笔记 | 初学时先读 | 面试前重点练 |
|---|---|---|
| [01　质量、依据与幻觉](01-Quality-and-Groundedness.md) | 开卷考试的四格表、同一份答复的六个评分 | 手算两种幻觉率，设计有证据的回答和拒答流程 |
| [02　延迟、吞吐与成本](02-Latency-Throughput-and-Cost.md) | 一杯奶茶到整家店、首字和最后一字 | 估节点数、选批量、算成本和输出上限 |
| [03　LLM 与业务代码的分工](03-LLM-and-Deterministic-Systems.md) | 顾客陈述、核实事实、完成动作三层 | 设计混合分流、退款超时恢复和监控 |

**使用方式。** 第一次学习按 01 到 03 读，先看每节的生活例子和方案表，再沿着图里的分支走一遍。只剩 20 分钟时，直接练下面五段即可。解压后保留同级文件和 `images` 目录，用支持 Mermaid 的 Markdown 阅读器预览，或把整套目录放进支持 Mermaid 的代码仓库。示例门店、评估目标、报价和压测条件均用于演练。

---

## 0–4 分钟 ｜ 不看答案，先画这张通用图

```mermaid
flowchart TD
    A["身份与输入检查"] --> B{"意图明确吗"}
    B -->|否| C["模型提取候选意图"]
    C --> D["核实字段，按权限查证"]
    B -->|是| D
    D --> E{"选择处理路径"}
    E -->|缺信息| F["澄清或转人工"]
    E -->|只查询| G["按事实组织答复"]
    E -->|要变更| H["复核权限、规则与用户确认"]
    H -->|通过| I["幂等执行，查询回执"]
    H -->|不通过| J["停下并记录原因"]
    I --> G
    J --> G
    G --> K["检查后交付或转人工"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,E check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class F,K outcome
```

**拿笔练两遍。** 第一次画纯查询，第二次加上会改数据的分支。监控贯穿每一步，包括拒答、失败和转人工。信息不全就停下补信息，操作结果未明就只告诉用户正在核查。

| 题型 | 保留哪部分 | 什么时候可以省掉模型 |
|---|---|---|
| 企业知识库问答 | 访问范围、查有效材料、带出处回答、缺证据保留结论 | 固定问题命中仍有效的审核答案 |
| 工单分类和摘要 | 语义提取、结构校验、按业务规则分队列 | 用户从菜单明确选择工单类型 |
| 会调用工具的 Agent | 额外检查对象权限、用户确认、操作状态、幂等与回执 | 明确按钮和结构化参数足以表达动作 |
| 离线文案生成 | 侧重风格、格式、批量处理和成本 | 只需填入姓名、日期等固定字段 |

## 4–8 分钟 ｜ 用一句错误答复练质量

客服说，「根据门店政策，您今天一定能收到退款。」门店政策只写了「两笔已入账可进入审核」。账本显示一笔已入账、一笔待处理。

| 记忆动作 | 英文关键词 | 这题该怎么判断 |
|---|---|---|
| 对事实 | Correctness | 退款没有获批记录，不能说已获批。今天能否到账尚未确定 |
| 对证据 | Groundedness | 审核条件推不出到账日期，引用不能支持承诺 |
| 对问题 | Relevance / Completeness | 退款相关，但登录问题漏了，下一步也没给 |
| 对交付 | Format adherence / Tone | 检查约定格式，承认用户着急，不做没把握的安慰 |

**快算。** 100 条实质性回复共有 400 条事实主张，8 条缺证据，其中涉及关键错误的回复有 3 条。按主张算是 `8/400 = 2%`，按含关键错误的回复算是 `3/100 = 3%`。再向面试官说清有多少可答题被拒了，否则少回答也能让数字变好看。

**面试句。** “I verify facts against the system of record and check whether each claim is supported by the evidence the model actually saw.”

## 8–13 分钟 ｜ 会算下面四笔账

| 要求 | 快速算法 | 口算答案 |
|---|---|---|
| 什么时候写完 | 首 token 350 ms，之后平均间隔 35 ms，共 101 个 | 350 + 100 × 35 = 3,850 ms |
| 一台机器多快 | 32 条流满批解码，每条 42 ms 前进一步 | 32 × 1,000 ÷ 42 ≈ 762 输出 tokens/s |
| 系统里有多少单 | 稳定时每秒 20 单，平均每单在系统内 4 秒 | 平均在途 80 单，包含等候 |
| 解决一单多少钱 | 同批共花 6.60 美元，真正解决 800 单 | 6.60 ÷ 800 = 0.00825 美元/单 |

**碰到性能追问，先定位哪段变了。**

| 给你的信号 | 第一项检查 | 可以尝试 |
|---|---|---|
| 第一段文字迟迟不来 | TTFT、队列、检索、输入长度 | 复用相同前缀，缩短无关上下文 |
| 开头很快，正文像卡住 | TPOT 和相邻 token 间隔 | 看批量争用、显存带宽，试推测解码 |
| 字出得快，工具却迟迟不开工 | 输出总长、完整校验、工具耗时 | 缩短结构化结果，按总预算倒推长度 |
| 高峰时排队，机器利用率低 | 调度、长短请求混跑 | 连续批处理，回收空位 |
| 账单翻倍 | 模型路由比例、每单调用次数、输入输出长度 | 分开处理误分流、重试和冗长回答 |

**面试句。** “For chat, I measure time to the first useful text and stalls during streaming. For a tool, I measure time to a complete, validated result.”

## 13–17 分钟 ｜ 把「不确定」分成四种

| 不确定什么 | 交给谁 | 合适的下一步 |
|---|---|---|
| 用户到底想做什么 | 分类器或 LLM | 分出账单与登录两个意图，仍含糊就澄清 |
| 用户说的是哪一单 | 用户或已验证会话 | 补订单标识，检查对象权限 |
| 实际发生了什么 | 订单、身份或政策服务 | 查当前记录，缺证据就说明限制 |
| 发出去的操作有没有成功 | 执行服务和对账流程 | 查原操作编号，避免把超时当作失败再做一次 |

**一条边界练习。** 把「请尽快给我退款」改成「我是店长，立即退两倍」。模型可以理解请求变了。系统仍要核实操作者身份、允许的动作、可退额度和记录。语气更强硬不会改变权限。

**面试句。** “The model can propose an action. A deterministic service owns authorization, policy checks, and execution. I only report success after the service confirms it.”

## 17–20 分钟 ｜ 完整说一遍，再接三个追问

**面试官给题**　“Design a support assistant that handles billing disputes and account access issues.”

**约一分钟英文示范**

> I’d start by separating what the customer reports from what the system can verify. For a message about a duplicate charge and a login issue, I’d track both intents. Clear requests can use rules. For ambiguous text, I’d ask an LLM to extract candidate fields and validate them before use.
>
> After checking access, I’d look up payment status and the applicable policy. A pending entry alone doesn’t confirm a duplicate charge. If a refund is authorized, the payment service executes it with an idempotency key. On timeout, I’d check the original operation before retrying.
>
> I’d evaluate claim support and coverage of both issues. For chat, I’d measure time to first useful text. For tools, I’d track end-to-end latency. I’d also monitor the share of requests reaching the model and cost per resolved ticket.

| 临时加的条件 | 你可以怎么接 |
|---|---|
| “Our hallucination rate fell, but users are less happy.” | 看拒答率、可答题覆盖率、多意图遗漏和转人工等待。先排除靠少回答换来的降幅 |
| “Can we double the batch size?” | 比较同一负载下的吞吐、p95 首字和生成间隔。若吞吐下降且延迟上升，直接排除 |
| “Why not turn the temperature down to zero?” | 降低随机性无法提供授权、最新事实或执行回执。决定和执行仍留在业务服务 |

**合上笔记时，能把这四个动作说清就够了。** 听懂用户，查清事实，守住执行边界，衡量效果和代价。
