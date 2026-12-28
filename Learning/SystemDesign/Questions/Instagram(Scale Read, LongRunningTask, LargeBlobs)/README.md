# Instagram 最值得记忆的三条主线

| 主线 | Design Flow |
|---|---|
| **Upload 上传** | 鉴权 → 签名 → 直传对象存储 → 异步检查与转码 → READY |
| **Write 发帖** | 保存帖子 → Outbox → Relay → Queue → Worker → 普通作者投递 Inbox，大号保留共享 Timeline |
| **Read 刷首页** | 读取 Inbox → 拉取关注的大号 → Merge + Dedup → Hydration → 权限过滤 → Cursor → CDN 加载媒体 |

# Instagram System Design｜面试前知识点总览

| 核心考点 | 解决什么问题 | 技术方案与关键细节 | 极简心法 | 重要程度 |
|---|---|---|---|---|
| **Fan-out** 内容分发 | 一个人发帖，如何让千万粉丝看到 | Follower Graph + Message Queue + Fan-out Workers，分页获取粉丝，分批投递 postId，失败重试，幂等去重 | 一人发帖，多人收件 | ⭐⭐⭐⭐⭐ |
| **Push / Pull / Hybrid** | 分发工作什么时候做 | 普通作者 Fan-out on Write，明星作者 Fan-out on Read，读取时 K-way Merge + Deduplication | 写时提前做，读时临时做 | ⭐⭐⭐⭐⭐ |
| **Celebrity Problem** 明星热点 | 千万粉丝导致 Write Amplification | 大号维护共享 Author Timeline，Redis 缓存近期帖子，动态调整 Push/Pull 阈值，考虑粉丝活跃率和发帖频率 | 大号存一份，大家来取 | ⭐⭐⭐⭐⭐ |
| **Data Modeling** | 用户、关注关系、帖子如何存储 | Users、Follows、Posts、AuthorTimeline、Feed Inbox。DynamoDB PK + SK + GSI，或 SQL Composite Index | 定义存规则，实例存过程，索引管查找 | ⭐⭐⭐⭐ |
| **Social Graph** 关注关系 | 我关注了谁？谁关注了我？ | Follows 主表 `(followerId, followedId)`，反向 GSI `(followedId, followerId)` | Pull 查关注，Push 查粉丝 | ⭐⭐⭐⭐ |
| **Feed Generation** 首页生成 | 如何快速生成个性化首页 | Redis ZSET，Key = `feed:userId`，Member = `postId`，Score = `publishedAt`，合并多来源候选、排序、去重 | 每人一本有序书单 | ⭐⭐⭐⭐⭐ |
| **Hydration** 补全详情 | 收件箱只有 ID，如何展示完整帖子 | Batch Get + Shared Post Cache，批量补查 DB，按原顺序组装，过滤删除、屏蔽及无权限内容 | 先排编号，再填内容 | ⭐⭐⭐⭐ |
| **Large Blobs** | 大图片、视频如何上传和下载 | Object Storage + Presigned URL + Multipart Upload + Storage Event + Validation + CDN + Range Request | 算、分、签、传、验、发 | ⭐⭐⭐⭐ |
| **Media Processing** | 视频如何适配不同设备和网络 | Async Queue + Workers，Transcoding、Thumbnail、Compression、多分辨率、HLS/DASH、READY 状态 | 上传一次，后台加工，按需取用 | ⭐⭐⭐ |
| **Multi-level Cache** | 如何快速加载全球用户的首页 | Client Cache + CDN + Local Cache + Regional Redis。缓存 Feed IDs、热门作者列表、帖子详情，Cache-aside + TTL | 越靠近用户越快，共享内容重复利用 | ⭐⭐⭐⭐ |
| **Cursor Pagination** | 无限滚动如何避免重复、遗漏 | Cursor = `(publishedAt, postId)`，统一倒序，记录实际返回的最后一条，避免 Offset 漂移 | 记住最后一条，不记第几页 | ⭐⭐⭐⭐ |
| **Scalability** | 海量用户、帖子、关注关系如何扩容 | Sharding by userId / authorId，热点拆分，Read Replica，Batching，Queue，Auto Scaling | 分散存储，合并请求，削峰填谷 | ⭐⭐⭐⭐ |
| **Reliability & Recovery** | 发帖成功但粉丝没有收到怎么办 | Transactional Outbox + Relay + Durable Queue + Retry + DLQ + Idempotency `(recipientId, postId)` + Reconciliation | 怕忘发留记录，怕重复做幂等 | ⭐⭐⭐⭐ |
| **Consistency** | 删除帖子、取消关注后仍然看到旧内容 | Eventual Consistency，Cache Invalidation，Read-time Visibility Check，异步清理 Inbox | 分发可以晚，权限不能错 | ⭐⭐⭐⭐ |
| **Real-time Updates** | 用户在线时如何立即知道有新帖 | WebSocket / SSE + Pub/Sub + Connection Mapping，通知客户端刷新，断线后重新拉取 | 实时通知有更新，持久存储负责补读 | ⭐⭐⭐ |
| **Capacity Estimation** | 如何证明架构能够承受规模 | Feed QPS、Upload Bandwidth、Storage、Fan-out Writes、Cache Memory、CDN Hit Rate、Delivery Lag | 数量乘大小，发帖乘粉丝 | ⭐⭐⭐⭐ |

# 面试最容易被追问的 Trade-off

| 面试官追问 | 立刻想到 |
|---|---|
| 用户关注了 1,000 人怎么办？ | Read Amplification → Push |
| 作者有 1,000 万粉丝怎么办？ | Write Amplification → Pull |
| 两种问题同时存在怎么办？ | Hybrid Fan-out |
| 用户半年没登录，还要给他投递吗？ | Active User Push + Lazy Rebuild |
| Redis 宕机怎么办？ | Replica Failover + DB Rebuild + Rate Limiting |
| Worker 执行到一半宕机怎么办？ | Batch Checkpoint + Retry + Idempotency |
| 发帖成功但分发消息丢了怎么办？ | Transactional Outbox + Relay |
| 两条帖子发布时间完全一样怎么办？ | Composite Cursor `(timestamp, postId)` |
| 明星突然爆红，如何切换策略？ | 策略重叠窗口 + Dedup + Backfill |
| 如何判断 Push 和 Pull 的阈值？ | 发帖频率 × 粉丝数，对比活跃粉丝刷新量及实际读写成本 |

# 极简内功心法
Instagram 可以浓缩成六个字：存、传、分、合、补、翻。

| 字 | 立刻联想到的知识点 |
|---|---|
| **存** | Data Modeling、Social Graph、Index |
| **传** | Large Blobs、Object Storage、CDN |
| **分** | Fan-out、Push / Pull、Queue、Worker |
| **合** | Hybrid、K-way Merge、Dedup |
| **补** | Hydration、Batch Get、Cache |
| **翻** | Cursor Pagination |
