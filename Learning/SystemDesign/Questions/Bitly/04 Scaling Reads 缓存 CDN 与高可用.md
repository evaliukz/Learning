# Scaling Reads：让每次跳转都足够快

## 1. 为什么先谈读性能？

一张海报只需要印一次，上面的二维码却可能被几百万人扫描。短链接也是如此：写入是发海报，读取是每一次扫码。以 600K peak read QPS 和约 1.16 average write QPS 为例，不应该为读写配置完全相同的资源，也不应拿峰值读除以平均写当作精确读写比。

我们先解决三个不同瓶颈：数据库查找慢、数据库被重复请求压垮、用户距离服务器太远。

## 2. Index：让查找不再翻遍所有书

没有目录时，图书管理员必须逐本找书。Full Table Scan 的工作量随数据规模增大。B-tree Index 则把编号按序组织在树形结构里，每层排除大部分候选。

```mermaid
flowchart TD
 R[Root page] --> A[Codes A to H]
 R --> B[Codes I to P]
 R --> C[Codes Q to Z]
 B --> L[Leaf page containing M123]
 L --> D[Matching row and long URL]
```

示意树不是实际 Postgres 页结构。B-tree 查询复杂度通常为 O(log n)；由于每页可以容纳多个索引项，实际树高通常较小。查找仍可能涉及数据页访问、缓存未命中、网络与 CPU 等开销。

```sql
SELECT long_url, expires_at
FROM url_mapping
WHERE short_code = 'M123';
```

Primary Key 已有唯一索引，不必再建一个重复的普通索引。需要验证时用 EXPLAIN，结合实际查询执行计划与负载判断瓶颈。

**索引解决单次查找的成本，缓存解决重复查找的次数。**

## 3. Cache-Aside：热门编号放在前台

图书馆经常被问同一本书的地址，管理员可以在桌上放一张便利贴，没找到再去档案室查。Redis 就像便利贴柜，Postgres 像正式账本。

```mermaid
flowchart TD
 C[GET short code] --> S[Read Service]
 S --> K{Redis lookup}
 K -->|Hit| V[Check expiration]
 K -->|Miss| D[(Database lookup)]
 D -->|Found and live| F[Fill Redis with bounded TTL]
 F --> V
 D -->|Missing or expired| E[404 or 410]
 V -->|Live| R[302 Location]
 V -->|Expired| E
```

Redis key 可以是 `url:M123`，value 至少包含 long_url 和 expires_at；如果支持修改或撤销，还可以有 version。Redis 不是权威账本，丢失缓存时仍有数据库可以恢复。

典型硬件访问延迟示意：RAM 约 100 ns，SSD 随机访问约 0.1 ms，HDD 约 10 ms。它们是数量级教学值，不代表 Redis GET 的端到端延迟。Redis 有网络和序列化开销，数据库也有内存 buffer cache。100K SSD IOPS 不能直接等同于 100K SQL QPS；一条查询可能产生零次或多次 I/O。

## 4. Cache Hit Rate：从数字判断是否够用

假设峰值 600K 次/秒，且每次 miss 只产生一次 DB 查询：

| Hit Rate | Redis 命中/秒 | DB 查询/秒 |
|---|---:|---:|
| 90% | 540K | 60K |
| 95% | 570K | 30K |
| 99% | 594K | 6K |
| 99.9% | 599.4K | 600 |

如果通过压测得知数据库安全读容量为 10K QPS，那么所需命中率至少为 1 - 10K/600K = 98.33%。还要为写入、重试和波动留空间。

千万不要把 99% 命中率直接当作事实。它取决于访问分布、缓存容量、TTL、失效频率。需要观测。

缓存内存估算：若存 10M 个热点映射，每条连同 Redis 元数据暂估 1 KB，就是 10 GB，副本与内存碎片另算。热点不一定刚好是全部链接的 1%，需要测量工作集（Working Set）。

## 5. TTL、Expiration、Eviction：三个不同的钟

- Expiration：业务规定某个链接几点失效，就像电影票的场次时间。
- TTL：缓存便利贴可以保存多久。即使业务永不过期，缓存也可以 10 分钟后刷新。
- Eviction：内存满了，需要根据 LRU 等策略清走部分便利贴；不代表业务链接被删除。

假设现在 10:00，链接 10:03 过期，默认缓存 TTL 10 分钟。实际 TTL 只能取 min(10 分钟, 3 分钟)=3 分钟。再在响应前检查 expires_at，避免读到缓存后处理延迟越过截止时间。

```python
# 教学伪代码，使用秒作为统一时间单位

def redirect(code, now, cache, db):
    value = cache.get(code)
    if value is None:
        value = db.find(code)
        if value is None:
            return 404, None
        expires = value.expires_at
        if expires is not None and expires <= now():
            return 410, None
        ttl = 600 if expires is None else min(600, int(expires - now()))
        if ttl > 0:
            cache.set(code, value, ttl=ttl)
    if value.expires_at is not None and value.expires_at <= now():
        return 410, None
    return 302, value.long_url
```

这里假定映射不可变、没有提前撤销。若允许更新与删除，必须额外设计失效策略。不要用缓存是否存在判断业务是否过期。

## 6. 工程拓展：修改和撤销时如何保证正确？

常见做法：先更新数据库，再删除缓存。但这个顺序不能完全消除 Stale Fill Race。

```mermaid
sequenceDiagram
 participant R as Reader
 participant W as Writer
 participant D as DB
 participant C as Cache
 R->>D: Read old mapping v1
 W->>D: Commit v2 or revoke
 W->>C: Invalidate
 R->>C: Fill old v1
 Note over C: Stale value returns
```

解决思路根据需求选择：短 TTL 限制陈旧时间（不是绝对即时一致）；通过 Outbox/CDC 可靠发布失效事件；版本化缓存和条件写入配合权威版本或 tombstone，阻止旧值回填。对于严格即时撤销，不能仅依赖最终一致缓存，需要在读路径检查权威撤销状态，或者接受故障时拒绝服务的代价。若 CDN 和浏览器也缓存，必须考虑所有层。

后台清理可按 expires_at 建索引，分批删除或保留 tombstone，避免大批 DELETE 造成资源争抢。短码是否允许重用应单独定义；通常不建议把旧短链接分配给不同目标，因为旧书签可能意外跳到新内容。

## 7. 工程拓展：Hot Key、Cache Stampede、Penetration

| 问题 | 大白话 | 设计 |
|---|---|---|
| Hot Key | 一个便利贴被所有人抢着看 | 本地 L1 cache、CDN、热点只读副本 |
| Stampede | 热门便利贴没了，大家同时跑档案室 | Single Flight、提前刷新、限流 |
| Avalanche | 所有便利贴同时过期 | TTL Jitter、高可用、限制回源 |
| Penetration | 不断询问根本不存在的编号 | 短期 Negative Cache、输入校验、限流 |

Negative Cache 需要考虑刚创建的 alias：写入后清除负缓存，或使用较短 TTL，避免新链接一直返回 404。不要把 DB timeout 缓存成永久不存在。

单机 Single Flight 只合并同一进程内请求。多个 Read Service 实例可以各发一次 DB 请求；需要更强合并时再评估共享协调的复杂性。

## 8. CDN 与 Edge Computing：让便利贴离用户更近

Redis 在西雅图，即使 GET 很快，欧洲用户也要跨洋通信。CDN 的 PoP（Point of Presence）是分布在各地的服务节点。热门短链接映射可以放到当地的 Edge，或者缓存有明确共享缓存策略的 302 响应。

```mermaid
flowchart LR
 B[Browser Europe] --> E[Nearby CDN PoP]
 E -->|Hit| B
 E -->|Miss| O[Origin Read Service]
 O --> R[(Redis)]
 O --> D[(DB)]
```

Edge Function 可以根据本地映射生成 Location，但需要同步配置、权限和过期信息。不同方案对缓存键、执行时间、内存、费用、日志和 purge 延迟有约束。

举例：如果 90% 请求在 CDN 命中，600K 峰值只剩 60K 到源站。若源站 Redis 命中率也是 99%（条件命中率），则 DB 约 600 QPS。不能把两个命中率直接相加。

工程拓展：希望 Edge 缓存但浏览器不长期缓存时，可设置适当的共享缓存指令（如 s-maxage）并让浏览器重新验证，或由 Edge 缓存映射并给浏览器返回 no-store。实际行为取决于 CDN 配置。严格撤销可能要求短 TTL、主动 purge 或权威检查。若启用统计，Edge 命中可能绕过 Origin，需要独立采集事件。

## 9. Redis 和数据库宕机怎么办？

Redis 宕机时所有流量直接涌入 DB 可能压垮整个系统。不能简单说 fallback to DB 就结束。

```mermaid
flowchart TD
 A[Redis unavailable] --> B[Try bounded local cache]
 B -->|Safe hit| C[Redirect]
 B -->|Miss| D{DB admission budget}
 D -->|Available| E[Lookup DB]
 D -->|Exhausted| F[503 or controlled degradation]
```

已知不可变且未过期的缓存映射，可在明确策略下继续服务。对已撤销状态未知且有安全要求的链接应 fail closed。写入仍必须可靠提交；不能因为 Redis 或 DB 不可用就随意生成重复编号或假装创建成功。

面试英文：

> I'd start with an indexed lookup and add cache-aside caching for hot mappings. I'd cap the TTL at the remaining link lifetime, and protect the database with request coalescing and bounded fallback during cache failures. If geographic latency is significant, I'd consider edge caching.

心法：**少查、快查、就近查；缓存加速答案，权威存储决定答案；缓存故障时先保护数据库。**
