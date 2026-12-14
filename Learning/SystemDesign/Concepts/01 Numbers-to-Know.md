# Numbers to Know：从零建立系统设计数字直觉

## 你最终要会做什么？

不是记住一百个数据库 benchmark，而是看到一个需求，就能主动问规模、把规模换算为服务器承受的工作量，再说明为什么选择某种架构。

整套笔记使用十进制近似（1K=1000）；所有业务规模、文件大小、硬件能力都是教学假设或数量级示例，实际产品要确认需求并压测。英文关键词和英文话术可以直接用于面试。原笔记中的八个主题均已覆盖，并扩充了 DAU/MAU、图片大小、网络带宽和需求澄清。

## 学习顺序

1. [01 数字与数据大小](01%20数字与数据大小.md)：只学 K/M/B、Byte、文件大小、存储。
2. [02 流量与网络](02%20流量与网络.md)：DAU、MAU、QPS、Peak、Bandwidth、Concurrency。
3. [03 从数字到架构](03%20从数字到架构.md)：DB、Cache、服务器、Queue、瓶颈。
4. [04 面试开口模板](04%20面试开口模板.md)：直接朗读英文；六套题型和完整对话。
5. [05 心算练习与速记卡](05%20心算练习与速记卡.md)：每天练十分钟，最后一页可单独打印。

## 最小必背的 5 个锚点

| 锚点 | 记忆方式 |
|---|---|
| 1K / 1M / 1B | 3 个零 / 6 个零 / 9 个零 |
| 1 KB | 一条小文本消息（假设含元数据） |
| 1 MB | 一张压缩照片（假设） |
| 1 day ≈ 100K seconds | 一天实际 86,400 秒，估算用 100,000 |
| 1 Gbps = 125 MB/s | 小 b 是 bit，大 B 是 Byte，除以 8 |

## 一道题只问这四个方向

**谁在用？一天做几次？每次多大？结果要多快、多准、留多久？**

```mermaid
flowchart TD
    A[用户数与活跃度] --> B[每天发生多少操作]
    B --> C[平均与峰值 QPS]
    B --> D[每天写入多少数据]
    C --> E[每秒传输多少数据]
    C --> F[同时在处理多少请求]
    D --> G[总存储量]
    E --> H[选择架构与识别瓶颈]
    F --> H
    G --> H
```

**不要每道题都算完所有项目。** 文字聊天重在连接数、消息流量和可靠性；照片视频重在带宽与存储；抢票重在热点和一致性；AI 推理重在并发、token 吞吐与 GPU。算出来要能改变架构才值得花面试时间。

## 7 天练习

| 天 | 学习目标 | 练习 |
|---|---|---|
| 1 | 大小单位 | 读 01，练 1M×1KB 等四个口诀 |
| 2 | 流量 | 读 02 前半，练 DAU→每天操作→QPS |
| 3 | 网络 | 读 02 后半，练 Mbps 与 MB/s 转换 |
| 4 | 架构 | 读 03，讲清数字为什么导致 Cache 或 CDN |
| 5 | 开口 | 朗读 04 中通用模板和聊天模板 |
| 6 | 迁移 | 朗读视频、限流、实时流、AI 模板 |
| 7 | 模拟 | 用 05 随机挑题，3 分钟说完需求和估算 |

## 心法

> 先问需求，再说假设；先算单位，再算峰值；先找瓶颈，再选技术。


---

# 01 数字与数据大小：用生活物品记住数量级

## 1. 英文数字不用翻译成万和亿

K = Thousand，M = Million，B = Billion。它们是数量单位，不是文件单位。面试说 ten million，比先说一千万再翻译自然得多。

| 英文 | 数字 | 中文 |
|---|---:|---|
| 1K | 1,000 | 千 |
| 10K | 10,000 | 万 |
| 100K | 100,000 | 十万 |
| 1M | 1,000,000 | 百万 |
| 10M | 10,000,000 | 千万 |
| 100M | 100,000,000 | 一亿 |
| 1B | 1,000,000,000 | 十亿 |

把 K/M/B 想成三个相邻的钱箱，每个箱子装 1000 个前一个单位。记住 1000K=1M，1000M=1B。只要每隔三个零画一道线，就能看出数量级。

例如 25,000,000 = 25 | 000 | 000 = 25M。2.5B = 2500M。

## 2. 什么是 bit、Byte？

电脑中的信息最终是 0 和 1。一个 bit 是一个小开关，只有两种状态；8 个 bit 合起来就是一个 Byte（B）。一组 8 位可以有 256 种不同组合。

```text
bit:    0
byte:   01000001    (ASCII 字符 A)
```

一个英文字母通常占 1 Byte（ASCII / UTF-8 中的 ASCII 字符）；常见汉字在 UTF-8 中通常占 3 Bytes；很多 emoji 占 4 Bytes 或更多，组合 emoji 可能由多个码点组成。不要把字符数直接当字节数。

```python
len('hello'.encode('utf-8'))  # 5
len('你好'.encode('utf-8'))   # 6
```

一条 20 字的中文消息正文可能只有 60 Bytes。为什么面试中却说 1 KB？因为服务器还会保存用户、消息 ID、时间戳、会话 ID、状态和序列化开销。这 1 KB 是便于估算的整条消息记录假设，不是说一句话本身有 1000 字节。

```json
{
  "message_id": "m123",
  "conversation_id": "c42",
  "sender_id": "u100",
  "body": "今天吃什么？",
  "created_at": "2026-01-01T12:00:00Z"
}
```

JSON 中字段名也占空间。二进制协议、压缩、数据库行格式、索引都会改变实际存储量。

## 3. 数据大小的五级台阶

```text
B --×1000--> KB --×1000--> MB --×1000--> GB --×1000--> TB --×1000--> PB
```

| 单位 | 大白话 |
|---|---|
| 1 KB | 一张小纸条 |
| 1 MB | 1000 张这样的小纸条，或者一张普通压缩照片 |
| 1 GB | 1000 张 1 MB 照片 |
| 1 TB | 100 万张 1 MB 照片 |
| 1 PB | 10 亿张 1 MB 照片 |

这里使用十进制。真实二进制单位 KiB=1024 B，MiB=1024 KiB。估算时不必用 1024；说清采用 decimal approximation 即可。

## 4. 图片为什么比文字大那么多？

图片不是一个字符，而是很多小格子组成。每个格子叫 Pixel（像素）。假设一张 1000×1000 的 RGB 图片，每个像素用红绿蓝三个 Byte：

```text
1000 × 1000 pixels × 3 B/pixel = 3 MB (raw RGB)
```

实际 JPEG/WebP 会压缩，所以文件可能比原始数据小很多。比如假设压缩后 1 MB。分辨率、画面内容、压缩质量都影响大小。

大白话：用彩色马赛克拼一张照片，每块砖都要记录颜色；写一句话只需要记录几个字。压缩就像发现有一大片蓝天，改用简短的描述保存，而不是逐格记录（仅为直觉，并非 JPEG 的具体算法）。

| 数据类型 | 面试可先假设 | 说明 |
|---|---:|---|
| UUID | 16 B 二进制 / 常见文本 36 B | 表示方式不同 |
| 时间戳 | 8 B（64-bit 整数） | 文本表示可能更大 |
| Click event / Log event | 0.5–2 KB | 先取 1 KB |
| Chat message | 1 KB | 包含部分元数据 |
| User profile | 1–5 KB | 不包含头像文件 |
| Thumbnail | 100 KB | 图片大小差异很大 |
| Compressed photo | 1 MB | 大图可取 5 MB |
| 1 min compressed video | 30 MB | 假设编码码率 4 Mbps |
| Movie | 1–5 GB | 取决于长度和码率 |

视频是许多画面随时间播放，并有音频。编码器会压缩重复信息，所以不能把每一帧原始像素大小直接乘帧数来估算压缩视频。视频常以 bitrate（每秒多少 bit）描述，详见 02。

### 面试开口

> For simplicity, I'll assume each text message is about one kilobyte including metadata, and each compressed image is about one megabyte. Does that sound reasonable?

## 5. 四个不用长乘法的公式

| 记忆式 | 结果 | 生活例子 |
|---|---|---|
| 1K × 1 KB | 1 MB | 一千条消息 |
| 1M × 1 KB | 1 GB | 一百万条消息 |
| 1M × 1 MB | 1 TB | 一百万张照片 |
| 1B × 1 MB | 1 PB | 十亿张照片 |

怎么推出来？1M = 1000×1000。拿 1M 张照片，每 1000 张凑成 1 GB，一共 1000 GB = 1 TB。

例：10M 条消息，每条 2 KB。不用写所有零，先算 10×2=20，再记 1M×1KB=1GB，所以答案 20 GB。

## 6. Storage：每天产生多少，一共留多久？

把服务器想成仓库。每天送进来 10 箱，保留 30 天，需要 300 箱空间。不是每天送 10 箱就只需要 10 箱的仓库。

```text
Daily raw storage = records/day × bytes/record
Total raw storage ≈ daily storage × retention days
Physical storage ≈ raw storage × replication factor + other overhead
```

例 A：聊天系统每天 10M 条消息 × 1 KB = 10 GB/day。

- 保留 30 天：300 GB。
- 保留一年：10 × 365 = 3650 GB = 3.65 TB。
- 如果复制因子 RF=3（总共三份，不是原件再加三份）：约 10.95 TB。
- 索引、数据库行开销、备份、压缩、增长趋势尚未算进去。

例 B：照片系统每天 10M 次上传 × 1 MB = 10 TB/day。保留 30 天是 300 TB，保留一年 3.65 PB（假设流量不变）。同样的操作数，图片比文字大 1000 倍。

例 C：混合消息。每天 10M 消息，其中 1% 包含一张 1 MB 图片。所有消息元数据 10GB/day，图片 100K×1MB=100GB/day，合计 110GB/day。仅 1% 的图片就占绝大部分空间。这里假定图片附加在 1 KB 消息记录之上。

```mermaid
flowchart LR
    U[用户上传照片] --> A[API 服务]
    A --> O[(Object Storage: 图片文件)]
    A --> D[(Database: ID 与 metadata)]
    C[客户端读取] --> CDN[CDN]
    CDN --> O
    C --> A
```

大文件放 Object Storage 是因为它更适合大对象的持久保存和传输；数据库保存结构化元数据，便于查询、权限检查、事务。可以用签名 URL 让客户端直传对象存储，减少 API Server 搬运大文件，但必须限制权限、大小、有效期并处理未完成上传。

## 7. 容量不是吞吐量

一个仓库能装 100TB，不代表它的门每秒能通过 100TB。Storage 是总库存；Throughput 是每秒搬多少货；Latency 是搬一件货等多久。

现代机器可能配数百 GB RAM、数十 TB SSD，特殊大内存机器可达 TB 级。不要看到 200GB 数据就自动说 Sharding。先看是否能装下、工作集是否能在内存、CPU/IOPS/网络是否过载、故障恢复是否满足要求。硬件价格与性能随配置变化，面试数字不代表当前产品承诺。

| 位置 | 大白话 | 适合放什么 |
|---|---|---|
| RAM | 手边书桌，快但容量较贵、通常断电不保留 | 热数据、缓存 |
| SSD | 家里书架，有持久空间 | DB 数据、索引 |
| Object Storage | 大型仓库，通过网络访问 | 图片、视频、备份、原始事件 |

### 本章心法

> 文字按 KB，图片按 MB；百万乘 KB 得 GB，百万乘 MB 得 TB。先算每日增量，再算保留多久；大文件和可查询的元数据分开存。


---

# 02 流量与网络：用户、QPS、Peak、Bandwidth、Concurrency

## 1. DAU、MAU、CCU：不要把注册用户当成在线用户

想象一家幼儿园有 100 个注册家庭，一个月里有 80 个家庭来参加过活动，今天有 50 个家庭来，下午三点同时在教室里有 20 个家庭。这四个数字回答不同的问题。

| 术语 | 英文全称 | 大白话 |
|---|---|---|
| Registered Users | Registered Users | 总共注册了多少人 |
| MAU | Monthly Active Users | 这个月有多少不同的人至少活跃一次 |
| DAU | Daily Active Users | 今天有多少不同的人活跃 |
| CCU | Concurrent Users | 同一时刻有多少人在线/使用（需定义在线） |
| QPS | Queries Per Second | 每秒多少查询；面试常泛指请求 |
| RPS | Requests Per Second | 每秒多少请求 |
| TPS | Transactions Per Second | 每秒多少事务 |

MAU 和 DAU 都是去重的人数，不是请求数。DAU 也不等于 CCU。

例：100M 注册用户、10M MAU、2M DAU。今天的 2M 人可能分散在全天登录，并不是同时在线 2M。DAU/MAU=20% 可以是活跃度指标，但没有万能比例。如果面试官只给 MAU，可以问 DAU，或者明确假设 DAU=20% MAU；不是把 MAU 除以30，因为同一个人一个月可能每天都来。

> How many daily active users should we design for? Do we have an estimate of peak concurrent users?

如果只给 10M MAU：

> Since we only have MAU, I'll assume 20% are active on a typical day, giving us two million DAU. I'll keep this as an assumption.

## 2. 从用户数算出 QPS：三个乘除

先别想服务器。想象一家咖啡店，一天来 100 位顾客，每位买 2 杯咖啡，全天卖 200 杯。要知道每秒平均卖多少，就要除以营业时间的秒数。

系统设计采用全天 24 小时的平均值时：一天有 24×60×60=86,400 秒，心算可以用 100K seconds，误差约14%（得到的 QPS 比精确值低约13.6%）。如果已知实际只在8小时营业，就不能用全天平均来表示营业期。

```text
Daily requests = DAU × requests/user/day
Average QPS ≈ daily requests ÷ 100K
Peak QPS = Average QPS × assumed peak factor
```

| 每天请求量 | 全天平均 QPS（用100K秒） |
|---:|---:|
| 100K/day | 1 |
| 1M/day | 10 |
| 10M/day | 100 |
| 100M/day | 1K |
| 1B/day | 10K |
| 10B/day | 100K |

### 例子：WhatsApp（教学规模，不是真实产品数据）

假设 10M DAU，每人每天发 20 条消息。

1. 每天发送：10M×20=200M messages/day。
2. 平均发送：200M÷100K=2K messages/s（精确约2315/s）。
3. 假设高峰是平均5倍：约10K/s（精确约11.6K/s）。

一句英文：

> With ten million daily active users sending twenty messages each, we get two hundred million messages per day. Using roughly one hundred thousand seconds per day, that's about two thousand messages per second on average. Assuming a five-times peak, I'd design for roughly ten thousand messages per second, plus headroom.

注意：这是发送消息的速率，不是所有 API QPS。还有登录、读取历史、上传图片、推送、ACK 等。需要分别估算。

## 3. Peak（峰值）是什么？

餐厅平均每小时来100人，但中午12点到1点可能来500人。如果只雇足够服务100人/小时的员工，中午就会排长队。

Peak QPS 就是某个高峰时间尺度内的最大或设计目标请求速率；需要说明是 1 秒、1 分钟还是其他窗口的峰值。平均值告诉你长期工作量，峰值告诉你短期处理能力可能需要多大。

```mermaid
flowchart LR
    A[全天平均 2K/s] --> B[假设5倍流量高峰] --> C[设计目标约10K/s] --> D[再考虑容量余量与故障]
```

5x、10x 只是教学假设，没有万能倍数。抢票、Flash Sale、直播可能出现更集中峰值。例如 1M 用户在10秒内各请求一次，就是100K QPS；即使全天只发生这一件事，全天平均也只有约10 QPS。此时不能用5倍平均值设计。

问法：

> Is the traffic fairly steady, or do we expect large bursts, such as during a ticket sale? Do we have a peak requests-per-second target?

如果没有数据：

> I'll use a five-times peak-to-average ratio for a first-pass estimate. For a flash sale, I would estimate the burst directly instead.

## 4. Read QPS 和 Write QPS 为什么要分开？

朋友圈：发一条帖子是一次业务写，但100人看到它，是100次阅读。Read-heavy system 的读远多于写。日志摄取则可能每条都写、平时很少查，是 Write-heavy system。

例：1M DAU，每人每天读100次、写10次。

| | 每天 | 平均 | 假设5x峰值 |
|---|---:|---:|---:|
| Read | 100M | 1K/s | 5K/s |
| Write | 10M | 100/s | 500/s |

读写比 10:1。不要直接把 API 请求数等同于 DB 操作数。一次 Feed API 可能查20条帖子、用户信息、点赞数：若平均触发10次数据库操作，5K Read RPS 就可能变成50K DB read ops/s。这个叫 Read Amplification（读放大）。合并查询、缓存、批量加载可以减少它。

> For every write, how many reads do we expect? I'll estimate them separately because the read and write paths may need different scaling strategies.

## 5. Bandwidth：一根水管每秒能流多少水

Bandwidth 是传输能力，不是文件大小，也不是时间。水管越宽，每秒通过的水越多。

- Data size = 桶里的水有多少（MB）。
- Bandwidth = 水管每秒能送多少（MB/s 或 Mbps）。
- Latency = 从打开水龙头到收到水的等待时间（ms）。
- Throughput = 实际传输了多少，可能低于最大带宽。

### 小 b 和大 B：最重要的区别

网络常用 bit/s，例如 Mbps、Gbps。文件用 Byte，例如 MB、GB。8 bits = 1 Byte。

| 网络带宽 | 理论字节速率 | 下载1MB至少需要 |
|---|---:|---:|
| 8 Mbps | 1 MB/s | 1 s |
| 100 Mbps | 12.5 MB/s | 0.08 s |
| 1 Gbps | 125 MB/s | 0.008 s |
| 10 Gbps | 1.25 GB/s | 0.0008 s |

实际传输还受网络协议、拥塞、RTT、服务器、客户端等影响。表里是理想的纯传输时间，不是端到端下载延迟。

```text
Mbps ÷ 8 = MB/s
MB/s × 8 = Mbps
Transfer time (s) = size (MB) ÷ bandwidth (MB/s)
```

例：家里的网络是100 Mbps，下载100 MB 文件。100÷8=12.5 MB/s。100÷12.5=8秒。不是1秒，因为 Mbps 不等于 MB/s。

## 6. 服务器带宽怎么算？看每秒搬多少个包裹

公式：**Bandwidth = requests per second × bytes per request**。上传算 ingress（入站），下载算 egress（出站），分别计算。这里的 QPS 是对应数据实际传输的次数，不一定等于业务 API 总 QPS。

| 每秒发生的操作 | 单次数据 | 每秒字节流量 | 网络 bit/s |
|---|---:|---:|---:|
| 10K 文本消息 | 1 KB | 10 MB/s | 80 Mbps |
| 10K 图片上传 | 1 MB | 10 GB/s | 80 Gbps |
| 1K 缩略图下载 | 100 KB | 100 MB/s | 800 Mbps |
| 100K 小事件 | 1 KB | 100 MB/s | 800 Mbps |

看出区别了吗？10K 条文字和10K 张照片拥有同样 QPS，却有1000倍带宽差别。

### Instagram：上传少，下载多

假设每秒上传100张 1MB 照片：100 MB/s=800 Mbps ingress。

每张照片被100人看一次，稳定状态下平均每秒有10K 次照片下载（假设每次都取完整图）：10 GB/s=80 Gbps egress。带宽主要在下载方向。不能让一个 API server 搬所有照片。考虑 Object Storage + CDN，缩略图和压缩，多区域边缘缓存。CDN 减少回源流量，不消除客户端总下载量。

### 视频：不用数照片，直接用 bitrate

假设视频平均码率4 Mbps（包含要估算的音视频数据），每秒约0.5 MB，一分钟30 MB，一小时约1.8 GB。100K 人同时观看，每人4 Mbps，总出站约400 Gbps。此时用 CCU × bitrate，而不是 DAU × bitrate，因为视频在观看期间持续传输。

> At a bitrate of four megabits per second, one hundred thousand concurrent viewers would require about four hundred gigabits per second of delivery bandwidth. That makes a CDN important.

## 7. Fan-out：发一次，不一定只送一份

在家打印一张通知给老师是1次写；给100个家长每人发一份就是100次送达。

```mermaid
flowchart LR
    S[1条消息] --> P[持久保存1次]
    P --> A[在线用户A]
    P --> B[在线用户B]
    P --> C[在线用户C]
```

假设10K messages/s，平均每条向5个在线接收者各发送1KB，服务器出站50K deliveries/s×1KB=50 MB/s=400 Mbps（不含 ACK、重试、协议）。一个有百万粉丝的直播间要特别关注单个热点的 fan-out，不能只看平均值。

> What's the average and maximum number of recipients per message? I'll estimate fan-out separately from the incoming write rate.

## 8. Latency、RTT：水管再宽，距离也存在

想象你给远方的店打电话。问一句、等一句回来是一个 Round Trip（RTT）。同机房网络 RTT 常是亚毫秒级，同一区域跨可用区可能是毫秒级，跨区域可能几十到上百毫秒；这些是数量级直觉，不是固定值。

假设跨区一次 RTT=80ms，依赖顺序的三次 RPC：至少约240ms 的网络往返时间，加处理、排队等额外耗时。三个独立 RPC 并行，网络等待大约取最慢一次，而非简单加和。并行仍会增加瞬时负载，也可能有尾延迟。

```mermaid
sequenceDiagram
    participant A as API
    participant B as Service
    A->>B: Request 1
    B-->>A: Response 1 (RTT ~80ms)
    A->>B: Request 2
    B-->>A: Response 2 (RTT ~80ms)
    A->>B: Request 3
    B-->>A: Response 3 (RTT ~80ms)
```

重要区别：Latency 可以是单向或端到端，RTT 是往返。1Gbps 大水管不代表跨洲请求立刻到达。传一个小 JSON 时，往往往返和排队比发送字节本身更重要。大视频则可能受传输带宽支配。

P50 是中位延迟；P99=200ms 表示约99%的观测请求不超过200ms，不是每个请求都能200ms完成。面试问延迟目标时要区分 P95/P99、首包时间、完整响应时间、数据新鲜度（freshness）。

> Do we have a p95 or p99 latency target? And is that for the end-to-end request or the time until the first update?

## 9. Concurrency（并发）：每秒来多少 vs 同时有多少

想象一家餐厅，每分钟进来10人，每人平均停留30分钟。稳定时，店里平均有300人。这不是因为每分钟进来300人，而是前面来的客人还没走。

Little's Law：

```text
L = λ × W
Average in-flight requests = arrival rate (requests/s) × average time in system (s)
```

| 到达速率 | 平均耗时 | 平均在途数 |
|---|---:|---:|
| 1K/s | 10ms = 0.01s | 10 |
| 1K/s | 200ms = 0.2s | 200 |
| 1K/s | 2s | 2K |
| 20K generations/s | 6s | 120K |

这是稳定系统的长期平均，不保证峰值和尾部容量。耗时包括排队时应把队列也算在系统边界里。

AI 例子：假设每秒200个新生成，每个平均20秒，就有约4K 在途生成。若每个生成需要50 output tokens/s，则总输出约200K tokens/s；也可以用200 requests/s×1000 tokens/request=200K tokens/s（假设每个请求平均1000输出token）。GPU 数量还要看模型、输入 tokens、batch、KV cache、延迟 SLA，不能把一个请求直接等同一张 GPU。

长连接例子：1M 在线聊天用户，每人保持一个 WebSocket，就是1M 条连接，即使几乎没人发消息。连接数不等于每秒消息数。假设每条连接平均占20KB 内存，总计20GB；这只是教学参数，必须测量实际 socket/TLS/buffer 开销。若每台服务器压测能安全承载50K连接，至少20台再加故障余量。

## 本章心法

> 人数不是请求数；请求数不是并发数；QPS 不是带宽；峰值不是全天平均。先把单位写出来，再乘除。


---

# 03 从数字到架构：算完以后应该说什么？

本章目标：不要为了展示数学而计算。计算的最后一句永远是：**That means I would...（所以我会选择……）**。

## 1. 一家咖啡店的四个瓶颈

| 瓶颈 | 咖啡店 | 系统 |
|---|---|---|
| Capacity | 仓库装不下原料 | 数据存储或 RAM 不够 |
| Throughput | 每秒做不出那么多咖啡 | CPU、DB IOPS、Redis ops/s 不够 |
| Latency | 一杯咖啡等太久 | RPC、查询、排队太慢 |
| Bandwidth | 送货的路太窄 | 网络 ingress/egress 饱和 |

这些瓶颈可以独立发生。例如单张图片是1 MB，每秒1张，带宽不大但存1年约31.5 TB。相反，每秒读取同一张1 MB图片10K次，总数据只有1 MB，网络却要80 Gbps。

```mermaid
flowchart TD
    A[确认瓶颈] --> B{主要受什么限制}
    B -->|查询代价高| C[Index / Batch / Query optimization]
    B -->|重复读很多| D[Cache / CDN]
    B -->|不同数据并行读写| E[Sharding / Read replicas]
    B -->|CPU计算多| F[More workers / Batching]
    B -->|短期流量突发| G[Queue / Rate limiting]
    B -->|大文件与网络| H[Object Storage / CDN]
```

## 2. 哪些硬件数字值得记？

不要把面试笔记的数字当成供应商保证。以下来自原笔记的数量级锚点和教学扩展；真实性能依赖操作复杂度、硬件、并发、网络、持久化策略和 SLA。面试如果需要 sizing，请明确给出 measured/assumed safe capacity，而不是武断地说一台必然能承载多少。

| 对象 | 初步直觉 | 什么时候不成立 |
|---|---|---|
| 本机内存 | 非常快，无网络调用 | 内存大小、GC、锁竞争影响 |
| Redis | 简单小命令可用 100K ops/s 作教学估算；亚毫秒到数毫秒 | Lua、热键、大 value、网络、持久化 |
| 有索引的 DB 点查 | 数毫秒数量级 | 慢 SQL、缺索引、大数据返回 |
| DB 写提交 | 5–15ms 是示意范围 | WAL/fsync、批量、复制、跨区 |
| 单主库写入 | 简单负载可达到万级 TPS 的数量级，不是通用上限 | 多索引、事务、热点、磁盘 |
| 应用服务器 | 没有通用 QPS；根据 CPU/I/O 压测 | API 的业务成本不同 |
| SSD | 持久化且通常比 HDD 随机访问快 | IOPS、吞吐、并发、写放大限制 |
| 跨区 RPC | 几十到上百毫秒数量级 | 地理位置与网络路径不同 |

别背毫秒小数点后几位。你真正要记住：内存访问通常比远程调用便宜；跨区域往返很贵；一次操作的延迟不能直接推出系统最大吞吐。

例如 DB 每个查询耗时10ms，不代表只能100 QPS。若有很多独立查询同时执行，它可能承载更多。并行能力、CPU、锁、I/O 资源才是关键。反过来一个10ms的 CPU-bound 操作，单核连续做约100个/秒，这是基于 CPU service time 而不是端到端延迟。

## 3. Cache：先算命中率，再算 DB

假设100K read QPS，缓存命中率99%。每100个读只有1个回源（假设每次 miss 只查询 DB 一次）。

```text
DB read QPS = cache-facing read QPS × (1 - hit rate)
```

| Hit Rate | DB QPS（原始100K） |
|---:|---:|
| 0% | 100K |
| 90% | 10K |
| 95% | 5K |
| 99% | 1K |

命中率从99%变95%，DB压力变5倍，不是多4%。缓存宕机时，回源负载可能达到100K，远超按1K设计的 DB。保护措施：single flight、限量回源、stale-while-revalidate（仅在业务允许旧数据时）、熔断、限流。

原笔记例子：50K read QPS×5%=2500 DB read QPS。

### 什么时候先考虑 Cache？

- 很多用户反复读同样的数据，如公开热门帖子、商品信息、URL mapping。
- 可接受一定陈旧程度，或者有可靠的失效机制。
- 不是每个请求都查完全不同的数据；缓存命中率太低就可能不值得。

> Assuming a 95% cache hit rate, fifty thousand read requests per second translate to about twenty-five hundred database reads per second. I'd also protect the database against cache outages.

## 4. 服务器台数：需求除以安全处理能力

假设峰值2400 RPS。一个请求真正占用 CPU 10ms（不是网络等待的10ms），每台8核机器，每秒总共约8 CPU-seconds。

```text
CPU per request = 0.01 CPU-second
Theoretical capacity = 8 / 0.01 = 800 RPS
Target utilization = 60%
Illustrative safe capacity = 800 × 0.6 = 480 RPS
Number of instances = ceil(2400 / 480) = 5
```

为什么不能跑满100%？排队延迟会变大，负载不均、机器故障和突发任务会使服务变慢。五台刚好覆盖假设负载，若要容忍一台故障，至少六台并验证剩余五台是否真能在 SLA 下处理2400 RPS。跨 AZ 故障还需要独立计算。若真实瓶颈不是 CPU，以上估算就要替换为压测结果。

另一个通用例：峰值20K RPS，每台压测得到安全容量2K RPS，至少10台，N+1为11台；若还希望额外30%负载余量，按26K/2K=13台，再根据故障目标决定是否加机器。不要重复把同一个 headroom 算两遍。

> Assuming each instance can safely handle two thousand requests per second under our latency target, we'd need at least ten instances for twenty thousand peak RPS. I'd add capacity for failures and uneven load, then validate this with load testing.

### Redis / DB / Kafka 同样用这个框架

假设 Rate Limiter 需要1M checks/s。一个 Redis primary 实测安全容量50K checks/s（不是命令数），至少20个 primary shards，另配副本和余量。

如果只有 ops/s，且每次检查需要两次命令，那么必须先算 command ops/s；如果用 Lua 封装成一个原子调用，它是一次调用但内部仍做多步工作，不能当作简单 GET 的吞吐量。热点键可能集中到单节点，分片不是万能。

## 5. Queue：蓄水池能吸收短暂高峰，不能创造处理能力

大白话：水龙头流入10L/s，出水口只能流出6L/s，每秒多出4L，水箱只是暂时装着。若水一直进得比出得快，最终溢出。

```mermaid
flowchart LR
    A[Incoming 10K/s] --> Q[Queue: 每秒积压4K] --> W[Workers process 6K/s]
```

假设峰值10K events/s 持续60秒，Worker 处理6K/s。

```text
Backlog growth = 10K - 6K = 4K/s
Backlog after 60s = 4K × 60 = 240K events
```

高峰结束后，流入降为1K/s，Worker仍处理6K/s。追赶速度5K/s，所以清空积压约48秒。注意要扣掉新进入的1K/s。若每条1KB，240K条约240MB raw backlog，不含副本等开销。

如果长期流入10K/s，处理6K/s，队列永远追不上。应该扩容、限流、批处理、降级，或者允许明确的丢弃策略（只有业务允许时）。还需要告警 consumer lag、最老消息 age、queue 容量、retry 和 DLQ。

> A queue absorbs temporary bursts, but it doesn't solve sustained overload. I'll size consumers to keep up with the long-term arrival rate and estimate how quickly they can drain peak backlogs.

## 6. Read Replica vs Sharding：复印还是分库存？

假设数据库有1TB数据、10K writes/s、80K reads/s。

- Read Replica 是复印同样的书。每个完整副本仍存1TB，读取可以分散；主库仍负责写。异步复制可能有 lag，关键读取要考虑 read-your-writes 或 leader。
- Sharding 是将不同书分到不同分店。若数据均衡，4个 shard 各约250GB，各自处理一部分读写。若流量也均衡，写流量约2500/s/shard；hot key、跨分片查询、rebalancing 会改变结果。
- Replication 和 Sharding 可以一起使用：每个 shard 有主节点和副本。

是否分片要由容量、写吞吐、热点和操作复杂度决定，不是因为看到 TB 就自动分片。

## 7. Network：流量费用、端到端延迟和跨区路径

网络还有钱的问题。假设每日向用户发送1TB数据，30天就是30TB egress。若题目给出单价 P $/GB，费用粗略为30,000×P。这里没有假设具体云厂商单价，因为产品与区域不同。CDN 命中率影响 origin egress 和延迟，但用户仍需要收到相同内容，边缘传输也可能收费。

优化顺序：尽量减少每个请求传输的字节、减少重复传输、复用连接、减少串行 RTT、把频繁交互服务放在近处。压缩降低带宽但增加 CPU，批处理减少 RTT 但可能增加等待，跨区复制提高地域可用性但增加成本与一致性难度。

## 8. 算完用一句决策收尾

| 算出来的现象 | 可以怎样解释 |
|---|---|
| 1M 张图/day = 1TB/day | I'd store media in object storage and keep metadata in the database. |
| 100K viewers × 4Mbps = 400Gbps | I'd use a CDN to distribute video traffic close to viewers. |
| 1M idle sockets | I'd separate connection management from stateless business services. |
| 100K read/s, 99% hit | A cache could reduce origin read pressure significantly. |
| 1M checks/s, 50K checks/s per shard | I'd shard the shared rate-limit state by a stable identity. |
| 10K in, 6K out briefly | I'd buffer bursts and scale consumers based on lag. |

## 本章心法

> 容量看仓库，吞吐看收银台，延迟看等多久，带宽看水管。先用数字找到最吃资源的一段，再选技术；不要根据用户数直接猜机器数。


---

# 04 面试开口模板：不用现场发明句子

## 0. 最重要的策略

系统设计不是听到题目就画 Redis、Kafka、Load Balancer。先跟面试官确定目标。在不知道具体数字时，提出可修改的合理假设比沉默好。你不需要把问题全部问完；选择最影响架构的两三个，面试官如果已给出信息就直接复用，不重复问。

这份笔记是朗读稿。短句优先，不用背长篇复杂英文。每套模板按 **Scope → Scale → Quality → Estimate → Decision** 排列。

## 1. 万能开场：所有题目都能用（30–60秒）

> Before jumping into the design, I'd like to clarify the scope and scale. Then I'll make a few rough estimates to guide the architecture.

> For the core functionality, I'm thinking of [feature A] and [feature B]. Is that the right scope?

> What scale should we design for? Do we have an estimate of daily active users or peak requests per second?

> What are the main non-functional requirements? Should we prioritize low latency, availability, or strong consistency?

面试官回答后：

> Great. I'll focus on [core features] and leave [out-of-scope features] out for now. I'll use [assumption] for a first-pass estimate.

如果完全没有数字：

> If we don't have exact numbers, I'd like to make a few reasonable assumptions. I'll start with ten million daily active users and adjust the design if needed.

这里的10M是例子；B2B、内部服务、小型系统可以远小于这个规模。也可以直接假设 peak QPS，不必硬从 DAU 推。

## 2. 常用澄清问题库（每题选2–4句，不是全部问）

| 我想了解 | 英文直接问 |
|---|---|
| 功能 | What are the core user flows we need to support? |
| 范围 | Should we include media uploads, or focus on text only? |
| 日活 | How many daily active users should we design for? |
| 峰值 | Do we have a peak requests-per-second target? |
| 每人行为 | How often does a typical user perform this action? |
| 读写比例 | Is the workload mostly reads or writes? |
| 文件大小 | What's the typical payload size? Are we dealing with text, images, or video? |
| 并发 | How many concurrent users or connections should we support? |
| 速度 | Do we have a p95 or p99 latency target? |
| 新鲜度 | How stale can the data be? |
| 正确性 | Can we tolerate eventual consistency, or do we need a strict guarantee? |
| 耐久性 | Can we tolerate any data loss after acknowledging a request? |
| 保留时间 | How long do we need to retain the data? |
| 地理位置 | Is this a single-region or global system? |
| 突发 | Do we expect large traffic bursts or hot keys? |
| 群发 | How many recipients does each event typically reach? |

### 如何自然地选择问题？

如果题目是 YouTube，问观看并发、上传量、bitrate、画质。不必首先问数据库强一致性。若是 Ticketmaster，问开售时并发、是否允许重复售票、锁票时长。若是 metrics pipeline，问 events/sec、event size、retention、aggregation granularity、freshness。问题必须跟后面的架构选择有关。

## 3. Back-of-the-envelope 万能话术（只换数字）

### 3.1 用户 → 请求

> I'll estimate the traffic first. Assuming [X] daily active users and [Y] operations per user per day, we get [X times Y] operations per day. Using roughly one hundred thousand seconds per day, that's about [Z] operations per second on average.

### 3.2 平均 → 峰值

> For capacity planning, I'll assume a five-times peak-to-average ratio. That gives us roughly [P] requests per second at peak, before adding headroom.

### 3.3 Storage

> Assuming each record is about [S] kilobytes, we generate roughly [D] gigabytes per day. With [N] days of retention, that's [T] of raw data, before replication and indexes.

### 3.4 Bandwidth

> At [P] requests per second and [S] bytes per request, the payload throughput is about [B] bytes per second. I'll estimate ingress and egress separately, especially if we serve media or fan out to multiple users.

### 3.5 Concurrency

> Using Little's Law, average concurrency is roughly the arrival rate times the average time spent in the system. If we have [P] requests per second and each takes [T] seconds, that's about [C] in-flight requests under steady load.

### 3.6 Machine sizing

> If each instance can safely handle [C] requests per second under our latency target, we need roughly [P divided by C] instances, plus capacity for failures and uneven load. I'd validate the assumption with load testing.

### 3.7 收尾（必说）

> The exact numbers aren't critical yet, but this gives us the right order of magnitude. The main bottleneck appears to be [bandwidth / write throughput / concurrent connections]. So I'd focus the design on [specific architecture].

## 4. 六套题型：直接朗读

所有数字是为训练设置的假设，不是真实公司的用户统计。

### 模板 A：WhatsApp / Messenger / Realtime Chat

重点：在线连接、发送与投递速率、消息持久性、历史保留。

问：

> Should we support group chats and media, or start with one-to-one text messages? How many daily active users and peak concurrent connections should we support? Do messages need to be durable before we acknowledge them?

算（假设文本消息为主）：

- 10M DAU ×20 messages/day =200M/day。
- 平均2K/s，假设5x peak →10K/s。
- 1KB/message →200GB/day，30天约6TB raw，三副本约18TB。
- 10K/s×1KB=10MB/s=80Mbps payload ingress；若平均5次投递，出站约400Mbps。群聊、重试、协议另算。
- 假设1M concurrent connections。每台安全50K connections，至少20台，再留冗余。

完整话术：

> Let's assume ten million daily active users, each sending twenty messages per day. That's two hundred million messages per day, or roughly two thousand messages per second on average. With a five-times peak, we should support around ten thousand sends per second. At one kilobyte per message, we generate about two hundred gigabytes daily. I'd also plan separately for one million concurrent connections and message fan-out. This suggests durable message storage and a dedicated WebSocket gateway layer.

### 模板 B：Instagram / Photo Sharing / Feed

重点：照片大小、读写比例、下载带宽、fan-out。

问：

> Are we focusing on photo uploads and feed reads? How many uploads and feed views does a typical user make per day? What's the typical image size, and how fresh does the feed need to be?

算：10M DAU，每人每天0.1张上传，10张照片阅读（指实际图片请求，不是 feed API 次数）。

- 上传1M/day →10/s avg，50/s peak（假设5x）。
- 阅读100M/day →1K/s avg，5K/s peak。
- 1MB/photo →1TB/day raw，30天30TB。
- 下载峰值5K×1MB=5GB/s=40Gbps；上传峰值50MB/s=400Mbps。
- 如果实际图片请求多为100KB thumbnail，下载带宽约降到4Gbps（请求量不变）。

> Assuming one million uploads per day at one megabyte each, we'll store about one terabyte of new media daily. Reads are much heavier: at five thousand image downloads per second during peak, that's about forty gigabits per second of delivery bandwidth. I'd store images in object storage, keep metadata in a database, and use a CDN for delivery.

### 模板 C：YouTube / Netflix / Live Streaming

重点：并发观看人数 × bitrate，不是 DAU × bitrate。

问：

> Is this video-on-demand or live streaming? What's our peak concurrent viewership, typical bitrate, and upload volume? Do we need multiple resolutions?

算：100K concurrent viewers，4Mbps per viewer →400Gbps。上传1K videos/day，每个10min，4Mbps →300MB/video →300GB/day；转码生成不同分辨率会增加存储与计算。

> Assuming one hundred thousand concurrent viewers at four megabits per second, we need about four hundred gigabits per second of delivery bandwidth. I'd use a CDN and adaptive bitrate streaming, with object storage as the origin. I'll estimate upload and transcoding workloads separately.

### 模板 D：Ticketmaster / Flash Sale / Rate Limiter

重点：直接估计短时突发，避免重复销售，热点资源。

问：

> Is traffic concentrated around a sale start time? How many users might arrive during the first few seconds? Do we require a strict no-overselling guarantee? Can users wait in a virtual queue?

算：1M 人在10秒内各发一次请求 →100K RPS（若每人多次刷新还要增加）。假设1KB request →100MB/s=800Mbps ingress；100K检查/s 若一台 limiter 安全容量50K checks/s，需要至少2个理想均衡的分片；热门活动单一 key 不能假设均衡。

> Instead of using daily averages, I'd estimate the launch burst directly. If one million users arrive within ten seconds, that's one hundred thousand requests per second. The bigger concern is contention on limited inventory, so I'd use admission control or a virtual queue and enforce correctness through atomic reservations in the authoritative store.

浏览的库存快照允许少量滞后，不代表购买时允许超卖。

### 模板 E：Ad Click Aggregator / Metrics Pipeline / Logging

重点：events/s、event size、retention、lag、聚合窗口。

问：

> What's the peak and average event ingestion rate? How large is each event? How long should we retain raw events? What aggregation granularity and data freshness do we need?

算：平均1K events/s（约100M/day），峰值10K/s，1KB/event。原始约100GB/day，30天3TB。峰值 ingest10MB/s=80Mbps。若峰值持续一分钟而处理能力6K/s，积压240K，队列约240MB payload（不含复制）。

> At ten thousand peak events per second and one kilobyte per event, we ingest about ten megabytes per second. At an average of one thousand events per second, that's roughly one hundred gigabytes per day. I'd use a durable event stream for ingestion, stream processing for near-real-time aggregation, and an OLAP store for pre-aggregated queries.

补充：一分钟 window（分组粒度）不等于报表必须每分钟才更新一次；freshness 要独立问。

### 模板 F：ChatGPT / LLM Inference / AI Agent

重点：TTFT、平均输入/输出 token 数、并发、token throughput、模型与 GPU memory。

问：

> Are we designing for text generation only? What's the peak generation request rate, typical input and output token length, and target time to first token? How many concurrent generations should we support?

算：假设200 requests/s，平均20秒生成1000输出tokens。

- 稳态并发 =200×20=4000 generations。
- Output throughput =200×1000=200K tokens/s。
- 单请求平均50 output tokens/s。
- 若假设每张 GPU 在该模型、batch、输入长度和延迟目标下压测可安全处理2K output tokens/s，粗算至少100张 GPU 的等效输出容量；真实部署要同时核算 prefill、decode、KV cache、模型并行和冗余。2K不是通用GPU benchmark。

> For an inference system, request QPS alone isn't enough. With two hundred generations per second and one thousand output tokens per generation, we need about two hundred thousand output tokens per second. If each generation lasts twenty seconds, we also have roughly four thousand in-flight generations. I'd use those numbers to guide GPU capacity, scheduling, batching, and KV-cache sizing while protecting time to first token.

AI Agent 若涉及长时间工具调用、人工审批，问 workflow duration、active tasks、tool call fan-out；不必把等待审批的整个时间都算成GPU占用。

## 5. 完整模拟对话（2分钟版本）

**Interviewer:** Design a chat system.

**You:** Before jumping into the design, I'd like to clarify the scope. Should we focus on one-to-one text messaging, or include group chats and media?

**Interviewer:** One-to-one text only, for now.

**You:** Great. Do we have a target for daily active users and concurrent connections?

**Interviewer:** Ten million daily active users. Assume the rest.

**You:** I'll assume each user sends twenty messages per day, with one million concurrent connections at peak. Is message delivery expected to be real time, and should messages survive server failures?

**Interviewer:** Yes.

**You:** Okay. That gives us two hundred million messages daily. Using roughly one hundred thousand seconds per day, that's two thousand sends per second on average. Assuming a five-times peak, we need about ten thousand sends per second. At one kilobyte per message, that's roughly two hundred gigabytes of new data per day.

**You:** I'll keep the exact retention and replication policy separate. The key takeaway is that we have many concurrent connections but a much smaller send rate. I'd separate connection management from the message service, store messages durably, and use an event routing layer for delivery. Does that sound like a reasonable starting point?

这段话不是要求逐字背诵。你只需练到每个环节都有一句熟悉的英文可以说出来。

## 6. 卡住了怎么办？救场话术

| 场景 | 直接说 |
|---|---|
| 需要思考 | Let me take a moment to work through the numbers. |
| 不知道规模 | Do we have a target scale, or would you like me to make an assumption? |
| 数字算错 | Let me double-check the units. I meant megabytes per second, not megabits. |
| 不记得 benchmark | I don't want to assume an exact per-node limit. I'll use a conservative illustrative capacity and validate it with benchmarks. |
| 时间不够 | I think the key estimate here is peak throughput. I'll skip detailed storage sizing unless it affects our design. |
| 面试官打断或调整需求 | Understood. I'll revise the assumption and focus on that requirement. |
| 想主动进入下一部分 | Based on these estimates, I'll move to the high-level design and then address the main bottleneck. |

## 7. 记忆框架：Ask → Assume → Calculate → Decide

Ask：先问两三个最影响架构的问题。

Assume：缺失数字明确说 I'll assume，不要伪装成事实。

Calculate：写单位，取整数，按乘除推导。

Decide：说清楚数字支持哪项架构选择。

> I don't need to know every number. I need to show how I reason from assumptions to design decisions.


---

# 05 心算练习与速记卡

## 练习方式

不要拿计算器先做。每道题先写单位，再说一句英文。允许取整；不允许跳过假设。练到可以边写边说，不要求几秒钟内完成。

## A. 先练单位（每天两分钟）

| 题目 | 答案（先遮住右列） |
|---|---|
| 10M 是多少？ | 1000万 |
| 100M 是多少？ | 1亿 |
| 1B 是多少？ | 10亿 |
| 1K 条 1KB 消息 | 1MB |
| 1M 条 1KB 消息 | 1GB |
| 10M 条 2KB 消息 | 20GB |
| 100K 张 1MB 图片 | 100GB |
| 1M 张 1MB 图片 | 1TB |
| 10M 张 5MB 图片 | 50TB |
| 1B 条 1KB 日志 | 1TB |

说出来："One million records at one kilobyte each is approximately one gigabyte."

## B. 流量（每天两分钟）

以下用一天约100K秒。

| 题目 | 推导与答案 |
|---|---|
| 1M DAU，每人10次/day | 10M/day →100 QPS avg |
| 10M DAU，每人20次/day | 200M/day →2K QPS avg |
| 100M DAU，每人100次/day | 10B/day →100K QPS avg |
| 平均2K QPS，5x peak | 10K QPS peak |
| 1M 人在10秒内各发1请求 | 100K RPS（直接算突发） |
| 10M MAU，假设20%为DAU | 2M DAU（不是除以30） |
| 5K API RPS，每次4个DB查询 | 20K DB ops/s |
| 100K read QPS，99% hit | 1K DB QPS |

## C. 网络与并发（每天三分钟）

| 题目 | 答案 |
|---|---|
| 80Mbps 是多少 MB/s？ | 10 MB/s |
| 1Gbps 是多少 MB/s？ | 125 MB/s |
| 100Mbps 下载100MB需多久？ | 理想8s |
| 10K messages/s ×1KB | 10MB/s=80Mbps |
| 10K photos/s ×1MB | 10GB/s=80Gbps |
| 50K viewers ×4Mbps | 200Gbps |
| 2K QPS，每次平均0.1s | 稳态平均200 in flight |
| 200 generations/s，20s | 4K in-flight generations |
| 5K messages/s，每条向4人送1KB | 20K deliveries/s=20MB/s=160Mbps |

提醒：只算 payload；实际网络需要给协议、重试、波动留余量。

## D. 练习完整的应用题（先自己说，再对照答案）

### 题1：URL Shortener

假设1M DAU，每人每天打开10个短链接；每天新建100K链接；每条映射1KB；5x峰值。问平均/峰值读写、30天新增原始空间、架构建议。

答案：读10M/day→100/s avg→500/s peak；写100K/day→1/s avg→5/s peak（分别假设5x）。每天新增100MB，30天约3GB。规模不大，先用索引好的DB；热点链接、延迟要求或更高读流量出现时再引入Redis/CDN，并考虑链接删除、修改、过期与安全限制。

英文："The traffic is read-heavy, but at this estimated scale, a well-indexed database may be sufficient. I'd add caching if repeated reads become the bottleneck."

### 题2：图片消息改变了什么？

每天100M消息，每条元数据1KB，1%带一张1MB图片。保留30天。

答案：元数据100GB/day；图片1M/day×1MB=1TB/day；合计1.1TB/day，30天约33TB raw。图片只有1%的数量却占大部分空间。把图片放Object Storage，元数据和权限放DB，下载考虑CDN和缩略图。

### 题3：DB过载

100K read/s，正常99%缓存命中，故障时90%。DB安全容量5K/s。

答案：正常1K/s，故障10K/s，是正常10倍、DB容量2倍。限制回源、请求合并、热点缓存高可用、允许时提供旧数据。不要把所有请求无限制地 fail-open 到DB。

### 题4：队列积压

写入10K/s持续2分钟，处理8K/s。峰值后写入3K/s。

答案：每秒积压2K，120秒积压240K；峰后净处理5K/s，约48秒追完。若长期写入仍10K/s，则需要扩容或降低进入速率。每条1KB时积压约240MB raw。

### 题5：服务器 sizing

峰值15K RPS，每台实测安全能力3K RPS，要求容忍单台故障。

答案：正常至少5台，N+1至少6台；验证故障后的分配、AZ容量和延迟。假设3K已包含目标利用率，不重复套用相同余量。

### 题6：视频

200K concurrent viewers，每人平均2Mbps；每天上传10K段5分钟视频，以相同码率估算。

答案：下行400Gbps；上传单视频2Mbps÷8×300s=75MB；每天750GB原始媒体（这里指上传的压缩文件），转码多版本另计。CDN + Object Storage；单独估算转码能力。

### 题7：AI Agent / LLM

100 requests/s，每个生成平均10s，每个请求输出500 tokens。问并发和输出吞吐。

答案：约1000 in-flight；50K output tokens/s。不能从这两个数直接得到GPU数量，需知道模型、输入长度、batch、显存与延迟目标。工具等待不必一直占GPU。

### 题8：抢票

100K用户集中在前5秒，每人点击两次。

答案：约40K RPS，不能用一天平均。问库存一致性、排队、热点和重试。即使带宽不大，单个活动/座位竞争也可能成为瓶颈。采用准入控制与权威存储原子预留。

---

# 面试前一分钟速记卡（可单独复制打印）

## 数字

```text
K = 1,000        M = 1,000,000       B = 1,000,000,000
1 day ≈ 100K seconds (actual 86,400)
1 text message ≈ 1 KB    1 compressed photo ≈ 1 MB
1M × 1KB = 1GB          1M × 1MB = 1TB
1 Byte = 8 bits         1 Gbps = 125 MB/s
100M/day ≈ 1K/s         1B/day ≈ 10K/s
```

## 公式（只挑与题目有关的算）

```text
Daily ops = DAU × ops/user/day
Average QPS ≈ daily ops / 100K
Peak QPS = avg × assumed peak factor (or directly estimate burst)
Daily storage = writes/day × size
Total storage = daily storage × retention × replication (+ overhead)
Bandwidth = transfers/s × bytes/transfer (×8 for bits/s)
Concurrency = arrival rate × average latency in seconds (steady state)
DB reads ≈ cache-facing reads × miss rate
Instances = ceil(peak demand / safe capacity per instance) + redundancy
Backlog growth = incoming rate - processing rate (when positive)
```

## 开口顺序：问、假设、算、决定

> Before jumping into the design, I'd like to clarify the scope and scale.

> Do we have a target for daily active users or peak requests per second?

> What are the main latency and consistency requirements?

> If we don't have exact numbers, I'll make a few reasonable assumptions.

> Using roughly one hundred thousand seconds per day, we get about ... requests per second.

> Assuming a five-times peak, we need to handle approximately ...

> The main bottleneck appears to be ... So I'd focus the design on ...

## 题型选择

| 题型 | 必优先考虑的数字 |
|---|---|
| Chat | CCU、message/s、fan-out、retention |
| Image/Video | payload/bitrate、storage、egress |
| Feed | read/write ratio、fan-out、cache hit rate |
| Ticket/Rate Limiter | burst、hot key、strict quota |
| Metrics/Logging | events/s、size、retention、lag |
| LLM | requests/s、tokens/s、concurrency、TTFT |

## 最终心法

**不要背答案，背推导顺序。先问，敢假设，写单位，取整，找瓶颈，说决定。**

当你忘了具体数字，不要沉默："I don't have the exact number, so I'll make a reasonable assumption and validate it later."
