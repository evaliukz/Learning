# 00　从一杯奶茶问清需求

[目录](README.md) · [下一篇　单机缓存](01-node.md)

> 你刚坐下，面试官只说了一句，Design a distributed cache like Redis. 你可以先确认要设计到哪一层，然后再画框。

## 1　先把一个英文名词翻译成一个动作

一杯奶茶有商品编号 `42`。店员想知道价格。把 `menu:42` 当成卡片上的标签，把 `18` 当成卡片上写的价钱。

| 英文 | 店里发生的事 | 计算机里发生的事 |
|---|---|---|
| Key | 卡片的唯一标签 | 调用方用它定位一条数据 |
| Value | 标签后面的内容 | 一段字节，可以保存价格、文字或序列化后的对象 |
| In-memory | 卡片放手边 | 主要数据放在内存 RAM 里 |
| Cache hit | 卡还在，也没过期 | 可以直接返回值 |
| Cache miss | 找不到，或卡已过期 | 返回未命中，调用方决定去哪里取 |
| Distributed | 很多柜台分工 | 多台机器共同提供一个看起来统一的键值服务 |

**先分清谁是 Client。** 顾客手机是点单服务的客户端。站在缓存的角度，点单服务才是自己的客户端。白板上缓存左边的 Client 通常指后者。

```mermaid
sequenceDiagram
    participant A as 点单服务
    participant C as 缓存
    participant D as 数据库
    A->>C: GET menu:42
    C-->>A: MISS
    A->>D: 查商品 42 的价格
    D-->>A: 18 元
    A->>C: SET menu:42 为 18，有效 60 秒
    C-->>A: OK
    Note over A,C: 三秒后另一位顾客来问
    A->>C: GET menu:42
    C-->>A: HIT，18 元
```

这叫 **Cache-Aside（旁路缓存）**。点单服务自己查库、回填。缓存服务只需要认识 Key 和 Value，根本不用知道奶茶是什么。面试题如果是设计缓存本身，画完这条使用路径就可以把数据库暂时放到一边。

## 2　不知道怎么开口，就照这个顺序问

每次问一句，听完回答再决定下一句。右边是这个练习采用的回答。

| 想确认什么 | 你可以直接说 | 这次按什么设计 |
|---|---|---|
| 题目边界 | Should I focus on the distributed design, or would you like me to implement the local cache as well? | 先讲单机核心，再深入分布式 |
| 操作 | Can we start with GET, SET, and DELETE, with an optional TTL per key? | 只做按键读、写、删，允许每条记录单独设期限 |
| 内存满了 | Should we evict the least recently used item when memory is full? | 用 LRU，最久没用的先走 |
| 数据责任 | Can we rebuild lost entries from a source of truth? How stale can a read be? | 数据可重建，允许短暂旧读，优先可用性 |
| 规模 | How large is the working set, and what's the peak request rate? | 常用数据约 1 TB，高峰每秒 10 万次读写合计 |
| 快到什么程度 | Where do we measure latency, and which percentile matters? | GET 和 SET 目标低于 10 毫秒，练习时假设同一区域、从客户端看 p99 |
| 流量长什么样 | What's the read/write split? How large are values, and are some keys much hotter than others? | 先按均匀负载估算，再单独验证热点和大值 |

**面试官说 “You decide.”** 可以主动接一句。

> I'll assume the data is rebuildable and brief staleness is acceptable. I'll target a client-side p99 under ten milliseconds within one region. Does that sound reasonable?

这样说把假设摆在桌上了。若对方要求“改完价格后，谁都不能再看到旧价”，后面读副本和回填的设计都要重看。

**先暂缓的功能**　不做复杂查询、跨键事务、重启后必定保留数据、强一致读，也先不做让每位用户自行调整缓存容量的管理界面。服务内部仍然必须有内存上限。

## 3　接口只要能把语义讲清

白板上先写左列就够了。右列是用 HTTP 表达同一套语义的一种示例。调用方也可以使用更紧凑的通信协议。

| 接口 | 本次约定 | HTTP 示例 |
|---|---|---|
| `SET(key, value, ttlSeconds?)` | 新增或整体覆盖，返回 OK | `POST /menu:42`，请求体 `{"value":18,"ttlSeconds":60}` |
| `GET(key)` | 返回 HIT 和值，或 MISS | `GET /menu:42`，命中返回 `200`，未命中返回 `404` |
| `DELETE(key)` | 删掉指定键，已不存在也视为完成 | `DELETE /menu:42`，返回 `204` |

三个小细节能让后面的设计少很多歧义。

- 写入相同键会覆盖旧值和旧期限。省略 TTL 表示这次不自动过期。示例只接受正数 TTL。读命中只调整访问顺序，不续期。
- 价格可能恰好是零。返回 `HIT, 0` 表示免费，`MISS` 表示我不知道，不能把两者混在一起。
- `TIMEOUT` 表示没及时等到回答。对一次写操作，你甚至无法凭超时判断它是否已经执行。读超时也要控制回源量。

## 4　数字不敏感，先问每个数字在量什么

**1 TB 问的是放不放得下。10 万次每秒问的是忙不忙得过来。10 毫秒问的是单个顾客要等多久。** 这三个数字没有一个能替代另一个。

### 有多大 · Size

一个 Byte，缩写大写 B，等于 8 个 bit，缩写小写 b。英文字符 A 用 UTF-8 存占 1 B，汉字“茶”占 3 B。一条记录还会有标签、过期时间、指针和其他管理信息。

估网络时先用十进制。1 KB 约一千字节，1 MB 是一千 KB。假设一份商品简介 1 KB，一张压缩图片 1 MB，那么传一张图大约够传一千份简介。这两个大小是练习假设。缓存大图片前，可以先想想只存图片地址和商品信息是否就够了。

### 有多忙 · Throughput

100k requests per second，简写 100k RPS，意思是最高峰的一秒里，整个服务要接十万次请求。它没有告诉你有十万个人。一万人每人一秒请求十次，也能产生同样的量。峰值已经给出，就不用再从月活用户 MAU 倒推，也不用再乘一次峰值系数。

### 有多慢 · Latency

1 秒等于 1,000 毫秒，10 毫秒就是百分之一秒。将一万次请求按耗时从短到长排好，排到第 9,900 个附近的耗时就是 p99。如果它小于 10 毫秒，仍可能有大约 100 次更慢。单看平均值会漏掉这批顾客的体验。

### 带宽怎么算 · Bandwidth

假设高峰这一秒的十万次请求全是命中读取，每次返回 1 KB。这是为了给出口流量估个量级。

1. 每秒十万份，每份一千字节，相乘是一亿字节每秒，也就是 **100 MB/s**。
2. 网络常报每秒多少 bit，乘 8 得 **800 Mbps**，约 **0.8 Gbps**。
3. 这是全系统响应正文。请求头、复制、重试、未命中和实际读写比例另算。若每份变成 10 KB，出口正文就变成约 8 Gbps。

> **记法**　库存看总量，排队看每秒，体验看等待，网线看每秒搬多少字节。问机器数时，[第 03 篇](03-routing.md) 会把容量和吞吐分别算一遍。

**试着自己说**　缓存里没有商品 42，说明商品下架了吗？不一定。它可能从未被缓存，也可能刚过期或被淘汰。要确认下架，得问负责商品状态的系统。
