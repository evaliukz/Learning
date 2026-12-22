# 04　先用一个库，还是另建搜索系统？

[目录](README.md)　·　[上一篇](03-search.md)　·　[下一篇](05-places.md)

> **建议起点**　先让 PostgreSQL 保存商户与评价，用 PostGIS 处理距离，用文本索引处理店名。确认搜索的性能、相关性或独立扩容需求超出这套方案后，再把搜索移到 Elasticsearch。

这两条路线解决同一件事。你可以让图书馆自己维护检索目录，也可以另开一个查书网站。后者能专门优化查书体验，但新书到了、书搬架了、旧书下架了，网站都得跟着更新。

## 1　路线 A · PostgreSQL 加适合查询的索引

```mermaid
flowchart TD
    C["Client"] --> G["API Gateway"]
    G -->|"搜索和详情"| B["Business Service"]
    G -->|"新增评价"| R["Review Service"]
    B -->|"组合过滤、按 ID 查详情"| P[("PostgreSQL 主库")]
    R -->|"唯一约束和本地事务"| P
    P --- S["PostGIS 与 GiST 空间索引"]
    P --- T["全文检索与 GIN 倒排索引"]
    P --- K["类别和评价分页索引"]
    classDef core fill:#DDF5EE,stroke:#13796A,color:#0C493F
    class P core
```

图下方是数据库内的能力，无需部署三个额外服务。评价写入时，明细与分数在同一事务里变化。搜店也直接查主库时，省去了另一份搜索副本的同步问题。若以后增加缓存和只读副本，仍要考虑它们的延迟。

### 先用中文读懂四个名字

| 名字 | 在这里做什么 | 生活直觉 |
|---|---|---|
| **PostGIS** | 给 PostgreSQL 增加地理类型、距离和区域判断 | 让图书馆员也会看地图 |
| **GiST** | 一种可支持空间索引的索引框架 | 先排除绝不可能相交的区域 |
| **Full-text search + GIN** | 把店名拆成词，用倒排索引加速匹配 | 按关键词查到相关书号 |
| **pg_trgm** | 把文本拆成连续的三字符片段，支持子串与相似度检索 | 店名只记住中间几个字，也有机会找到 |

其中后两行是两种不同的文字需求。找独立单词 `coffee` 时用全文检索。希望 `Coffeehouse` 也能被子串 `offee` 查到时，可以评估 `pg_trgm`。先问清用户想怎么搜，再决定要建哪些索引。

### 可选精读 · 怎么把这件事写成 SQL

沿用第 01 篇的表。商户位置列 `location` 约定为 `geography(Point, 4326)`，存地球上的一个点。建表前先启用 PostGIS。以下是相关索引的示例，省略建表与历史数据导入。

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE INDEX biz_location_gist
    ON businesses USING gist (location);

CREATE INDEX biz_name_fts
    ON businesses USING gin (to_tsvector('simple', name));

CREATE INDEX biz_category
    ON businesses (category);

CREATE INDEX reviews_page
    ON reviews (business_id, created_at DESC, id DESC);
```

为什么最后一行专门给评价建索引？联合唯一约束的开头是 `user_id`，适合回答「这个人评过这家店吗」。详情页的问题是「这家店最近的 20 条评价是什么」，用 `business_id` 开头、后接时间和 ID 的排序更贴合。

现在搜「两公里内的 Coffee 咖啡馆」，按距离再按店号排。

```sql
WITH origin AS (
    SELECT ST_SetSRID(ST_MakePoint(-122.12, 47.67), 4326)::geography AS p
)
SELECT b.id, b.name, b.review_count,
       b.rating_sum::numeric / NULLIF(b.review_count, 0) AS avg_rating,
       ST_Distance(b.location, origin.p) AS distance_m
FROM businesses AS b
CROSS JOIN origin
WHERE b.category = 'cafe'
  AND to_tsvector('simple', b.name) @@ plainto_tsquery('simple', 'coffee')
  AND ST_DWithin(b.location, origin.p, 2000)
ORDER BY distance_m, b.id
LIMIT 20;
```

| 看到这一行 | 在脑中翻译 |
|---|---|
| `ST_MakePoint(-122.12, 47.67)` | 构造中心点，先经度 longitude，后纬度 latitude |
| `CROSS JOIN origin` | 中心点只有一行，让每家店都能拿它作比较 |
| `@@` | 判断这家店的词是否匹配搜索词。索引与查询使用一致的文本配置 |
| `ST_DWithin(..., 2000)` | 对 geography 来说单位是米。可借助空间索引先缩小范围，再验证距离 |
| `ST_Distance` | 计算距离，供展示和排序 |
| `ORDER BY distance_m, b.id` | 同样近时用唯一店号打破平局，方便稳定翻页 |

**常见误会**　既然上一章有两遍过滤，这里还要把结果拉回 Python 再算一次吗？不必。能直接表达半径判断的数据库函数已经完成这项工作。两遍是理解原理的方式，不要求写两次网络请求。

如果确认需求是子串匹配，另一种文字索引和查询可以这样配套。

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX biz_name_trgm ON businesses USING gin (name gin_trgm_ops);

SELECT id, name FROM businesses WHERE name ILIKE '%offee%';
```

`pg_trgm` 适合这类模式和相似度查询。完整词检索、任意子串检索、错别字容忍都要分别定义预期。例子用英文店名，换成中文店名还要验证分词和召回效果。

## 2　路线 B · 权威数据在主库，搜索读自己的索引

假设用户开始要求拼写容错、同义词、复杂相关性排序。热门城市的搜索还会拖慢提交评价。现在有了充分理由让搜索独立扩容。

```mermaid
flowchart TD
    C["Client"] --> G["API Gateway"]
    G -->|"查找和详情"| B["Business Service"]
    G -->|"评价"| R["Review Service"]
    B -->|"详情或评价列表"| P[("PostgreSQL 主库")]
    R -->|"事务写入"| P
    P -->|"已提交的变更"| X["CDC 与事件流"]
    X --> W["Indexer 构建商户文档"]
    W -->|"按商户 ID 更新"| E[("Elasticsearch")]
    B -->|"全文、距离、类别、排序"| E
    classDef truth fill:#DDF5EE,stroke:#13796A,color:#0C493F
    classDef copy fill:#E6F0FF,stroke:#3965B3,color:#173D80
    class P truth
    class E copy
```

这里有三条路。**搜索**去 Elasticsearch，简称 ES。**详情**按店号回关系库取资料和一页评价。**新评价**只向主库提交，主库的变更异步更新搜索文档。

**为什么保留关系库？** 一张搜索卡片可以整体替换。提交评价却要同时检查一对 ID 的唯一性、插入明细、修改另一张表的汇总。关系库能把这些操作放进一个本地事务。只靠更新一份搜索文档，无法自动保证跨记录的业务规则。把 ES 当作可重建的查询副本，就能在索引损坏时从主库恢复。

一份搜索文档放足够画出商户卡片的字段，例如店号、店名、分类、坐标、均分、票数和所属区域。搜索返回 20 家店时就能直接画列表。若每家店都要额外查一次数据库，就变成 1 次搜索加 20 次补查，即 **N+1 queries**。确实需要更鲜的数据时，尽量按一批 ID 一起查。

### 可选精读 · 同样的条件怎么写进一个 ES 请求

假设 `name` 是 `text`，`category` 是 `keyword`，`location` 是 `geo_point`，另有可排序、唯一的数值字段 `business_id`。这里三个条件都是门槛，最终只按距离和店号排序。

```json
{
  "size": 20,
  "query": {
    "bool": {
      "filter": [
        { "match": { "name": "coffee" } },
        { "term": { "category": "cafe" } },
        {
          "geo_distance": {
            "distance": "2km",
            "location": { "lat": 47.67, "lon": -122.12 }
          }
        }
      ]
    }
  },
  "sort": [
    {
      "_geo_distance": {
        "location": { "lat": 47.67, "lon": -122.12 },
        "order": "asc",
        "unit": "m"
      }
    },
    { "business_id": "asc" }
  ]
}
```

- `match` 让查询文本经过分析，`term` 精确匹配类别标签。`geo_distance` 决定资格，`_geo_distance` 决定排序。
- `filter` 只关心是否满足条件。如果希望名称越相关越靠前，把文本条件放进 `must`，再让排序明确使用 `_score`。仅仅让它参与打分，最后仍只按距离排，用户看到的顺序不会因此改变。
- 继续翻页时，可以把上一页最后一条返回的排序值交给 `search_after`。若还要求多页严格一致，再考虑固定查询快照。

## 3　CDC 到底做了什么

**Change Data Capture**，捕获数据库中已经提交的数据变更。像店里只有一本正式账本，门口的电子屏根据账本变化刷新。不让收银员每次结账还得跑到门口手工改屏幕。

```mermaid
sequenceDiagram
    participant R as Review Service
    participant P as 主库
    participant C as CDC 和事件流
    participant W as Indexer
    participant E as 搜索索引
    R->>P: 评价和商户汇总一起写
    P-->>R: 提交成功，可以回复用户
    P-->>C: 商户 42 的已提交变更
    C-->>W: 分发变更
    W->>E: 写入新版商户卡片
    E-->>W: 确认写入
    Note over W,E: 索引刷新后，搜索可见
```

### 为什么不在 Review Service 里连续写两个库

如果主库成功、ES 失败，店铺详情有新评价，搜索可能长期停在旧分数。若反过来写，ES 成功、主库失败，页面会出现一条没有事实依据的评分。两次独立写入之间有失败窗口，这就是 **dual-write problem**。

CDC 把同步的起点放到已提交的数据上。它保留了短暂的不一致，需要配合以下恢复措施。只说「最终一致」还没有解释系统如何最终追上。

| 发生了什么 | 怎么处理 | 该监控什么 |
|---|---|---|
| 第一次建立搜索索引 | 对齐初始快照与变更起点，导入存量，再追上增量，核对后切换 | 文档覆盖率、追赶进度 |
| 同一消息送两次 | 用商户 ID 幂等写入完整摘要，重复收到 408 就写 408，别再加一次 3 | 重放次数、异常计数 |
| 版本 9 先到，版本 8 后到 | 用覆盖全部搜索字段的单调版本，在目标端原子拒绝旧版，或按店保序并正确处理重放 | 拒绝的旧事件、索引与主库差异 |
| 消费者暂停或 ES 不可用 | 成功写入后再推进消费进度。恢复后重放，严重缺失时从主库重建 | 消费积压、最老未处理事件年龄、搜索可见延迟 |
| 店铺删除或关闭 | 传播删除或下架状态，防止旧更新把它重新带回来 | 抽样查已下架店是否仍可见 |

**容易说错的地方**　用于同步的版本要能反映改店名、迁址和评分等所有相关变化。只用评价条数，无法判断哪一个店名更新。队列也没有自动解决重复和乱序。

### 这里又出现了事件流，和之前不把打分放进队列冲突吗

| 问题 | 当前决定 | 理由 |
|---|---|---|
| 一条新评价怎样计入主库汇总 | 同步、本地事务 | 写量低，要一起成功 |
| 主库变化怎样传播给独立搜索索引 | 选择 ES 后才需要异步同步 | 两个系统独立故障，允许搜索稍旧，变更需要能重放 |

第一个问题关心**什么时候事实成立**，第二个问题关心**副本什么时候追上**。

## 4　读压力上来，先找是哪一种慢

你已经知道这道题读多写少。接下来问得更具体一些，「是同一家店被反复看，还是每个人都在搜不同的位置？」

| 症状 | 优先检查 | 能尝试什么 | 代价 |
|---|---|---|---|
| 一条搜店请求就慢 | 扫描行数、候选数、排序耗时 | 调整空间和文本索引、缩小候选、限制字段和分页 | 索引占空间，更新更贵 |
| 单条快，很多人同时看不同店就慢 | 数据库 CPU、I/O、连接池等待 | 加 **read replica** 分担适合的读 | 有复制延迟 |
| 大量人反复看同一家店 | 热门 ID 占比、缓存命中率 | 按 `business_id` 缓存详情，更新后失效，TTL 兜底 | 失效与短暂旧值 |
| 同一家店的缓存刚过期就被打爆 | 同一键同时回源数 | 合并并发回源请求 **request coalescing** | 多个请求可能一起等一次回源 |
| 搜索请求差异大、难缓存、拖慢主库 | 热门地区 p95、慢查询、搜索占用资源 | 评估独立搜索集群 | 维护 CDC、重建和监控 |
| 单库长期装不下或持续写压力无法承担 | 数据增速、写入上限、恢复时间 | 评估 **sharding** 分片 | 跨分片查询与唯一约束更复杂 |

**四个词分清楚**　索引让一次查找少走路。缓存让相同问题少问几遍。副本让更多机器一起接待读者。分片把一份数据分给多台机器各管一部分。

### 为什么不把经纬度取整就直接复用别人的搜索结果

你和朋友相距 100 米。某家店离你 1,950 米，离朋友 2,050 米。两个人可能在同一网格，答案仍不一样。

可以缓存一个覆盖整格查询需求的候选集合，确保保留足够的边缘范围，再按各自真实坐标计算距离、过滤和排序。缓存键还应区分影响候选的查询词、类别、半径等条件。对刚起步的设计，优先缓存商户详情常常更好解释。

## 5　什么时候明确升级

先拿代表性请求做压测，分别看市中心和郊区、常见词和罕见词、冷缓存和热缓存。看第一页 p95、扫描与返回行数的比例、数据库负载和写入延迟。别只测一条容易的查询。

```mermaid
flowchart TD
    A["关系库加合适索引"] --> B{"峰值压测和搜索质量都达标吗"}
    B -->|"是"| C["保留简单设计并持续监控"]
    B -->|"否"| D{"主要问题在哪里"}
    D -->|"详情反复读"| E["缓存或只读副本"]
    D -->|"搜索扫描过多"| F["改查询与索引"]
    D -->|"需要独立扩容或复杂相关性"| G["评估 Elasticsearch 与 CDC"]
    E --> H["重测延迟和新鲜度"]
    F --> H
    G --> H
```

如果 ES 暂时不可用，可以优先保留按 ID 的详情和写评价，用有时效标识的缓存，或在容量允许时限量回退到简化搜索。不能把所有搜索瞬间倒回主库，连写入也一起拖垮。

> I’d start with Postgres and measure peak search latency. If search needs independent scaling or more sophisticated relevance tuning, I’d add Elasticsearch as a rebuildable read model and keep transactional writes in Postgres.

[下一篇 · 把「离我近」换成「在这个街区里」](05-places.md)
