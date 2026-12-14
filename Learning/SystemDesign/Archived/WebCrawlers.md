# Web Crawler System Design

## 1. Problem & Requirements

设计一个大规模 Web Crawler：从一组 **seed URLs**
出发，自动抓取网页、提取文本，并继续发现新的 URL。这里假设文本用于后续
LLM training；模型训练、图片/视频、JavaScript 动态页面和 authentication
不在核心范围内。

**Functional requirements**
1. 从 seed URLs 开始抓取。面试时可以确认种子 URL 是题目提供，还是系统需要自行生成。通常会直接提供；如果没有，可以讨论从常见搜索引擎、新闻网站、社交平台或 Web directory 开始，但应先确认范围，不要过早展开。
2. 提取每个网页的文本并保存。

**Non-functional requirements** 
- **Fault tolerance**：worker 失败不能丢progress。
- **Politeness**：遵守 `robots.txt`，不能压垮目标网站。
- **Efficiency**：假设 5 天内完成。 - **Scalability**：假设约 10B pages。

规模假设：

``` text
10B pages
Average transfer size ≈ 2 MB/page
Deadline = 5 days
```

面试时 BOE calculation 不必一开始就做；当 throughput/scaling decision真正需要数字时再估算。

## 初学者先记住这几个名词

| 名词 | 简单解释 | 例子 |
|---|---|---|
| Seed URL | 爬虫的起点 | 搜索引擎给出的首页 |
| Frontier | 已发现、还没处理的 URL 集合 | 待探索清单；可用一个或多个 Queue 实现 |
| Fetch | 向网站请求网页并取得 HTML | 请求 `https://example.com` |
| Parse / Extract | 从 HTML 提取正文和链接 | 取出标题、文字及页面中的 URL |
| URL dedup | 抓取前识别已经见过的网址 | 不重复下载相同 URL |
| Content dedup | 抓取后识别内容相同的页面 | 不同网址返回同一正文时避免重复处理 |

先把系统看成一条循环流水线：**取一个待抓 URL → 礼貌地获取网页 → 保存原始页面 → 提取正文和新链接 → 去重后把新链接放回 Frontier。**

------------------------------------------------------------------------

## 2. Basic Data Flow

```mermaid
flowchart TD
    A[Take seed URL from Frontier; resolve DNS] --> B[Fetch HTML]
    B --> C[Extract text and linked URLs]
    C --> D[Store text]
    D --> E[Add discovered URLs to Frontier]
    E --> A
```

这道题本质上不是 CRUD system，而是一个 **large-scale asynchronous data-processing pipeline**。

------------------------------------------------------------------------

## 3. Initial High-Level Design

```mermaid
flowchart TD
    A[Seed URLs] --> B[Frontier Queue] --> C[Crawler<br/>DNS + Fetch + Parse]
    C --> D[Blob Storage<br/>Text Data]
    C -->|New URLs| B
```
<img width="1100" height="592" alt="image" src="https://github.com/user-attachments/assets/f849d00d-c232-4cb6-96e8-20967f85b9c2" />

```mermaid
stateDiagram-v2
    [*] --> NotDiscovered
    NotDiscovered --> Frontier: URL discovered
    Frontier --> Crawled: fetched and processed

为什么不直接叫 Queue？

这个区别很重要。Frontier 是逻辑概念，Queue 是实现它的数据结构 / infrastructure。

Frontier
= 当前所有“已经发现、等待进一步探索”的对象

Queue
= 我们管理这些 frontier items 的一种实现方式
```


核心组件：

  **Frontier Queue**   保存 waiting-to-be-crawled URLs
  
  **Crawler**          DNS resolve、fetch HTML、extract text/URLs
  
  **DNS**              domain → IP
  
  **Blob Storage**     大规模、低成本、durable 地保存 HTML/text

初始方案能工作，但 Crawler 承担太多职责；接下来根据 NFR 逐步改进。

------------------------------------------------------------------------

# Possible Deep Dive

## Deep Dive 1:  How can we ensure we are fault tolerant and don't lose progress? → Multi-Stage Pipeline

Crawler 同时做 DNS、fetch、parse、store、extract links。任何一步失败都可能影响整个 URL processing。
尤其 **fetch external website** 最容易失败：server down、timeout、slow response、large page等。

因此把系统拆成 stages：

<img width="1144" height="597" alt="image" src="https://github.com/user-attachments/assets/36d8c656-d29b-4882-b4e4-57be55eb10a1" />

**URL Fetcher（网址抓取阶段）**：从外部网站获取网页 HTML。若请求失败，只需重试这个 URL 的 fetch，不会丢失其他阶段已经完成的进度。把原始 HTML 存到 blob storage，供后续处理。

**Text & URL Extraction（文本和链接提取阶段）**：解析 HTML，提取要保存的正文，并找出页面链接以加入 Frontier。也可以把文本提取和链接提取拆成两个阶段；这里先把它们合并，因为这两项处理通常简单，可以并行完成，而且少一个独立阶段能让基础设计更易理解。

为了跟踪处理状态，需要增加 **Metadata DB（元数据数据库）**。可以用 DynamoDB，也可以用 PostgreSQL/MySQL；它记录 URL 是否抓取、原始 HTML 和提取文本分别存在哪里。不要把整份 HTML 放进 Queue：队列不适合承载大型 payload，也会增加成本。Queue message 只放 Metadata DB 中的 URL ID 或对象引用即可。例如队列只传 `url_id=42`，worker 再用这个 ID 查询 URL 和 HTML 的存储位置。

拆阶段不只提升 fault tolerance，也让需求变更更容易。例如 ML 团队后来要求把图片的 `alt` 文本也加入正文，只需重新处理已保存的原始 HTML，不必再次访问外部网站，避免重复承担网络请求成本。

增加 Metadata DB，例如：

``` text
URL
-----
id
url
htmlS3Link
textS3Link
lastCrawlTime
status
hash
depth
```

Domain metadata：

``` text
Domain
-------
domain
robots
lastCrawlTime
```

### 为什么 Pipeline 很重要？

遇到这类数据处理题，优先考虑将工作拆成较小的 pipeline stages。这样可以把失败限制在单一阶段，只重试失败阶段；也可以按各阶段的 backlog 独立扩容，并针对各自任务优化。

**Failure isolation**：Fetch failed 只 retry Fetch；Parse failed 只retry Parse。
    
**Independent scaling**：Fetcher backlog 就扩 Fetcher；Parsing Queue堆积就扩 Parser。
    
**Reprocessing**：raw HTML 已保存，如果 ML team 修改 text extraction logic，可以重新 parse，而不必重新 crawl Internet。

> **Data-processing system → first think about pipelining.**

### 为什么 HTML 不放 Queue？

错误：Queue Message = URL + 2MB HTML -> Queue 不适合 large payloads。

正确：

```mermaid
flowchart LR
    A[Large HTML] --> B[Blob Storage]
    C[Small URL ID / reference] --> D[Queue]
```

记忆： **Queue carries references; Blob Storage carries large payloads.**

------------------------------------------------------------------------

# Deep Dive 2: What about if we fail to fetch a URL? - Retry, Visibility Timeout & DLQ

## Solution 1: 最差的retry就是failure → in-memory sleep → retry

worker 一挂，timer 就丢了，而且几秒后网站也未必恢复。

### Solution 2: 可用的 Kafka + Manual Exponential Backoff

Kafka 本身没有内建的 retry policy，但可以自行实现：把失败的 URL 写入另一个 topic，由单独的服务读取并按 exponential backoff 重试。可以在消息中记录 `next_fetch_time`；consumer 读到消息后检查时间，若还没到就等到指定时间再抓取。这种方案可行，但需要自己维护更多服务和逻辑，复杂度更高。

### Solution 3: 最好的 SQS + Exponential Backoff 

本设计选择 **SQS**。SQS 的关键机制：

SQS 没有一个开关可以直接启用 exponential backoff，但提供了实现它所需的机制：**visibility timeout**。Consumer 收到消息但没有删除时，消息会暂时不可见；timeout 到期后会重新出现（默认 30 秒，最长可配置到 12 小时）。
要实现指数退避，可以读取 `ApproximateReceiveCount`（消息被接收的近似次数），计算下一次等待时间，再调用 `ChangeMessageVisibility` 更新 visibility timeout。例如用 `delay = min(base_delay × 2^(receive_count - 1), max_delay)`，再加入少量随机 jitter，避免所有失败任务同时重试。这样消息会等到预定时间后才再次可见。

**挑战：**不能无限重试。可以在 Queue 的 redrive policy 中配置 `maxReceiveCount`；达到失败次数上限后，消息会自动移入 dead-letter queue（DLQ，死信队列）。本例假设连续重试 5 次仍失败，就暂时把该站点视为 offline，并让人工或后续流程检查 DLQ。

<img width="1132" height="596" alt="image" src="https://github.com/user-attachments/assets/e24d3b86-1fbe-4ac0-8fb1-009d0dcd0db5" />

### Kafka vs SQS

**Kafka**：message 保留在 log；consumer 成功处理后 commit offset。worker crash 后，未 commit 的 work 可重新处理。

**SQS**：message 在显式 delete 前一直存在；worker crash 后 visibility timeout 到期，message 自动重新出现。

本题偏向 SQS，因为 visibility timeout、retry/backoff primitives、DLQ 和managed scaling 更直接。

> 技术选型没有唯一正确答案；面试重点是解释 trade-off。

### 这道题需要Durable Retry  +  Exponential Backoff  +  DLQ， 每个都是什么意思？

#### Worker Crash

```mermaid
flowchart TD
    A[Crawler receives message] --> B[Message becomes invisible]
    B --> C[Crawler crashes before delete]
    C --> D[Visibility Timeout expires]
    D --> E[Message becomes visible again] --> F[Another worker retries]
```

成功 fetch 并保存 HTML 后才 delete/ack message，因此 crawler crash 不会让 URL 永久丢失。

#### Exponential Backoff

```mermaid
flowchart TD
    A[Retry 1: short delay] --> B[Retry 2: longer delay]
    B --> C[Retry 3: even longer delay] --> D[...]
```
可以根据 receive count 计算下一次 visibility timeout。

#### DLQ

不能无限 retry：

```mermaid
flowchart TD
    A[Failure] --> B[Backoff + Retry]
    B --> C{Max retries reached?}
    C -->|Yes| D[DLQ]
    C -->|No| B
```

例如连续失败 5 次后，把 URL 当作 offline / poison work。

------------------------------------------------------------------------

# Deep Dive 3:  Politeness & robots.txt

Crawler 必须尊重目标网站资源。

``` text
Politeness = robots.txt + crawl delay + per-domain rate limiting
```

示例：

``` text
User-agent: *
Disallow: /private/
Crawl-delay: 10
```

抓取前检查 domain 的 robots rules：

```mermaid
flowchart TD
    A{Allowed by robots.txt?}
    A -->|No| B[ACK + Skip]
    A -->|Yes| C[Check Crawl Delay]
```

`Crawl-delay` 并不是官方 Robots Exclusion Protocol标准的一部分，但本题把尊重它作为 polite crawling policy。

## Crawl Delay + Multiple Crawlers

如果 domain 最近刚被访问：lastCrawlTime + crawlDelay > now

不要让 worker 原地 `sleep()`，而应该：

```mermaid
flowchart LR
    A[ChangeMessageVisibility] --> B[Defer message]
    B --> C[Worker handles another URL]
```

但多个 crawler 可能同时读取 stale `lastCrawlTime`：

```mermaid
flowchart TD
    A[Crawler A] --> C[Same domain]
    B[Crawler B] --> C
```

两者都认为自己可以 crawl。

可以使用 per-domain atomic lock，例如：Redis SET NX + TTL

TTL 对应 crawl delay。拿不到 lock 的 crawler 延迟该 SQS message。

## Per-Domain Rate Limiting + Jitter

假设：1 request / second / domain

多个 crawler 必须共享 global per-domain state，可用 centralized Redis rate limiter，例如 sliding window。

注意这并不意味着整个 crawler 只有 1 request/sec。系统可以同时访问millions of different domains：

```mermaid
flowchart LR
    A[Domain A: 1 req/sec] --> E[Aggregate: thousands req/sec]
    B[Domain B: 1 req/sec] --> E
    C[Domain C: 1 req/sec] --> E
    D[... domains] --> E
```

### Jitter

Jitter = 大家别一起重试，给每个人的等待时间随机加一点点差异。

```mermaid
flowchart TD
    A[10,000 crawlers fail together] --> B[All wait 1 second]
    B --> C[10,000 workers retry simultaneously]
    C --> D[Thundering Herd: server may fail again]
    E[Add jitter: A 0.83s · B 1.12s · C 0.97s · D 1.25s · E 0.91s]
    E --> F[Retries spread over time]
```

Exponential Backoff= 失败越多，等得越久

Jitter= 在等待时间里加入随机性

加入随机 delay：Exponential Backoff + Jitter, 可以避免 synchronized retries。

<img width="1163" height="603" alt="image" src="https://github.com/user-attachments/assets/62887532-faa4-4ac1-b79a-3433a059ce43" />


------------------------------------------------------------------------

# Deep Dive 4: Scaling to 10B Pages in 5 Days

Crawler 是 **I/O intensive** workload，主要瓶颈包括：

``` text
Network bandwidth
DNS
Remote server latency
Rate limiting
Politeness
Retries
```

假设一台 network-optimized machine：200 Gbps

页面平均：2 MB/page

理论上：

``` text
200 Gbps / 8 / 2 MB
≈ 12,500 pages/sec
```

考虑实际 server latency、DNS、rate limiting 等，只假设 30% utilization：

``` text
≈ 3,750 pages/sec/machine
```

单机抓 10B pages：

``` text
10B / 3,750
≈ 30.9 days
```

8 台：

``` text
30.9 / 8
≈ 3.9 days
```

满足 5-day requirement。

真实 production capacity 应通过 load testing 和 metrics
决定；面试估算重点是展示 reasoning，而不是数字绝对准确。

### Parsing Worker Autoscaling

Parser：

```mermaid
flowchart LR
    A[Download HTML from S3] --> B[Extract Text + URLs] --> C[Store Text]
```

可以根据：

``` text
Parsing Queue Depth
```

动态 autoscale。

```mermaid
flowchart TD
    A{Queue depth}
    A -->|Grows| B[Add Workers]
    A -->|Shrinks| C[Remove Workers]
```

可使用 Lambda、ECS/Fargate 等 compute。

> **Queue depth is a natural autoscaling signal for asynchronous
> workers.**

------------------------------------------------------------------------

# 13. DNS --- Hidden Bottleneck

普通 application 中 DNS 很容易被忽略，但 crawler 每秒访问大量不同
domains：

``` text
Thousands of requests/sec
+
Millions of domains
```

DNS lookup 可能需要多次 network round trips，因此可能成为 bottleneck。

优化：

### DNS Cache

```mermaid
flowchart LR
    A[example.com] --> B[Resolve once] --> C[Cache IP] --> D[Reuse]
```

### Multiple DNS Providers

```mermaid
flowchart TD
    A[Crawler] --> B[Round Robin]
    B --> C[DNS1]
    B --> D[DNS2]
    B --> E[DNS3]
```

减少单 provider 的 rate-limit pressure。

Senior 面试里主动指出 DNS bottleneck 是很好的 practical insight。

------------------------------------------------------------------------

# 14. URL-Level Deduplication

多个网页可能发现同一个 URL：

```mermaid
flowchart TD
    A[Page A] --> X[Page X]
    B[Page B] --> X
    C[Page C] --> X
```

在 enqueue 前检查 Metadata DB：

```mermaid
flowchart TD
    A{URL already exists?}
    A -->|Yes| B[Skip]
    A -->|No| C[Enqueue]
```

这叫：

> **URL-Level Deduplication**

它避免重复 fetch 已知 URL。

------------------------------------------------------------------------

# 15. Content-Level Deduplication

URL dedup 仍不够，因为：

``` text
example.com
www.example.com
```

甚至不同 domains 都可能返回完全相同的 content。

因此 fetch HTML 后：

```mermaid
flowchart TD
    A[HTML] --> B[Hash(content)] --> C{Seen this hash?}
    C -->|Yes| D[Skip expensive parsing]
    C -->|No| E[Continue]
```

可以把 `hash` 存 Metadata DB，并建立 index / GSI。

原设计认为 Bloom Filter 虽然可以讨论，但这里 database index 往往更简单
practical。

区别：

  Dedup               Timing         Saves
  ------------------- -------------- --------------------------------
  **URL Dedup**       Before fetch   network fetch
  **Content Dedup**   After fetch    duplicate parsing/storage work

------------------------------------------------------------------------

# 16. Crawler Traps

某些 link structures 会让 crawler 无限深入或循环：

```mermaid
flowchart LR
    A[A] --> B[B] --> C[C] --> D[D]
    D -->|Discover more links| A
```

或者页面不断生成新 links。

解决：

``` text
Maximum Crawl Depth
```

其中 depth 是从 seed 开始的 **link hops**：

```mermaid
flowchart TD
    A[Seed · depth 0] --> B[A · depth 1] --> C[B · depth 2]
```

Metadata DB 保存 `depth`。超过阈值（例如 15--20）就停止该 branch。

注意：

> **Depth = link hops, not URL path segments.**

------------------------------------------------------------------------

# 17. Final Architecture

```mermaid
flowchart TD
    A[Seed / New URLs] --> B[Frontier SQS]
    B --> C[Crawlers<br/>robots · rate limit · DNS · fetch]
    C --> D[S3 Raw HTML]
    C --> E[(Metadata DB<br/>URL / Domain)]
    D --> F[Parsing SQS] --> G[Parsing Worker<br/>content hash · extract text + URLs]
    G --> H[S3 Text]
    G -->|URL Dedup| B
```

Supporting state:

```mermaid
flowchart LR
    R[Redis<br/>per-domain locks · rate limiting · DNS cache]
    Q[SQS<br/>visibility timeout · retry/backoff · DLQ]
    M[(Metadata DB<br/>URL status · Domain/robots · S3 refs · content hash · crawl depth)]
```

------------------------------------------------------------------------

# 18. End-to-End Flow

```mermaid
flowchart TD
    A[URL discovered] --> B[URL-level dedup] --> C[Frontier SQS]
    C --> D[Crawler]
    D --> E[Check robots.txt] --> F[Check crawl delay / per-domain rate limit]
    F --> G[DNS cache / resolution] --> H[Fetch HTML]
    H --> I[Store Raw HTML in S3] --> J[Update Metadata]
    J --> K[ACK Frontier message] --> L[Parsing SQS]
    L --> M[Parser downloads HTML] --> N[Content hash dedup]
    N --> O[Extract Text + URLs]
    O --> P[S3 Text]
    O --> Q[URL Dedup] --> C
```

------------------------------------------------------------------------

# 19. Failure Cheat Sheet

  Failure / Problem                  Solution
  ---------------------------------- --------------------------------------------
  Crawler crashes                    SQS visibility timeout → message reappears
  Temporary fetch failure            Exponential backoff
  Permanent repeated failure         DLQ
  Parser crashes                     Durable Parsing Queue
  Same URL discovered repeatedly     URL-level dedup
  Different URLs have same content   Content hash dedup
  Too many requests to one domain    Per-domain rate limiter / lock
  Workers retry simultaneously       Jitter
  DNS bottleneck                     DNS cache + multiple providers
  Infinite link graph                Maximum crawl depth

------------------------------------------------------------------------

# 20. Additional Deep Dives

### Dynamic Content

JavaScript-rendered content can require a headless browser such as
Puppeteer.

### Large Files

可以先发 HTTP `HEAD`，查看 `Content-Length`，超过阈值（例如 10MB）就
skip。

### Continuous Crawling

如果从 one-time crawl 变成持续更新，可以增加：

```mermaid
flowchart TD
    A[(Metadata DB)] --> B[URL Scheduler] --> C[Frontier]
```

Scheduler 根据 `lastCrawlTime`、popularity 等决定 recrawl time。

### Priority Crawling

可以使用 multiple SQS queues：

```mermaid
flowchart TD
    A[High Priority Queue]
    B[Medium Priority Queue]
    C[Low Priority Queue]
    A --> D[Crawler consumes high-priority work first]
    B --> D
    C --> D
```

Crawler 优先消费 high-priority queue。

------------------------------------------------------------------------

# 21. Senior SDE Interview Strategy

Senior candidate 不应该只停在：

```mermaid
flowchart LR
    A[Queue] --> B[Crawler] --> C[S3]
```

推荐主动推进：

```mermaid
flowchart TD
    A[Requirements] --> B[Simple Data Flow] --> C[High-Level Design]
    C --> D[Fault Tolerance: Pipeline + SQS + Retry + DLQ]
    D --> E[Politeness: robots.txt + per-domain coordination]
    E --> F[Scaling: I/O throughput + horizontal scaling]
    F --> G[Hidden Bottleneck: DNS]
    G --> H[Efficiency: URL + Content Dedup]
    H --> I[Crawler Traps: Max Depth]
```

Senior 的关键不是背具体 AWS API，而是：

> **用 requirements 驱动 architecture，并主动发现
> reliability、scalability 和 performance bottlenecks。**

------------------------------------------------------------------------

# 22. Interview Answer Template

> I'll start with a URL frontier. Crawler workers will resolve DNS and
> fetch pages, store raw HTML in blob storage, and send references to a
> separate parsing stage that extracts text and discovers new URLs.

> Fetching external websites is failure-prone, so I'll decouple fetching
> and parsing with durable queues. This lets each stage retry and scale
> independently.

> SQS is a reasonable choice because visibility timeout allows
> unfinished work to become available again after worker failures, while
> repeated failures can be moved to a DLQ.

> Since crawlers run concurrently, I'll also enforce robots.txt rules
> and global per-domain rate limits, using shared state such as Redis
> for per-domain coordination.

> Finally, I'll horizontally scale the I/O-bound fetchers across many
> domains, cache DNS, deduplicate URLs before fetching, deduplicate
> content by hash after fetching, and autoscale parsers based on queue
> depth.

------------------------------------------------------------------------

# 23. Final Interview Cheat Sheet

  Interviewer asks...                  Think...
  ------------------------------------ -----------------------------------------
  Basic crawl flow?                    Frontier → Fetch → Parse → Discover
  Why pipeline?                        Failure isolation + independent scaling
  Worker crashes?                      Durable Queue + Visibility Timeout
  Website temporarily fails?           Exponential Backoff
  Keeps failing?                       DLQ
  Where store HTML?                    Blob Storage, not Queue
  Respect website?                     robots.txt + crawl delay
  Multiple crawlers hit same domain?   Per-domain coordination
  Retry storm?                         Jitter
  Scale to 10B?                        I/O horizontal scaling + BOE
  Parser scaling?                      Queue-depth autoscaling
  Hidden bottleneck?                   DNS
  Same URL?                            URL-level dedup
  Same content, different URLs?        Content hash
  Infinite crawl?                      Maximum depth
  Continuous updates?                  URL Scheduler

------------------------------------------------------------------------

# 24. One-Line Mental Model

```mermaid
flowchart TD
    A[Seed URLs] --> B[Dedup] --> C[Frontier Queue]
    C --> D[Polite + Rate-Limited Fetchers]
    D --> E[Raw HTML Blob Storage] --> F[Parsing Queue]
    F --> G[Parsing Workers] --> H[Text Storage + Newly Discovered URLs]
    H --> B
```

> **Web Crawler 的核心不是"不断发 HTTP requests"，而是一个
> fault-tolerant、polite、horizontally scalable asynchronous
> pipeline：durable queues 管 progress/retry，blob storage
> 存大对象，metadata 管状态，per-domain coordination 保证
> politeness，dedup、DNS cache 和 autoscaling 提高效率。**

## 25. 从零回答的顺序

| 顺序 | 面试时先讲什么 | 为什么 / 下一步 |
|---|---|---|
| 1 | 确认 seed URLs、目标数据和规模 | 明确要抓什么、何时完成 |
| 2 | 画出 Frontier → Fetch → Parse → Store → Discover | 建立最小可行数据流 |
| 3 | 把 Fetch 和 Parse 拆成 stages | 外部网站请求容易失败；各阶段可独立重试、扩容 |
| 4 | 用 Queue + visibility timeout、backoff 和 DLQ | Worker 崩溃可重试，持续失败不无限循环 |
| 5 | 加 robots.txt 和 per-domain rate limit | 遵守网站规则，避免过载目标域名 |
| 6 | 估算网络吞吐，再讨论扩容和 DNS | 根据瓶颈水平扩展，而不是猜机器数量 |
| 7 | 加 URL/content dedup 和 maximum depth | 降低重复工作，限制无限爬取 |

可以用具体页面串讲：Frontier 交给 worker 一个 `url_id`；worker 检查 robots 和域名限速后下载 HTML 并存入 blob storage；Parser 从存储读取 HTML、提取正文与链接；正文和 metadata 持久化，新链接去重后再进入 Frontier。

**回答主线：** `Requirements → Pipeline → Reliability → Politeness → Scale → Dedup / crawl limits`。每一步都说明解决的问题和代价。
