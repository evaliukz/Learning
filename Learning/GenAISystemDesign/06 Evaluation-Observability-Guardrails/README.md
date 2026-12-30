# GenAI System Design ｜ 怎样知道 AI 答得好、办得对、出了问题查得到

一家奶茶店上线了 AI 客服。顾客问「奶茶已经开始做了，能自动退款吗？」客服等了近四秒才说「可以全退」。接口显示成功，顾客却投诉了。

门店现行规则 P7 写的是「开始制作后只能申请人工复核」。从这一单出发，我们要能判断回答是否正确，找出错误从哪一步传进来，决定怎样阻止下一次出错。**先记一句，能答、答对、获准执行、真的办成，是四件不同的事。**

## 先认几个会反复出现的词

| 词 | 放到这笔订单里理解 |
|---|---|
| LLM，大语言模型 | 读完问题与材料、生成回答的程序 |
| Prompt，提示词与输入 | 交给模型看的任务说明、问题和资料 |
| Token，词元 | 模型读写的一小段文字，也是估算处理量的常用单位 |
| RAG，检索增强生成 | 先查门店资料，再让模型根据查到的内容回答 |
| Agent，智能体 | 能安排步骤、查询订单并提出下一项操作的系统 |
| Tool，工具 | 真正查订单、创建工单的后端接口 |
| Eval，评估 | 用一组问题和判断标准验证系统行为 |
| Regression，回归问题 | 以前能正确处理的情况，更新后反而做错了 |

## 学习路线

| 笔记 | 先学会做什么 | 重点英文 |
|---|---|---|
| [01　评估指标](01-Evaluation-Metrics.md) | 分辨语言相似、事实有据和用户满意，亲手算几个分数 | BLEU、ROUGE、PPL、IS、FID、CLIP、MOS |
| [02　离线评估与模型裁判](02-Offline-Evaluation-and-Judge.md) | 给新旧版本同一套题，检查判卷是否可信 | Eval harness、LLM-as-Judge、Calibration、CI gate |
| [03　在线实验与漂移](03-Online-Evaluation-and-Drift.md) | 区分验证系统、限制风险和证明业务收益 | Shadow、Canary、A/B、Drift、Rollback |
| [04　可观测性与反馈](04-Observability-and-Feedback.md) | 从一条差评查到错误步骤，做成下一次回归题 | Session、Trace、Span、Feedback loop |
| [05　输入输出护栏](05-Guardrails.md) | 在读取、执行、返回之前守住不同边界 | Guardrails、Grounding、Authorization、FPR |
| [06　面试实战](06-Interview-and-Practice.md) | 画完整架构，拿一条故障做诊断，练 8 轮英文问答 | Release decision、Failure analysis、Trade-offs |

**零基础第一遍**　先读下面的速记，再读第 01 章前两节、第 04 章的 3.92 秒案例和第 05 章的工具调用。熟悉一条请求后，再回头学评分公式与实验统计。图像生成方向可以重点复习第 01 章第 6、7 节。

笔记中的门店、订单、发布版本和性能数字都是教学示例。阈值要根据具体业务的错误代价、流量与预算确定。解压后保留 `images` 目录，用支持 Mermaid 的 Markdown 预览器打开。公式和图表旁均配有文字解释。

## 20 分钟面试速记

### 0～4 分钟　把五章拼成一张图

```mermaid
flowchart TD
    A["定义任务成功和禁止结果"] --> B["固定题库与新旧配置"]
    B --> C["规则先查，模型评审，人工校准"]
    C --> D{"离线门槛通过吗"}
    D -->|否| E["针对失败环节修复"]
    E --> B
    D -->|是| F["按风险选择影子验证或灰度"]
    F --> G["运行时检查输入、动作和输出"]
    G --> H["记录链路、结果与反馈"]
    H --> I{"出现重大回归吗"}
    I -->|是| J["停止扩量并回滚或降级"]
    I -->|否| K["按需做随机实验并持续监控"]
    J --> L["复核失败并补成测试题"]
    K -->|发现新问题| L
    L --> B
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class D,I check
```

把这张图想成一门有补考制度的课。先定评分标准，出门前考试，上线先试一小批。真正营业时给每单一张小票，遇到投诉按单号查。查实的错误加入题库，以后每次换配方都重考。

### 4～8 分钟　选对判断工具

| 想知道什么 | 第一选择 | 一句提醒 |
|---|---|---|
| 格式、金额、工具参数对吗 | 确定性规则 | 能精确核验的条件，交给代码和权威数据 |
| 对照文本像不像 | BLEU 偏精确率，ROUGE 偏覆盖 | 一个否定词就能改变核心结论 |
| 答案能从证据推出吗 | 分解主张并做 Grounding check | 证据本身也要有效、适用 |
| 新版本比旧版更好吗 | 同题盲评 Pairwise | 同时看绝对底线，防止两份都错 |
| 裁判能相信吗 | 固定人工金标，换序复评 | 会偏爱长文、首位或熟悉文风 |
| 顾客的事有没有办成 | 真实回执和后续任务状态 | 语气、点赞与 HTTP 200 都不能代替业务结果 |

### 8～12 分钟　上线前后，知道谁看到了什么

| 方式 | 记忆画面 | 可以证明到哪一步 |
|---|---|---|
| Offline | 用旧考卷重考 | 已知案例是否退步 |
| Shadow | 后厨多做一杯，客人只喝旧版 | 新链路的候选表现和运行成本 |
| Canary | 先给少量客人喝新版 | 小范围真实使用能否守住底线 |
| A/B | 随机分两组，对比顾客结果 | 在实验假设成立时估计改动的业务影响 |
| Drift monitoring | 菜单没改，也要留意客人和原料变化 | 发现输入、输出、索引或供应方变化，回放验证原因 |

### 12～16 分钟　顺着投诉单往回查

**Session 是整件事，Trace 是其中一轮，Span 是这一轮的一步。** 先按版本和场景找异常组，再从投诉找到具体请求。依次核对检索了什么、模型实际看到什么、工具做了什么、用户最后看到了什么。

| 症状 | 首先验证 | 常见改动 |
|---|---|---|
| 老政策答得特别流利 | 生效日期、索引、排序和截断 | 刷新证据、过滤失效版本 |
| 用户等很久，模型只跑了 600 ms | 排队、外部工具、重试和并行等待 | 改关键路径，不对所有 Span 求和 |
| 声称已办成，后台没有记录 | 真实回执、超时后的状态查询 | 用有效回执控制成功文案 |
| 普通用户经常被拦 | FPR 与被拦样本的人工复核 | 调整阈值、增加澄清与申诉渠道 |

### 16～20 分钟　记牢三组分母，练一次英文收尾

- **Precision** 的分母是系统拦住的。**Recall** 的分母是真正有风险的。**FPR** 的分母是实际正常的。
- **版本胜率** 要说平局怎么算，还要单独展示硬性失败。**业务成功率** 要说按请求、用户还是任务统计，等多久才算结果成熟。
- **抽样错误率** 要看抽了谁。多保留错误便于查案，整体比例用全量计数或按抽样权重还原。

**最后能把这段英文说顺，就可以开始一轮白板练习。**

> I’d define success using the user’s actual outcome. Before release, I’d replay representative cases, enforce hard constraints and calibrate model judges against human labels. In production, I’d limit exposure, trace each turn and verify sensitive actions in the backend. When a failure is confirmed, I’d fix the responsible component and add a regression case.

[从第一章开始](01-Evaluation-Metrics.md) · [直接练一轮面试](06-Interview-and-Practice.md)
