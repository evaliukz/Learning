# Database Indexing — System Design 面试笔记

## 1. 什么是 Database Index？

Database Index（数据库索引）的核心目的：

> **用额外的存储空间和写入成本，换取更快的查询速度。**

假设有一张 `Users` 表：

```sql
Users

user_id
name
email
age
city
```

里面有：

```text
100,000,000 users
```

现在查询：

```sql
SELECT *
FROM Users
WHERE email = 'eva@gmail.com';
```

### 没有 Index

数据库逐行检查，直到找到匹配项：

```mermaid
flowchart TD
    Start["检查一行"] --> Match{"email 匹配？"}
    Match -->|否| Next["检查下一行"]
    Next --> Match
    Match -->|是| Found["找到 Eva"]
```

这叫：

```text
Full Table Scan
```

复杂度接近：

```text
O(N)
```

---

### 有 Index

如果：

```sql
CREATE INDEX idx_email
ON Users(email);
```

数据库可以从索引直接定位记录：

```mermaid
flowchart LR
    Query["查找 eva@gmail.com"] --> Index["Email Index"]
    Index --> Pointer["Row pointer / primary key"]
    Pointer --> Row["读取 Eva"]
```

不需要扫描 1 亿行。

---

## 2. 大白话：Index 就是一本书的目录

假设你有一本：

```text
2000 页的 System Design 教科书
```

你想找：

```text
Consistent Hashing
```

### 没目录

只能：

```text
第1页
第2页
第3页
...
第1350页
```

终于找到。

这就是：

```text
Full Table Scan
```

### 有目录

书后面写：

```text
Cache ................ 500
CAP .................. 820
Consistent Hashing ... 1350
Database Index ....... 1500
```

直接：

```mermaid
flowchart LR
    Directory["目录"] --> Page["第 1350 页"]
    Page --> Read["读取目标内容"]
```

这就是：

```text
Index Lookup
```

所以：

> **Index 本身不是原始数据，而是一个帮助数据库快速找到原始数据的数据结构。**

Index 是一份额外维护的“查找目录”，保存“索引值 → 如何找到对应数据”的映射；它不一定直接等于磁盘物理位置。

更精确一点：

有的数据库/index 里存 row pointer / page location

有的存 primary key，再通过 primary key 去找完整 row

clustered index 的叶子甚至可能直接存完整数据

所以不要把 Index 简化成“disk address”。更好的记法是：

Index = 快速定位数据的导航结构。

---

# 3. Index 里面到底存什么？

假设表：

| user_id | name  | age |
| ------: | ----- | --: |
|     101 | Eva   |  30 |
|     102 | Bob   |  25 |
|     103 | Alice |  40 |

给 `age` 建 Index。

概念上可以理解成：

```text
Age Index

25 → Row 102
30 → Row 101
40 → Row 103
```

Index 保存的是：

```text
indexed value
+
pointer / primary key
```

数据库先通过 Index 找到：

```text
age = 30
```

然后知道：

```text
我要去哪里拿完整 row
```

---

# 4. 为什么不能给所有 Column 都建 Index？

既然 Index 可以让查询变快：

> 为什么不给所有字段全部建立 Index？

因为：

> **Index 让 Read 更快，但会让 Write 更慢，而且占空间。**

---

## Insert 的问题

假设：

```sql
INSERT INTO Users
VALUES (...);
```

如果没有 Index：

```text
写 Users table
```

就结束。

但如果有：

```text
email index
age index
city index
name index
created_at index
```

数据库需要写入 Table 并更新相关索引；因此索引优化读路径的同时也增加维护成本：

```mermaid
flowchart TD
    WriteOp["Insert / Update / Delete"] --> Table["写入 Table"]
    WriteOp --> Indexes["维护相关 Indexes"]
    Indexes --> WriteCost["Write 更慢"]
    MoreIndexes["更多 Indexes"] --> Read["Read 更快"]
    MoreIndexes --> Storage["Storage 更多"]
```

---

## 面试核心 Trade-off

> **Index = trade storage + write performance for read performance.**

大白话：

> 给一本书做目录，读书的人找东西很快。
>
> 但是每次作者修改内容，都得重新维护目录。

---

# 5. Physical Storage 为什么重要？

数据库真正的数据最终存储在：

```text
SSD / Disk
```

磁盘读取非常怕：

```text
Random I/O
```

Query 需要从不相邻位置读取页面时，会产生额外的随机 I/O：

```mermaid
flowchart LR
    Query["Query"] --> Page1["读取 Disk Page A"]
    Page1 -->|随机跳转| Page2["读取 Disk Page B"]
    Page2 -->|再次跳转| Page3["读取 Disk Page C"]
```

会很慢。

所以数据库 Index 的设计目标不只是：

```text
少比较几个数字
```

更重要的是：

> **尽量减少昂贵的 Disk I/O。**

这也是为什么 B-Tree / B+ Tree 会成为数据库最常见的 Index。

---

# 6. B-Tree Index ⭐ 最重要

```mermaid
flowchart TD
    Root["Root page：20 | 50 | 90"]
    Root --> L1["Leaf page：5 | 8 | 10"]
    Root --> L2["Leaf page：35"]
    Root --> L3["Leaf page：55 | 67"]
    Root --> L4["Leaf page：91 | 100 | 102"]
```


绝大多数传统关系型数据库的默认 Index 都基于：

```text
B-Tree / B+ Tree
```

例如：

```text
PostgreSQL
MySQL
```

---

## 为什么不用普通 Binary Search Tree？

Binary Tree：

```text
          50
        /    \
      25      75
     /  \    /  \
   10   30  60   90
```

每个节点通常只有：

```text
2 children
```

数据很多以后：

Tree 会很深。

例如：

```mermaid
flowchart TD
    Root["Root Page"] -->|Disk Read| Internal1["Internal Page"]
    Internal1 -->|Disk Read| Internal2["Internal Page"]
    Internal2 -->|Disk Read| Leaf["Leaf Page"]
```

每层都可能意味着一次 Disk I/O。

---

## B-Tree 的思想

B-Tree 一个 Node 可以存：

```text
很多 keys
+
很多 children
```

例如：

```text
             [20 | 40 | 60 | 80]

          /       |       |       \
       <20      20-40   40-60     >80
```

B-Tree 的节点需要遵守一些规则，才能保持树的平衡并支持快速查找：

* 所有叶子节点（Leaf Nodes）都在同一层，因此从根节点到叶子节点的路径长度相同。
* 每个节点能放多少个 Key（键）有上下限。若用 `m` 表示树的阶（order），常见的简化说法是节点大约能容纳 `m/2` 到 `m` 个 Key；不同资料对“阶”和边界条件的定义可能略有差异。
* 一个有 `k` 个 Key 的内部节点通常有 `k + 1` 个子节点（Children），分别对应 Key 之间以及两端的取值范围。
* 同一个节点里的 Key 按顺序排列。

这些规则适合数据库的磁盘存储方式。数据库通常把一个节点放进一个 Disk Page（磁盘页）里，常见页大小约为 8KB。这样数据库读取索引时，可以一次读入一整页，减少昂贵的 Disk I/O（磁盘输入/输出）。

例如，PostgreSQL 查找 `id = 350` 时，可能只需从磁盘读取两三页：先读 Root Node（根节点），再视情况读取 Internal Node（内部节点），最后读取 Leaf Node（叶子节点）。实际读取页数取决于数据量、树的高度、缓存命中情况和具体数据库实现。

这样 Tree：

```text
非常宽
非常矮
```

所以只需要少数几次 Disk I/O 就能找到数据。

**一个 Index 通常对应一棵独立的 B+ Tree。多个 Index = 多棵 B+ Tree，用不同字段给同一份数据建立不同“目录”。Primary/clustered B+ Tree 可能直接存完整 row；secondary B+ Tree 通常存 index key + primary key / row pointer。**


---

# 7. B-Tree 为什么是默认 Index？

因为它非常均衡。

它同时支持：

```text
Exact Match

Range Query

Sorting

Prefix Query
```

---

## Exact Match

```sql
WHERE user_id = 123
```

快速找到：

```text
123
```

---

## Range Query ⭐

```sql
WHERE age BETWEEN 20 AND 30;
```

B-Tree 数据是：

```text
有序的
```

找到：

```text
20
```

之后可以继续向后读取：

```text
21
22
23
...
30
```

所以 Range Query 很强。

---

## Sorting

例如：

```sql
SELECT *
FROM Posts
ORDER BY created_at;
```

如果：

```text
created_at
```

已经建立 B-Tree Index：

数据本身已经按照 Index 顺序组织。

数据库可以减少额外排序工作。

---

## Prefix / Inequality Query

例如：

```sql
WHERE age > 30
```

也非常适合 B-Tree。

---

# 8. B-Tree 查询复杂度

一般可以理解为：

```text
O(log N)
```

而 Full Table Scan：

```text
O(N)
```

例如：

```text
1 billion rows
```

Full Scan：

```text
可能扫描大量 rows
```

B-Tree：

只需要沿着很浅的 Tree 找到目标区域。

---

# 9. LSM Tree（Log-Structured Merge Tree）

B-Tree 很适合读。

但有些系统：

```text
疯狂写数据
```

例如：

```text
Logs

Metrics

IoT Events

Time Series

Messages
```

这时候经常使用：

```text
LSM Tree
```

---

## LSM Tree 的核心思想

> **先快速写内存，再批量、顺序地写磁盘。**





大致过程是先写入内存，再将满的 MemTable 刷写到磁盘；多个 SSTable 随后由后台 Compaction 合并：

```mermaid
flowchart LR
    Write["Incoming write"] --> WAL["Append to Write-Ahead Log"]
    Write --> MemTable["Memory：MemTable（有序结构）"]
    MemTable -->|满了，Flush| SSTable1["Immutable SSTable：有序 Segment"]
    MemTable -->|后续 Flush| SSTable2["Another sorted Segment"]
    SSTable1 --> Compaction["Background Compaction"]
    SSTable2 --> Compaction
    Compaction --> Merged["更少、更新且有序的 SSTables"]
```

---

## SSTable（Sorted String Table，有序字符串表）

SSTable 是 LSM Tree 在磁盘上保存的一份数据文件：里面的 Key（键）按顺序排列，文件写好后通常不会原地修改（Immutable，不可变）。可以把它理解成一批已经排好序的 Key-Value（键值对）数据。

例如SSTable:

Key       Value
---------------------
apple     100
banana    250
cat       300
dog       420
eva       500

它的关键特征是：

* **Sorted（有序）**：Key 按顺序排列。
* **Key-Value（键值对）**：保存 `key → value`。
* **Immutable（不可变）**：写成 SSTable 后通常不在原文件上修改。
* **On Disk（磁盘存储）**：主要作为磁盘上的持久化数据文件。

如果 eva 后来从 500 更新成 600，通常不会原地修改旧 SSTable；新版本先进入 MemTable，之后形成新的 SSTable，Compaction 保留最新值：

```mermaid
flowchart LR
    Old["Old SSTable: eva → 500"] --> Compact["Compaction"]
    New["New SSTable: eva → 600"] --> Compact
    Compact --> Latest["保留最新版本: eva → 600"]
```

这里的 500、600 是 Value，也就是最终存储的数据（或序列化后的数据），不是 Index。Index 是另外的辅助结构，用来帮助快速定位 SSTable 里的 key，例如：

```mermaid
flowchart LR
    Index["Index: eva"] --> Block["SSTable 中 eva 所在的 data block"]
    Block --> Value["eva → 600"]
```

所以你可以记成：

SSTable 存的是实际的 sorted key-value data；Index 是帮助快速找到 SSTable 中某个 key 的辅助结构。

这点和前面讲的 B+ Tree Index（B+ 树索引）不太一样：B+ Tree 本身常常就是索引结构；SSTable 则是实际存放一批数据的文件，通常还会配套额外的 Index（索引）来加速查找。

## Compaction

Compaction 是 LSM Tree 在后台把磁盘上多个零散、重叠的 SSTable 进行合并、排序和清理的过程：它会保留同一个 key 的最新版本、删除旧版本和已经失效的 tombstone，并生成更少、更有序的新 SSTable，从而减少读取时需要检查的文件数量、提高查询性能并回收磁盘空间。 大白话就是：LSM Tree 为了让写入快，先把数据一批批“随便堆进文件柜”；Compaction 就是后台定期整理文件柜，把重复和过期文件扔掉，把剩下的重新排好。

Compaction 不负责整理 MemTable；MemTable 满了以后是通过 Flush 变成 SSTable。之后磁盘上 SSTable 越来越多，Compaction 再把这些 SSTables 合并、排序，清除旧版本/删除标记，并生成新的 SSTable。

```mermaid
flowchart LR
    S1["SSTable 1"] --> Compaction["Compaction"]
    S2["SSTable 2"] --> Compaction
    S3["SSTable 3"] --> Compaction
    Compaction --> New["新的 SSTable"]
```

---

## LSM Tree Trade-off

```text
Write performance ↑↑

Read complexity ↑

Background compaction ↑
```

所以非常适合：

> **Write-heavy workload**

常见于：

```text
Cassandra

RocksDB

LevelDB
```

---

# 10. B-Tree vs LSM Tree

|                 | **B-Tree**          | **LSM Tree**    |
| --------------- | ------------------- | --------------- |
| 核心优化            | Read                | Write           |
| 数据组织            | 原地维护有序 Tree         | 先内存写，再批量 Flush  |
| Read            | ⭐ 快                 | 可能查多个结构         |
| Write           | 需要维护 Tree           | ⭐ 非常快           |
| Range Query     | ⭐ 很好                | 支持，但更复杂         |
| Background Work | 较少                  | Compaction      |
| 适合              | Read-heavy / 通用 SQL | Write-heavy     |
| 大白话             | **边收到边整理文件柜**       | **先堆桌上，之后批量整理** |

---

# 11. Hash Index (Interview不常见)

Hash Index：

```sql
WHERE user_id = 123
```

平均：O(1) 非常快：

```mermaid
flowchart LR
    Key["user_id = 123"] --> Hash["hash(123)"]
    Hash --> Bucket["Bucket 87"]
    Bucket --> User["User 123"]
```

---

## 但是 Hash Index 有致命缺点

它不保持顺序。所以：

WHERE age = 30 很好。

但是：WHERE age BETWEEN 20 AND 30 不好。

因为：

```text
20 → Bucket 872

21 → Bucket 17

22 → Bucket 500

23 → Bucket 91
```

它们没有排在一起。

---

## B-Tree vs Hash Index

|             | B-Tree | Hash  |
| ----------- | ------ | ----- |
| `=`         | ✅      | ⭐ 非常好 |
| `>` `<`     | ✅      | ❌     |
| `BETWEEN`   | ✅      | ❌     |
| `ORDER BY`  | ✅      | ❌     |
| Range Query | ⭐      | ❌     |
| 数据是否有序      | Yes    | No    |

所以：

> **只需要 Exact Lookup → Hash 很好。**

> **需要 Range / Sort → B-Tree 更好。**

---

# 12. Geospatial Index

![架构示意图](images/05-database-indexing-figure-16-1.png)

![架构示意图](images/05-database-indexing-figure-18-1.png)

![架构示意图](images/05-database-indexing-figure-21-1.png)

![架构示意图](images/05-database-indexing-figure-23-1.png)


现在查询：

```text
Find restaurants within 2km of me
```

如果数据库存：

```text
latitude
longitude
```

普通 B-Tree 很难高效解决二维空间搜索。因为：

```text
latitude + longitude
```

是二维关系。

所以需要：

```text
Geospatial Index
```

---

## 大白话

普通 Index：

> 像按照姓氏查电话簿。

Geospatial Index：

> 像 Google Maps：直接找“我周围 2km 有什么”。

适合：

```text
Uber：附近司机

Yelp：附近餐厅

Google Maps：附近地点

Dating App：附近用户
```

常见技术包括空间树结构、Geohash 等。

---

# 13. Inverted Index ⭐ Search System

假设：

有三篇文章：

```text
Document 1:
I love distributed systems

Document 2:
I love databases

Document 3:
Database systems are interesting
```

传统数据库：

```text
Document → Words
```

Inverted Index：

反过来：

```text
Word → Documents
```

例如：

```text
love
→ Doc1, Doc2

systems
→ Doc1, Doc3

database
→ Doc2, Doc3
```

---

## 为什么叫 Inverted？

正常：

```text
Document → Words
```

反过来：

```text
Word → Documents
```

所以叫：

```text
Inverted Index
```

---

## 大白话

就像一本书最后面的：

```text
关键词索引

Cache .......... 20, 53, 91
Database ....... 30, 80, 120
Redis .......... 55, 72
```

输入：

```text
Redis
```

立刻知道：

```text
在哪些页面
```

---

## 用在哪里？

全文搜索：

```text
Google

Elasticsearch

Search Engine

Document Search
```

如果系统设计：

```text
Design Google Search

Design Yelp Search

Design Twitter Search
```

应该想到：

> **Inverted Index**

---

# 14. Composite Index（复合索引）⭐ 面试高频

```mermaid
flowchart TD
    Query["WHERE user_id = 123<br/>AND created_at > 2024-01-01"] --> Root["Composite B-tree root：(120, 130)"]
    Root --> Left["Leaf：101、119 的记录"]
    Root --> Right["Leaf：122、123、125 的记录"]
    Right --> Match["命中：(123, 2024-01-02)<br/>(123, 2024-01-03)"]
```


Composite Index：

> **一个 Index 同时包含多个 Column。**

例如经常查询：

```sql
SELECT *
FROM Orders
WHERE user_id = 123
AND created_at > '2026-01-01';
```

可以建立：

```sql
CREATE INDEX idx_user_created
ON Orders(user_id, created_at);
```

Index：

```text
(user_id, created_at)
```

---

## Column 顺序非常重要

例如：

```text
(user_id, created_at)
```

通常非常适合：

```sql
WHERE user_id = ?
```

以及：

```sql
WHERE user_id = ?
AND created_at > ?
```

但不能简单认为它等价于：

```text
(created_at, user_id)
```

---

## 大白话

电话簿按照：

```mermaid
flowchart TD
    LastName["姓"] --> FirstName["名"]
```

排序。

你知道：

```text
姓 = Liu
```

很好找。

你知道：

```text
姓 = Liu
名 = Eva
```

更好找。

但如果只知道：

```text
名 = Eva
```

就没有那么好用了。

这就是 Composite Index 的：

> **Leftmost Prefix（最左前缀）**

---

# 15. Covering Index

普通 Index：

```mermaid
flowchart TD
    Query["Query"] --> Index["查 Index"]
    Index --> Included{"所需字段都在 Index 中？"}
    Included -->|否| Pointer["找到 Row ID / primary key"]
    Pointer --> Table["读取 Table 中的完整数据"]
    Table --> Return["返回结果"]
    Included -->|是：Covering Index| Return
```

这还需要一次额外 lookup。

---

Covering Index：

如果 Query 需要的数据：

**全部已经在 Index 里面**

就不用回 Table。

例如：

```sql
SELECT user_id, created_at
FROM Orders
WHERE user_id = 123;
```

如果 Index：

```text
(user_id, created_at)
```

需要的数据已经全部在 Index。

数据库可直接从 Index 返回所需字段，不需要回 Table。

---

## 大白话

普通 Index：

> 目录告诉你：“答案在第500页。”
>
> 你还需要翻到500页。

Covering Index：

> **目录上直接把答案写出来了。**

连第500页都不用翻。

所以更快。

---

# 16. Index 的 Cost

Index 不是免费的。

每增加一个 Index：

### Storage ↑

需要额外空间存 Index。

### Write Latency ↑

执行：

```text
INSERT
UPDATE
DELETE
```

都可能需要维护 Index。

### Memory ↑

热门 Index pages 通常希望放进 memory / buffer cache。

### Operational Complexity ↑

需要考虑：

```text
哪个 Index 真正有用？

有没有重复 Index？

Query Planner 是否使用？

Index 是否太大？
```

---

# 17. 什么 Column 应该建 Index？

通常优先考虑经常出现在：

```sql
WHERE

JOIN

ORDER BY

GROUP BY
```

中的字段。

例如：

```sql
SELECT *
FROM Orders
WHERE user_id = 123
ORDER BY created_at DESC;
```

可以考虑 Composite Index `(user_id, created_at)`。

```mermaid
flowchart LR
    UserId["user_id = 123"] --> Index["Composite Index"]
    CreatedAt["created_at range / sort"] --> Index
    Index --> Rows["按 created_at 定位并返回 Rows"]
```

---

## 不要看到 Column 就建 Index

例如一个字段：

```text
is_active
```

只有：

```text
true
false
```

如果：

```text
99% = true
```

单独给它建立普通 Index 可能帮助不大。

因为数据库最后还是要读取大量 rows。

这涉及：

> **Index Selectivity**

---

# 18. Index Selectivity

好的 Index 通常能够：

> **快速把搜索范围缩得非常小。**

例如：

```text
email
```

几乎每个人不同：

Selectivity 很高。

非常适合 Index。

---

而：

```text
gender
```

假设只有几个值：

Index 并没有缩小多少范围。

Selectivity 较低。

```mermaid
flowchart LR
    Users["1亿 users"] -->|高 Selectivity：email| One["1 user"]
    Users -->|低 Selectivity：gender| Many["几千万 users"]
```

---

# 19. Index 类型总表 ⭐

```mermaid
flowchart TD
    Need{"需要快速查数据？"} -->|否| Scan["Full Table Scan"]
    Need -->|是| Large{"表是否大于约 10k 行？"}
    Large -->|否| Scan
    Large -->|是| Type{"主要查询什么？"}
    Type -->|全文搜索| Inverted["Inverted Index"]
    Type -->|地理位置| Geo["Geospatial Index"]
    Type -->|内存中的精确匹配| Hash["Hash Index"]
    Type -->|其他常见查询| BTree["B-Tree"]
```

> 图中的 10k 行只是帮助理解的粗略示意，不是通用的建索引阈值；实际要看查询计划和测量结果。

```mermaid
flowchart TD
    Multi{"经常一起查询多个列？"} -->|是| Composite["考虑 Composite Index"]
    Heavy{"少数列被大量读取？"} -->|是| Covering["考虑 Covering Index"]
```


| Index                  | 核心特点                                         | 最适合                  | 不适合                  | 大白话            |
| ---------------------- | -------------------------------------------- | -------------------- | -------------------- | -------------- |
| **B-Tree / B+ Tree ⭐** | 有序、平衡                                        | Exact + Range + Sort | 极端 Write-heavy       | **书本目录**       |
| **LSM Tree**           | Memory Write + Sequential Flush + Compaction | Write-heavy          | 对读路径和 compaction 更复杂 | **先堆桌上，再批量整理** |
| **Hash Index**         | Hash Lookup                                  | Exact Match          | Range / Sorting      | **知道身份证号直接找人** |
| **Geospatial Index**   | 空间位置搜索                                       | Nearby Search        | 普通文本查询               | **地图找附近餐厅**    |
| **Inverted Index**     | Word → Documents                             | Full-text Search     | 普通事务查询               | **书后的关键词索引**   |
| **Composite Index**    | 多 Column 联合索引                                | 多条件 Query            | Column 顺序选错会降低效果     | **先按姓、再按名排列**  |
| **Covering Index**     | Query 所需字段全部在 Index                          | 避免回表                 | Index 更大、维护成本更高      | **目录直接写了答案**   |

---

# 20. 系统设计什么时候主动提 Index？

当你的设计里出现：

```text
大量 Database Reads
```

不要条件反射：

```text
Redis!
```

应该先问：

> **Query 本身有没有正确的 Index？**

例如设计 Ticketmaster：

```sql
SELECT *
FROM Events
WHERE venue_id = ?
AND start_time BETWEEN ? AND ?;
```

你可以主动说：

> I'll create a composite index on `(venue_id, start_time)` because our common access pattern filters by venue and performs a range query on start time.

这比单纯说：

> I'll use PostgreSQL.

体现的数据库设计能力强很多。

---

# 21. Index vs Cache

这两个千万不要混。

|            | Database Index    | Cache             |
| ---------- | ----------------- | ----------------- |
| 解决什么？      | **数据库内部怎么更快找到数据** | **尽量不要访问数据库**     |
| 数据在哪里？     | Database          | RAM / Redis       |
| Full data？ | 通常指向原数据           | 保存数据副本            |
| 写入影响       | 维护 Index          | Cache consistency |
| 典型技术       | B-Tree            | Redis             |

大白话：

> **Index = 去超市以后，用货架地图快速找到牛奶。**
>
> **Cache = 牛奶已经放在家里冰箱，连超市都不用去。**

所以优化顺序可能是：

```mermaid
flowchart TD
    User --> Cache["Redis Cache"]
    Cache -->|hit| Result["返回缓存结果"]
    Cache -->|miss| Database
    Database --> Index["B-Tree Index"]
    Index --> Row["读取 Row"]
```

Cache Miss 并不意味着：

```text
数据库 Full Table Scan
```

数据库内部依然可以使用 Index 快速找到数据。

---

# 22. 面试标准回答

如果面试官问：

> How would you optimize database queries?

可以回答：

> I would first look at the application's access patterns and create indexes for frequently queried fields. For most relational database queries, I would use B-tree indexes because they efficiently support both exact lookups and range queries. If queries frequently filter by multiple columns, I would consider a composite index with the column order matching the access pattern. For read-heavy queries, a covering index can avoid additional table lookups. However, indexes have a cost: they consume storage and increase write latency because every insert, update, or delete may require index maintenance.

中文理解：先看应用最常执行哪些查询，再为经常用于查询的字段建索引。大多数关系型数据库查询可以使用 B-Tree Index，因为它既适合精确查找（Exact Lookup），也适合范围查询（Range Query）。如果常用查询会按多个字段过滤，可以根据查询条件的顺序考虑建立 Composite Index（复合索引）。对于读很多的查询，Covering Index（覆盖索引）可以避免额外回表。不过索引会占用存储空间，而且每次 Insert、Update 或 Delete 都可能需要维护索引，从而增加写入延迟（Write Latency）。

如果设计 Search：

> For full-text search, I would use an inverted index rather than a traditional B-tree index.

中文理解：如果要做全文搜索（Full-Text Search），我会考虑 Inverted Index（倒排索引），而不是传统的 B-Tree Index。

如果设计 Write-heavy 系统：

> For a write-heavy workload such as metrics or event ingestion, I would consider an LSM-tree-based datastore because it optimizes writes through sequential flushing and background compaction.

中文理解：如果系统主要处理写入（Write-heavy Workload），例如写入 Metrics（指标）或接收 Events（事件），我会考虑基于 LSM Tree 的存储，因为它通过顺序 Flush（刷写）和后台 Compaction（压缩整理）来优化写入。
---

# 23. 最终记忆图

```text
Database Index
│
├── B-Tree ⭐
│     └── 通用默认选择
│         Exact + Range + Sort
│
├── LSM Tree
│     └── Write Heavy
│
├── Hash Index
│     └── Exact Lookup
│
├── Geospatial Index
│     └── Nearby Search
│
├── Inverted Index
│     └── Full-text Search
│
├── Composite Index
│     └── Multiple Columns
│
└── Covering Index
      └── 不用回表
```

## 一句话总结

> **Database Index = 给数据库建立“目录”，避免 Full Table Scan。**
>
> **B-Tree 是默认选择，因为 Exact Lookup、Range Query 和 Sorting 都表现很好；LSM Tree 偏 Write-heavy；Hash 偏 Exact Lookup；Geospatial 解决附近搜索；Inverted Index 解决全文搜索；Composite Index 优化多字段查询；Covering Index 进一步避免回表。**


# 帮助理解的细节问题

# B+ Tree 与 Multiple Indexes — Database Indexing 笔记

## 1. 一个 Index 通常对应一棵独立的 B+ Tree

假设有一张表：

```sql
Users(
  user_id,
  email,
  age,
  city
)
```

如果建立：

```sql
PRIMARY KEY (user_id);

CREATE INDEX idx_email ON Users(email);

CREATE INDEX idx_age ON Users(age);
```

可以理解成：

```mermaid
flowchart TD
    Users["Users 原始数据"] --> UserId["B+ Tree #1: user_id"]
    Users --> Email["B+ Tree #2: email"]
    Users --> Age["B+ Tree #3: age"]
```

也就是说：

> **多个 Index = 多棵独立的 B+ Tree。**

每一棵树按照不同字段排序。

---

## 2. B+ Tree 里面存什么？

### Internal Nodes（非叶子节点）

主要负责导航：

```text
index key
+
child pointer
```

例如：

```mermaid
flowchart TD
    Root["Internal node: [30 | 50]"]
    Root -->|< 30| Left["Child range: < 30"]
    Root -->|30–50| Middle["Child range: 30–50"]
    Root -->|> 50| Right["Child range: > 50"]
```

---

### Leaf Nodes（叶子节点）

通常保存：

```text
indexed value
+
row pointer / primary key
```

例如 `age` index：

```text
25 → row 102
30 → row 101
40 → row 103
```

所以：

> **Index 本身通常不是完整原始数据，而是“索引值 + 如何找到原始 row”。**

---

## 3. Secondary Index 如何查数据？

例如：

```sql
CREATE INDEX idx_email
ON Users(email);
```

概念上：

```text
email B+ Tree

alice@gmail.com → row / PK
bob@gmail.com   → row / PK
eva@gmail.com   → row / PK
```

查询：

```sql
SELECT *
FROM Users
WHERE email = 'eva@gmail.com';
```

流程：

```mermaid
flowchart LR
    Query["Query email"] --> EmailIndex["Secondary email B+ Tree"]
    EmailIndex -->|找到 eva@gmail.com| Pointer["Row pointer / primary key"]
    Pointer --> Table["Table Lookup: 读取完整 User row"]
```

---

## 4. Clustered Index 是一个重要例外

以 MySQL InnoDB 为例：

> **Primary Key 对应的 clustered B+ Tree，其叶子节点直接保存完整 row。**

例如：

```mermaid
flowchart TD
    Tree["Primary Key / Clustered B+ Tree"] --> Leaf["Leaf Node: full row"]
    Leaf --> Fields["user_id = 123; name = Eva; email = …; age = …"]
```

所以 Primary Key B+ Tree 本身就组织了真正的表数据。

---

## 5. Secondary Index 在 InnoDB 中通常存 Primary Key

例如：

```sql
CREATE INDEX idx_email
ON Users(email);
```

Secondary B+ Tree 的叶子可能是：

```text
eva@gmail.com → user_id = 123
```

查询完整 row：

```mermaid
flowchart LR
    Secondary["Secondary B+ Tree"] -->|找到 user_id = 123| Primary["Primary / Clustered B+ Tree"]
    Primary --> Row["完整 row"]
```

这通常叫：

> **回表（Table Lookup / Bookmark Lookup）**

---

## 6. 多个 Index 怎么工作？

例如：

```sql
CREATE INDEX idx_email ON Users(email);

CREATE INDEX idx_age ON Users(age);

CREATE INDEX idx_city ON Users(city);
```

就是三套不同目录：

```mermaid
flowchart TD
    Users["Users rows"] --> Email["email B+ Tree"]
    Users --> Age["age B+ Tree"]
    Users --> City["city B+ Tree"]
```

每棵树独立排序：

```text
email:
alice...
bob...
eva...

age:
20
25
30
35

city:
Austin
Boston
Seattle
```

同一条 Eva 的 row，可以同时被多棵 Index 引用。

---

## 7. 为什么多个 Index 会让写入变慢？

插入：

```sql
INSERT INTO Users
VALUES (...);
```

如果有多个 Index，数据库不仅要写主数据，还要维护所有索引：

```mermaid
flowchart TD
    Insert["Insert row"] --> Primary["Update Primary B+ Tree"]
    Insert --> Email["Update Email B+ Tree"]
    Insert --> Age["Update Age B+ Tree"]
    Insert --> City["Update City B+ Tree"]
```

所以：

```text
更多 Index
=
Read 更快
但
Write 更慢
Storage 更多
```

大白话：

> **每多一个 Index，就等于多维护一本目录。**
>
> 查书更快，但每次修改书内容时，所有相关目录都要更新。

---

## 8. Composite Index 是不是一棵新的 B+ Tree？

是。

例如：

```sql
CREATE INDEX idx_user_time
ON Posts(user_id, created_at);
```

这是一棵新的 B+ Tree，其 key 是：

```text
(user_id, created_at)
```

叶子顺序可能是：

```text
(1, 2026-01-01)
(1, 2026-01-03)
(1, 2026-01-10)
(2, 2026-01-02)
(2, 2026-01-08)
```

先按：

```text
user_id
```

排序，

同一个 user 内再按：

```text
created_at
```

排序。

因此：

```sql
WHERE user_id = 1
ORDER BY created_at
```

非常适合这个 Composite Index。

---

## 9. Covering Index 是什么？

普通 Index：

普通 Index 需要通过 row / PK 再读取 Table；流程与前文相同。

Covering Index：

如果 Query 需要的字段全部已经在 Index 中：

```sql
SELECT user_id, created_at
FROM Posts
WHERE user_id = 1;
```

而 Index 是：

```text
(user_id, created_at)
```

数据库可以直接从这棵 B+ Tree 返回查询所需字段，不需要回表。

大白话：

> 普通 Index 是“目录告诉你答案在第 500 页”。
>
> Covering Index 是“目录上已经直接写了答案”。

---

## 10. 最好记的生活例子

假设学校有一套学生档案：

```text
Student Records
```

另外做了三本目录：

```text
按学号排序

按姓名排序

按年龄排序
```

这三本目录：

> **就是三棵不同的 B+ Tree。**

同一个学生 Eva 会同时出现在不同目录里，但最终都指向同一份真实档案。

---

## 11. 最终结构图

```mermaid
flowchart TD
    Primary["Primary Key / Clustered B+ Tree"] --> Rows["Users Table: full row data"]
    Email["email B+ Tree: email → PK"] --> Rows
    Age["age B+ Tree: age → PK"] --> Rows
    City["city B+ Tree: city → PK"] --> Rows
```

---

## 一句话总结

> **一个 Index 通常对应一棵独立的 B+ Tree。**
>
> **多个 Index = 多棵 B+ Tree，用不同字段给同一份数据建立不同“目录”。**
>
> **Primary / Clustered B+ Tree 可能直接存完整 row；Secondary B+ Tree 通常存 index key + primary key / row pointer。**
>
> **更多 Index 会提升查询速度，但增加写入成本和存储成本。**


# 工程拓展：把索引理解到数据库内部

## 1. B+ Tree 为什么只需要少量磁盘页？

想象学校有一亿份档案，每个目录页可以指向 200 个下级页。三次分叉就能覆盖 800 万个叶子位置，四次覆盖 16 亿个位置。这只是扇出示意，真实容量还取决于键长度、页大小和填充率。根和热门内部页通常已经在 buffer cache 中，因此树高不等于实际磁盘读取次数。

插入时，先找到叶子页；页满则分裂，父节点增加分隔键，必要时向上递归。删除可能产生空洞或需要合并，具体由引擎决定。B+ Tree 的叶子有序，通常可沿叶子顺序扫描范围。上文 O(log N) 是定位成本，返回 K 条记录还需要处理 K 条结果。

## 2. PostgreSQL 与 InnoDB 回表区别

PostgreSQL 普通 B-tree 叶子通常存 heap tuple 的 TID，找到后访问 heap。InnoDB 主键聚簇树叶子存整行，二级索引叶子存主键，因此查询完整行可能再走一次主键树。PostgreSQL 的 index-only scan 即使字段齐全，也可能因 MVCC 可见性检查而访问 heap；visibility map 标记 all-visible 时才容易真正避免访问。

大白话：一个图书馆目录写书架地址，另一个目录先写档案编号，再用编号目录找档案。两者都叫索引，但实现不同。

## 3. WAL、MemTable、SSTable：断电怎么办？

LSM 写入像餐厅先把订单记在收银流水，再放到厨房白板。WAL（Write-Ahead Log）是可恢复流水，MemTable 是内存中的有序数据，SSTable 是已经刷到磁盘的不可变文件。通常写入 WAL 和 MemTable，按持久化策略确认成功。断电后内存丢失，可重放已持久化 WAL 恢复未 flush 数据。仅写入操作系统缓存不一定等于持久化，fsync 策略决定承诺。

```mermaid
flowchart LR
  W[Write] --> L[WAL]
  W --> M[MemTable]
  M --> F[Flush]
  F --> S[SSTable]
  S --> C[Compaction]
```

读取 eva 时先查内存，再检查可能包含该 key 的磁盘文件，按版本选择最新可见记录。Bloom Filter 像门卫名单：说一定没有就跳过文件，说可能有还要检查。正常构建的 Bloom Filter 不会漏掉已加入的键，但可能误报。删除写入 tombstone，不能立刻扔掉删除标记，否则旧文件中的值可能复活；需满足版本、快照和复制等安全条件。

Compaction 不是免费：一个 1GB 数据集可能在多个层级反复写入，产生 write amplification。读多个文件叫 read amplification；旧版本占用空间叫 space amplification。写入高峰时 compaction 跟不上可能造成写入停顿。LSM 并不保证所有写入场景都比 B-tree 快。

## 4. Geohash、Quadtree 与 R-tree

Geohash 把地图递归划成网格，附近地点常有相同前缀，但边界两侧的地点可能前缀不同。找 2km 内餐厅时，查询覆盖圆形的多个网格，再计算真实距离过滤。Quadtree 像把拥挤城市不断四等分，空旷山区保持大格子。R-tree 用包围矩形组织空间对象，适合空间相交和范围查找。候选筛选不等于精确距离判断。

## 5. 倒排索引怎样处理 AND 查询？

假设 security 的 posting list 是 [1,3,5,8]，agent 是 [2,3,8,9]。两个有序列表用双指针求交集得到 [3,8]。短语搜索还需词的位置；排名可能用 BM25 等方法。大小写、词干归一化决定 database 和 databases 是否被视为同一个词。搜索索引通常是派生数据，通过 CDC 或事件异步更新，不能替代交易数据库的权威记录。

# 工程拓展：不用 Redis，如何一步一步优化 Read？

## 案例：Ticketmaster 查询某场馆未来演出

假设 Events 有 1 亿行，查询如下：

```sql
SELECT event_id, start_time, title
FROM events
WHERE venue_id = 42 AND start_time >= now()
ORDER BY start_time, event_id LIMIT 20;
```

没有合适索引时，可能扫描大量行、过滤、排序。先建与查询一致的索引：

```sql
CREATE INDEX events_venue_time ON events
  (venue_id, start_time, event_id) INCLUDE (title);
```

先定位 venue_id=42 的区间，再从当前时间开始顺序读 20 条。INCLUDE 的 title 用于覆盖查询，不参与排序。假设符合条件的记录有 10 万条，合适的索引加 LIMIT 有机会只读很小一部分；不是承诺固定 I/O 次数。

## 如何确认索引真的生效？

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT event_id, start_time, title FROM events
WHERE venue_id = 42 AND start_time >= now()
ORDER BY start_time, event_id LIMIT 20;
```

看 Seq Scan / Index Scan / Index Only Scan、实际行数与估计行数、Sort、Buffers hit/read、执行时间。EXPLAIN ANALYZE 会实际执行语句，生产环境慎用昂贵查询和写操作。若 99% 的记录都符合条件，顺序扫描可能更便宜。低基数字段也并非不能索引：若只有 0.1% 的订单 pending，可用 PostgreSQL partial index：

```sql
CREATE INDEX pending_orders ON orders(created_at)
WHERE status = 'pending';
```

## 常见索引失效或效果差的例子

| 查询 | 问题 | 改进 |
|---|---|---|
| WHERE lower(email)=... | 普通 email 索引未必匹配表达式 | 表达式索引或统一存储格式 |
| WHERE created_at::date = ... | 对列做转换 | 改为时间范围，注意时区 |
| WHERE title LIKE '%abc%' | 前导通配符 | 全文或 trigram 索引，按语义选择 |
| OFFSET 100000 LIMIT 20 | 仍需跳过大量记录 | keyset pagination |
| SELECT * | 回表与网络传输增加 | 只取需要字段 |

联合索引不是绝对的最左前缀禁令：优化器可能采用 skip scan 或其他策略，但不要依赖它替代符合主要查询的列顺序。多个单列索引也可能通过 bitmap 合并，却不一定能同时满足排序。

## 优化阶梯

1. 测量 p95/p99、慢查询、CPU、I/O、锁等待和连接池。
2. 修正 SQL、N+1、分页、返回字段，建立正确索引并验证执行计划。
3. 对重复昂贵聚合考虑 materialized view 或预计算，明确刷新延迟。
4. 读流量仍过大时考虑 read replica，注意复制延迟与 read-your-writes。
5. 热点重复读取且允许短暂旧值时考虑 Redis；缓存命中率低时可能收益有限。
6. 单机容量或写入瓶颈才考虑分片，不能用读缓存掩盖所有问题。

**面试英文：** Before introducing Redis, I would inspect query plans, optimize access patterns, and add targeted composite or covering indexes. If the database is still saturated, I would consider read replicas or caching depending on the freshness requirements and workload.

自测：为什么 B+ Tree 比二叉树更适合磁盘？为什么 WAL 不能被 MemTable 替代？为什么覆盖索引在 PostgreSQL 不一定完全避免回表？为什么 99% 命中的过滤条件可能走全表扫描？能解释这些问题，就不只是记住了索引名称。
