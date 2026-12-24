# ![指标图标](images/metrics.png) Datadog 系统设计｜值班手机为什么在 10:07 响？

早上 10:02，结账服务里的一台机器变慢了。整个服务的平均响应时间才 **116 毫秒**，大多数人没感觉。五分钟后，值班手机响了。你打开看板，想知道三件事。

- 真的有用户在等，还是监控算错了？
- 为什么偏偏等了五分钟？
- 值班群里 30 个人一起打开过去一个月的图，会不会把告警系统也拖垮？

这一组笔记从头设计一套类似 Datadog 的 **Metrics Monitoring Platform（指标监控平台）**。用一场虚构的结账故障走完全程。文中的指标、容量和时间预算是可复算的面试假设。

## 先看懂这一张图

```mermaid
flowchart TD
    S["应用与服务器产生数字"] --> I["采集并批量上报"]
    I --> T[("按时间存储")]
    T --> Q["按条件查一段时间"]
    Q --> D["工程师看图 Dashboard"]
    Q --> E["系统定时检查 Alert Evaluator"]
    R["用户设置规则"] --> E
    E -->|状态变化| N["通知服务找到值班人"]
```

工程师想看时，自己查一次。系统怕你睡着，替你定期查。查到符合条件的异常，再决定叫醒谁。**第一版告警可以复用查询能力。** 真有秒级要求，再给关键规则加流式计算。

## 学习路径

完整解压，用支持 Mermaid 的 Markdown 阅读器打开这个文件，保留 `images/` 目录。图旁也有文字和数字，暂时看不到图时可以直接顺着读。

| 顺序 | 先想一个问题 | 读完能说出的关键词 |
| --- | --- | --- |
| [01 · 需求、数据模型与接口](01-model.md) | 一条线和线上的一个点有什么不同？ | Metric · Label · Series · Sample |
| [02 · 每秒 500 万个点怎么收](02-ingest.md) | 一车装 100 箱，少了车还是少了箱子？ | Agent · Batch · Kafka · Backpressure |
| [03 · 标签为什么能拖垮系统](03-cardinality.md) | 加地区可能没事，加请求编号为什么危险？ | Cardinality · Quota · Admission control |
| [04 · 一个月的数据怎么秒开](04-query.md) | 一张图要读 2.592 亿个点，能提前做什么？ | TSDB · Rollup · Query splitting · Redis |
| [05 · 平均值与 p99](05-percentiles.md) | 两台机器上报 p99，为什么还算不出整体 p99？ | Histogram · Sketch · Weighted average |
| [06 · 触发、乱序与通知](06-alerts.md) | 等五分钟才报警，怎样还能满足一分钟延迟？ | Window · Polling · Flink · Deduplication |
| [07 · 完整架构与故障恢复](07-reliability.md) | 监控系统本身坏了，谁负责发现？ | HA · Replay · Checkpoint · Watchdog |
| [08 · 20 分钟复习与自测](08-review.md) | 不看答案，能画出白板图、算出四个量级吗？ | 速记表 · 故障推演 · 15 道自测 |
| [09 · 英文模拟面试](09-interview.md) | 怎么用短句解释选择和代价？ | Main flow · Follow-ups · 30-second answer |

**第一次读**，先读 01，再跳到 05 和 06 看完结账故事。第二遍读 02、03、04、07，理解这套系统怎么撑起大规模流量。

**面试前只剩 20 分钟**，从 [08](08-review.md) 开始，最后跟读 [09](09-interview.md)。

## 记忆只保留四个动作

| 动作 | 生活直觉 | 设计里对应的选择 |
| --- | --- | --- |
| **攒** | 快递装满一车再发 | Agent 批量发送，Kafka 缓冲短时积压 |
| **限** | 给常用分类建抽屉，别给每张小票建抽屉 | 限制标签组合、查询范围和租户用量 |
| **算** | 查月报先翻日结表，想看慢顾客得留分布 | 预聚合、缓存历史块、保留能合并的统计量 |
| **报** | 烟雾探头负责发现，值班台负责叫人 | 评估与通知分开，重试、分组、去重、独立巡检 |

> **开场练习**　“I’ll separate continuous writes, bursty dashboard reads, and time-sensitive alerts. Each path has a different bottleneck.”

[从一条真实格式的指标开始 →](01-model.md)
