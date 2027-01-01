# GenAI 估算面试卡｜只背这三句

> **算钱，量乘价。算卡，峰值除单卡。算时间，总活除总速度。**

**第一笔先写答案的单位**　美元、张卡、小时。算完看单位能不能对上。

| 题型 | 白板直接写 | 只提醒自己一件事 |
|---|---|---|
| 多少钱 Cost | 各类 token 数 × 对应每百万单价，求和 ÷ 百万，再加其他费用 | 一次提问可能调模型多次 |
| 几张卡 Inference | 峰值输出 tokens/s ÷ 每卡可用输出 tokens/s，向上取整 | 速度如果按副本报，先算副本数 |
| 练多久 Training | 总训练 tokens ÷ 集群实测训练 tokens/s | 没实测时，稠密全量训练用 `6 × 参数量 × 总训练 tokens ÷ 集群有效 FLOP/s`，得秒 |

**四个换算**

- 每天变每秒，除 **86,400**。心算用 **864 万次/天 = 100 次/秒**。
- 每秒模型调用数 × 平均每次输出量，得到每秒输出需求。
- 留总产能的 20% 空闲，**除以 0.8**。已经留过就跳过。
- GPU 张数 × 运行小时 = **卡时**。卡时 × 每卡每小时单价 = GPU 租金。

## 30 秒直接说

**中文**　我先明确要估的是费用、峰值卡数还是训练时间。费用按实际用量分项计价。在线推理先把用户流量换成高峰每秒需要生成多少 token，再除以一张卡能稳定提供的速度。训练用总工作量除以整个集群的有效速度。最后我会检查显存和延迟，并用真实负载验证最敏感的假设。

**English**　I’ll estimate cost from actual usage. For inference, I’ll convert peak traffic into output tokens per second, then divide by sustainable throughput per GPU and round up. For training, I’ll divide the total work by effective cluster throughput. I’ll check memory and latency limits and validate the key assumptions with a benchmark.

**有数字就套这句**　“We need ___ output tokens per second at peak. Each GPU can safely serve ___, so I’d round up to ___ GPUs.”

**卡住就说**　“I don’t have a benchmark yet, so I’ll state an assumption and show how the estimate changes if it’s off.”

**心算自检**　400 卡时的工作，8 张卡做 50 小时，16 张做 25 小时。假设效率不变、按实际卡时付费，工期减半，账单不变。
