# 分布式发号：Redis Counter、Batching、Failover

## 1. 为什么不能在每个服务器内存中放一个 counter？

两家银行分店都从号码 1 开始发号，顾客会收到相同编号。两台 Write Service 也一样。即使每台本地线程安全，跨机器仍可能重复。

```mermaid
flowchart TD
 A[Writer A local counter 1] --> C[Code 1]
 B[Writer B local counter 1] --> C
 C --> D[(Database unique conflict)]
```

## 2. Redis INCR 的原子性

```text
INCR url:counter
(integer) 1001
INCR url:counter
(integer) 1002
```

单个 Redis 主节点上的 INCR 是 Atomic Operation：读取、加一、写回作为一个命令完成。两个并发调用不会因为应用程序的读改写竞争而同时拿到同一个新值。Redis 的网络 I/O 等可使用多线程，这不改变单命令原子性。

错误思路：`GET counter` → 应用加一 → `SET counter`，两次 GET 可能看到相同数字。

## 3. Counter Batching：一次领一本号码册

假设柜台每发一个号码都要走到总经理办公室签字，太浪费时间。可以一次领 1000 张号码，自己慢慢发。

Redis 使用 `INCRBY url:counter 1000`，返回的是增加后的高水位（High Watermark），不是起始值。如果初始值为 0：

| Writer | INCRBY 返回 | 本地可用范围 |
|---|---:|---|
| A | 1000 | 1–1000 |
| B | 2000 | 1001–2000 |
| C | 3000 | 2001–3000 |

```mermaid
sequenceDiagram
 participant A as Writer A
 participant R as Range Allocator
 participant B as Writer B
 A->>R: Reserve 1000 IDs
 R-->>A: High watermark 1000
 B->>R: Reserve 1000 IDs
 R-->>B: High watermark 2000
 Note over A: Use 1 to 1000 locally
 Note over B: Use 1001 to 2000 locally
```

```python
# 教学伪代码，假设 allocator 的区间预留已可靠持久化
from threading import Lock

class LocalAllocator:
    def __init__(self, allocator, batch=1000):
        self.allocator = allocator
        self.batch = batch
        self.next_id = 1
        self.end = 0
        self.lock = Lock()

    def allocate(self):
        with self.lock:
            if self.next_id > self.end:
                high = self.allocator.reserve(self.batch)
                self.next_id = high - self.batch + 1
                self.end = high
            value = self.next_id
            self.next_id += 1
            return value
```

如果每秒 1000 次创建，batch=1000，平均约每秒一次区间请求（稳态且区间用完的假设）。本题每日 100K 写入，平均只有 1.16 QPS，简单共享计数器已经足够，不必为了显示高级而一开始就批量发号。

Writer 宕机时还剩 600 个号没有发怎么办？丢掉它们。不要未经严格协调把旧区间再次分配给其他进程，因为旧进程也可能恢复。

**唯一不要求连续。批量预留之后，允许浪费，不允许重叠。**

## 4. Redis Failover：原子不等于持久

最容易被追问的地方。假设 Redis 主节点发出 1001–2000 号，副本只同步到 1000。主节点突然宕机，新主节点从 1000 开始发号。刚才那批编号可能再次发出去。

```mermaid
sequenceDiagram
 participant A as Writer A
 participant P as Redis Primary
 participant R as Replica
 participant B as Writer B
 Note over R: Counter = 1000
 A->>P: INCRBY 1000
 P-->>A: High = 2000
 Note over P: Crash before replication
 Note over R: Promoted with counter 1000
 B->>R: INCRBY 1000
 R-->>B: High = 2000
 Note over A,B: Overlapping ranges
```

这里不是简单丢掉几个号，而是可能重复分配。Redis Sentinel / Cluster 可以改善可用性，不能自动证明每次已确认的计数器写都持久且线性一致。AOF、WAIT 等可以改善部分风险，但不单独构成严格的跨故障唯一性保证。

### 工程拓展：如何真正保证不重复映射？

1. 映射数据库以 short_code 为主键，任何重复插入都失败。绝不能用无条件 upsert 覆盖旧链接。
2. 冲突后不要继续盲目重试同一个旧区间；停止使用有风险的区间，重新取得可靠分配。可临时拒绝创建请求，已有链接仍可以读。
3. 如果希望分配器本身保证不重叠，可以用具有所需一致性与故障转移保证的数据库事务或共识支持的分配服务，原子推进高水位，确认可靠提交之后再发区间。异步复制的数据库同样要考虑故障回退。
4. 如果写入请求超时，可能区间已经成功预留。可以废弃未知区间重新领，或者通过 request_id 查回原来预留的范围；不要猜测一个号码仍然可用。

```sql
-- 在可靠提交的单一权威分配器上执行
UPDATE id_allocator
SET high_watermark = high_watermark + 1000
WHERE name = 'url'
RETURNING high_watermark;
```

事务成功提交才允许调用方使用区间。数据库 UNIQUE 仍是防御性安全网。若有多主写入且唯一约束仅局部有效，必须额外保证全局命名空间不重叠或使用全局协调。

## 5. 多地区发号

西雅图和纽约分店各领不同编号册：Seattle 使用 [0, 1B)，New York 使用 [1B, 2B)。注意半开区间边界，1B 只能属于后者。每个地区内部再预留小区间。

```mermaid
flowchart TD
 G[Global durable range allocator] -->|0 to 1B exclusive| A[Region A allocator]
 G -->|1B to 2B exclusive| B[Region B allocator]
 A --> W1[Local writers]
 B --> W2[Local writers]
 W1 --> D[(Global mapping storage)]
 W2 --> D
```

优点：每次创建不必跨洲协调。代价：区间耗尽时仍要申请新的范围；区域故障恢复不能复用不确定的区间；自定义 alias 仍需单独全局仲裁或地区命名空间。区域之间的映射复制可能有延迟。

> I'd allocate disjoint ranges to writers or regions to amortize coordination. However, atomic increments alone don't protect against counter rollback during failover, so I'd keep a unique constraint in the authoritative database and use a durable allocator when necessary.

心法：**把全局协调从每次操作变成偶尔领一批；原子性保护并发，持久性保护故障，唯一约束保护最终结果。**
