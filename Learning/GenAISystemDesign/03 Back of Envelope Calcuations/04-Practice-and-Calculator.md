# 04 ｜ 先手算，再改数字验证

[速记](README.md) · [单次成本](01-Token-Math.md) · [推理卡数](02-Inference-GPU-Fleet.md) · [训练工期](03-Training-Compute.md)

**练习方法。** 先盖住答案，写下每个数的单位，算完再对照。最后三段 Python 3 都可以独立运行，只用标准库。只想练面试时看表格就够了。

## 1　六张手算卡

| 练习 | 已知条件 | 先在纸上回答 |
|---|---|---|
| A · 用户月账 | 1,950 输入，150 输出，前 1,500 个可缓存，60% 请求完整命中。每百万输入、缓存、输出价为 4、0.4、20 美元。每人每月 100 次，共享费用 0.04 美元 | 每次模型费和每人月成本各多少 |
| B · 三轮工具调用 | 一次用户操作，依次调用模型 3 次，输入为 400、900、1,200，输出为 50、40、110。每百万输入 1 美元、输出 4 美元，无缓存，工具另收 0.0002 美元 | 这次用户操作花多少钱 |
| C · 平均和高峰 | 864 万 DAU，每人每天 10 次，每次输出 300 tokens。峰值 3 倍，单卡可持续 3,000 输出 tokens/s，目标只用 75% | 平均 RPS、平均满载卡数、峰值规划卡数各多少 |
| D · 存储和网络 | 沿用 C。档案也是 864 万份，每份 10 KB。每次记录 2 KB，索引额外 25%，保留 30 天。线上入站 2 KB、出站 8 KB | 档案、交互含索引分别占多少，平均双向带宽各多少 |
| E · 工期倒推 | 模型 1B，单遍 6B tokens，训练 2 遍，单卡有效速度 100 TFLOP/s，希望 24 小时完成，每卡时 2 美元，假设线性扩展 | 总卡时、最少 GPU 和租金是多少 |
| F · 面试追问 | 64 个请求同时解码，某组 4 卡副本压测得到 8,000 输出 tokens/s。系统峰值需要 70,000 输出 tokens/s，先忽略冗余 | 需要几个副本、几张卡，64 要不要再乘 |

## 2　对答案，找出自己算错的那一步

### A　可缓存的长度和实际命中概率分开

冷请求 `(1,950 × 4 + 150 × 20) ÷ 1M = 0.0108` 美元。热请求 `(450 × 4 + 1,500 × 0.4 + 150 × 20) ÷ 1M = 0.0054` 美元。加权平均 `0.4 × 0.0108 + 0.6 × 0.0054 = 0.00756` 美元。月成本为 **0.796 美元**。

### B　只算最后一轮会漏掉前两笔费用

输入共 2,500，输出共 200。总费 `(2,500 + 200 × 4) ÷ 1M + 0.0002 = 0.0035` 美元。上一步的输出若被放进下一步输入，按两次实际发生的计算分别计费。

### C　先求每秒需要写多少，再除以每卡能写多少

平均 `8,640,000 × 10 ÷ 86,400 = 1,000 RPS`。平均输出需求 300,000 tokens/s，满载 **100 卡**。峰值 900,000 tokens/s，每卡可用 `3,000 × 0.75 = 2,250`，需 **400 卡**。实际调度还要检查输入和显存。

### D　容量是字节，带宽是每秒传送量

- 档案 `8,640,000 × 10 KB = 86.4 GB`。
- 交互 `86,400,000 × 2 KB = 172.8 GB/天`。索引每天 43.2 GB。合计每天 216 GB，30 天为 **6.48 TB**，未加档案和副本。
- 入口 `1,000 × 2,000 × 8 = 16,000,000 bit/s`，即 **16 Mbps**。出口按 8 KB 算为 **64 Mbps**。

### E　多租一张卡，工期和总卡时可能走不同方向

总计算量 `6 × 10⁹ × 6 × 10⁹ × 2 = 7.2 × 10¹⁹ FLOPs`。单卡有效速度 10¹⁴ FLOP/s，一共需要 `720,000 卡秒 ÷ 3,600 = 200 卡时`。最少 `向上取整(200 ÷ 24) = 9` 卡。按实际工期连续计费，9 卡约跑 22.22 小时，纯 GPU 租金 **400 美元**。若必须预租整整 24 小时，9 卡租金则为 432 美元。

### F　看分母到底按卡还是按副本

`70,000 ÷ 8,000 = 8.75`，向上取整为 **9 个副本，共 36 张卡**。8,000 是整组 4 卡在该并发下的总吞吐，已经包含批处理效果。不要再乘 64 或乘 4 来放大吞吐。

---

## 3　计算器一 ｜ Token 和月账

把 `hit_rate` 改成 0.60，就能复现 A。这里假设每轮要么命中完整前缀，要么完全未命中，忽略单独的缓存写费。

```python
# 单价均为美元/百万 tokens
input_tokens, output_tokens = 1950, 150
prefix_tokens, hit_rate = 1500, 0.80
input_price, cached_price, output_price = 4, 0.4, 20
requests_per_month, shared_per_month = 100, 0.04
extra_per_request = 0.0  # 只填尚未计入的平均检查、重试等费用
assert 0 <= prefix_tokens <= input_tokens and 0 <= hit_rate <= 1

def model_cost(cached):
    regular = input_tokens - cached
    return (regular * input_price + cached * cached_price
            + output_tokens * output_price) / 1_000_000

cold = model_cost(0)
warm = model_cost(prefix_tokens)
average = (1 - hit_rate) * cold + hit_rate * warm + extra_per_request
monthly = requests_per_month * average + shared_per_month
print("冷请求、热请求、每单均价、每人每月（美元）")
print(*(round(x, 6) for x in (cold, warm, average, monthly)))
```

默认值应得到 `0.0108、0.0054、0.00648、0.688`。把 `extra_per_request` 改成 0.0003，可复现月成本 0.718 美元。

## 4　计算器二 ｜ 从日活推到卡数、存储和网络

按十进制容量单位。若有真实压测，把 `measured_tps` 改成**单卡有效输出 tokens/s**，此时程序会跳过理论带宽和 50% 效率折算。已留余量的服务能力可以配合 `target = 1.0` 使用。

```python
from math import ceil

dau, requests_each, out_tokens = 100_000_000, 10, 500
peak, target = 3.0, 0.80
params_billion, bytes_per_weight = 3, 2
batch, bandwidth_gb_s, efficiency = 32, 2000, 0.50
measured_tps = None
gpus_per_node, hourly_rate, hours = 8, 2.0, 720
profiles, profile_kb = 100_000_000, 10
record_kb, index_ratio, retention_days = 2, 0.25, 30
in_kb, out_kb = 2, 2
assert 0 < target <= 1 and peak >= 1 and 0 < efficiency <= 1

daily = dau * requests_each
rps = daily / 86_400
demand = rps * out_tokens
weights_gb = params_billion * bytes_per_weight
tps = measured_tps
if tps is None:
    tps = batch * bandwidth_gb_s / weights_gb * efficiency
assert tps > 0
base = ceil(demand / tps)
planned = ceil(demand * peak / (tps * target))
nodes = ceil(planned / gpus_per_node)
installed = nodes * gpus_per_node
profile_tb = profiles * profile_kb / 1e9
data_tb_day = daily * record_kb / 1e9
total_tb_day = data_tb_day * (1 + index_ratio)

def mbps(kb):
    return rps * kb * 1000 * 8 / 1e6

print("平均 RPS、单卡输出速度", round(rps, 2), round(tps, 2))
print("平均卡数、规划卡数、整机数、装机卡数", base, planned, nodes, installed)
print("平均配置每小时、每月、12 个月的 GPU 费")
print(*(base * hourly_rate * h for h in (1, hours, hours * 12)))
print("整机配置持续租用一月的费用", installed * hourly_rate * hours)
print("权重 GB、档案 TB", weights_gb, profile_tb)
print("交互 TB/天、索引 TB/天", data_tb_day, data_tb_day * index_ratio)
print("含索引 TB/天、保留期合计 TB", round(total_tb_day, 6),
      round(total_tb_day * retention_days, 6))
print("平均入口和出口 Mbps", round(mbps(in_kb), 2), round(mbps(out_kb), 2))
```

默认结果应有 **1,086 卡、4,070 卡、509 台、4,072 卡**。每日新增含索引 2.5 TB，30 天 75 TB，平均入口和出口各约 185.19 Mbps。这里每个用户请求恰好对应一次推理，档案数可以和日活数分开改。

## 5　计算器三 ｜ 训练多久、花多少、赶工要几张卡

`per_epoch_billion` 填单遍训练 token 数，单位是十亿。如果已经给了全程总 token 数，直接填总数并设置 `epochs = 1`。若给的是单卡实际 TFLOP/s，填进 `peak_tflops` 并把 `efficiency` 设为 1。

```python
from math import ceil

params_billion, per_epoch_billion, epochs = 3, 5, 2
peak_tflops, efficiency, gpus = 200, 0.50, 8
hourly_rate, deadline_hours = 2, 48
assert 0 < efficiency <= 1 and gpus > 0 and deadline_hours > 0

tokens = per_epoch_billion * 1e9 * epochs
flops = 6 * params_billion * 1e9 * tokens
effective_per_gpu = peak_tflops * 1e12 * efficiency
gpu_hours = flops / effective_per_gpu / 3600
wall_hours = gpu_hours / gpus
required = ceil(gpu_hours / deadline_hours)
print("总运算量 FLOPs", flops)
print("工期（小时）、总卡时、GPU 租金（美元）")
print(*(round(x, 3) for x in (wall_hours, gpu_hours, gpu_hours * hourly_rate)))
print("按当前效率倒推截止日期所需的最少卡数", required)
```

默认结果应为 **62.5 小时、500 卡时、1,000 美元、至少 11 卡**。扩卡时把效率改成实测值再算。这里假设稠密模型、每个训练 token 约 6P 次运算，未另加评估和故障恢复时间。

[回到 20 分钟速记](README.md)
