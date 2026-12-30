# GenAI 系统设计 ｜ 一次聊天如何跑在 GPU 上

**先记一笔订单。** 你问奶茶店客服「这杯能换燕麦奶吗？」它要先读完规则，再写出答案。等第一句话时，你在意 **多久开口**。回答过程中，你在意 **会不会卡**。一百个人同时问时，店长在意 **有多少人能按时拿到正确的回答**。

这三句话就串起了推理引擎、性能优化和多卡并行。整套笔记围绕同一个在线客服展开。数字是便于手算的教学假设，不代表设备保证或线上基准。

## 先认识六个词

| 词 | 第一次读只需记住 |
|---|---|
| 大语言模型 LLM，Large Language Model | 给它一段文字，它能给出「接下来可能出现什么」的分数 |
| 推理 Inference | 使用已经学好的模型生成结果。这里的推理指模型运行过程 |
| 权重 Weights | 训练学到的大量数字，相当于做饮料要遵循的配方 |
| Token | 模型读写文字的小单位。一段话可以拆成很多个 token |
| GPU 与显存 GPU memory | GPU 擅长同时做大量计算。显存是它手边的工作台，既放配方也放每张订单的进度 |
| 服务副本 Replica | 一套能独立完成请求的模型，可以由一张或多张 GPU 共同运行 |

## 从哪里读

| 路线 | 读完能做什么 | 第一遍优先读 |
|---|---|---|
| [01　推理引擎 Inference Engine](01-Inference-Engine.md) | 解释首字等待、逐字卡顿，估算显存，画出一条请求 | 第 1、2、4、5 节 |
| [02　推理优化 Inference Optimization](02-Inference-Optimization.md) | 比较四类缓存，判断量化、剪枝、蒸馏和投机解码的适用条件 | 第 1、2、3 节和末尾选型表 |
| [03　多 GPU 并行 Model Parallelism](03-Model-Parallelism.md) | 把 8 张卡画成可工作的模型组，再区分训练同步和推理通信 | 第 1～5 节。面试涉及训练再读后半篇 |
| [04　系统设计模拟面试与练习](04-Interview-and-Practice.md) | 从需求算到副本数，读一次延迟追踪，用英文讲出取舍 | 先自己答一遍，再对照英文对话 |

解压后保留文件夹结构，用支持 Mermaid 的 Markdown 预览器打开。流程图中，蓝色标出起点，黄色表示要判断的条件，绿色表示结果。每张图旁都有文字或算例。

## 20 分钟面试速记

### 第 0～4 分钟　画出一张能复用的架构图

```mermaid
flowchart TD
    A["用户发来消息"] --> B["入口鉴权并选版本"]
    B --> C{"可用回答命中吗"}
    C -->|命中| D["返回已验证答案"]
    C -->|未命中或禁用| E["分词并进入有界队列"]
    E --> F{"时间和显存够吗"}
    F -->|不够| G["限时等待或拒绝"]
    F -->|足够| H["选健康副本并查前缀"]
    H --> I["Prefill 读题并输出首字"]
    I --> K{"结束或取消吗"}
    K -->|否| J["Decode 续写并推送"]
    J --> K
    K -->|是| L["释放 KV 并让下一单补位"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class C,F,K check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class D,G,L outcome
```

画完补两句。调度器可以根据健康状态、队列和缓存位置与路由器共同选择执行副本。监控同时记录排队、读题、输出间隔与剩余显存，给扩缩容和过载保护提供依据。图里「首字」指首个可见 token，可能是一段文字。

### 第 4～8 分钟　从用户感受倒推指标

| 听到的话 | 先查什么 | 第一件事 |
|---|---|---|
| 「等半天才冒出一个字」 | TTFT，首个 token 延迟 | 拆开网络、队列、分词、Prefill 和首个 token 发送 |
| 「开口挺快，写几下就停」 | TPOT 平均间隔、ITL 单次间隔 | 看长输入抢占、批大小、内存带宽及流式缓冲 |
| 「人一多就慢」 | Goodput、排队时间、活跃 KV 页 | 看有没有空位未及时补人，必要时增加完整副本 |
| 「回答太长就爆显存」 | 每 token KV × 活跃总长度 | 限制 token 预算，分页回收，再评估低精度 KV |
| 「GPU 很忙，客户还在投诉」 | p95、p99 和中途失败率 | 按租户、模型、输入长度分组，查看最慢的一批 |

**两条算式**　输出 101 个 token，首个等 0.5 秒，后面平均 40 ms，总共约 `0.5 + 100 × 0.04 = 4.5 秒`。如果每个 token 的 KV 占 128 KiB，一条长度 4,096 的序列就占 512 MiB，32 条约占 16 GiB。

### 第 8～12 分钟　区分「复用、补位、压缩」

| 直觉 | 说得出英文 | 说得出边界 |
|---|---|---|
| 旧答案可以照用 | Exact / Semantic cache | 权限、时间和关键条件仍要一致 |
| 菜单已经读过 | Prefix cache | 开头连续相同，后面的问题仍要生成答案 |
| 我记得刚写了什么 | KV cache | 省去重算历史，显存随长度增加 |
| 空一个位就补一人 | Continuous batching | 须限制单轮工作量，保护正在输出的用户 |
| 长材料分几次读 | Chunked prefill | 在场用户更平稳，长单自己的等待可能变久 |
| 刻度变粗、删步骤、教学徒 | Quantization、Pruning、Distillation | 分别改变精度、结构、线上模型，均需质量回归 |
| 学徒打草稿，师傅批改 | Speculative decoding | 目标模型仍在线，需测每轮能确认几个 token |

### 第 12～16 分钟　看清要分的是人、层内计算，还是前后工序

| 英文 | 记忆场景 | 面试时主动补一句 |
|---|---|---|
| DP | 多开几家能独立做完一杯的店 | 主要扩总吞吐。推理副本之间不需要同步梯度 |
| TP | 同一道工序几个人一起做 | 经常要交换局部结果，检查高速互联 |
| PP | 一站泡茶，一站封口 | 多单能重叠，单杯仍要走完两站 |
| Hybrid | 每家店里分工，再复制几家 | `DP 2 × TP 2 × PP 2 = 8` 张卡，只有两套完整副本 |

### 第 16～20 分钟　合上笔记，按这个顺序复述

1. **需求**　我服务谁，输入输出多长，峰值多少，首字和出字间隔各要多快。
2. **路径**　入口定模型版本，调度器按预算组批，Worker 读题、续写、推流、回收。
3. **容量**　显存给权重、KV、临时空间各留多少，完整副本实测能接多少达标请求。
4. **取舍**　指出当前最慢的一段，只选一个优先优化动作，说出它可能拖累的指标。
5. **失败**　队满会怎样，卡坏了怎么办，用户停止时如何真正停止计算。

**英文开场可以直接练这段**

> I’ll start with the workload and two user-facing goals, time to first token and smooth streaming. Then I’ll size one replica for the model weights, active KV cache and runtime overhead. I’ll use continuous batching for variable-length requests and scale out based on measured goodput. Finally, I’ll cover overload, cancellation and worker failures.

**最通用的一句心法**　先说谁在等，再找出时间花在哪。省掉最贵的一步，用达标请求数和成本验证。

[开始第 01 章](01-Inference-Engine.md) · [直接练一轮面试](04-Interview-and-Practice.md)
