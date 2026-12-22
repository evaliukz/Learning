# 下载、CDN 与共享的设计

## 1. 下载也不要绕服务器

```mermaid
flowchart TD
 A[Client asks for a file] --> B[File Service checks permissions]
 B -->|Signed GET URL| A
 A -->|Direct GET| S[("Object Storage")]
```

与上传一样，若先让业务服务器从 S3 取出 50GB 再发给客户端，业务服务器会成为搬运工。直接 GET 从存储取数据，服务端只负责认证和签名。

## 2. CDN：把热门货物放在附近

西雅图的人买东西，如果每次都从纽约仓库发货比较慢。如果附近有分仓，重复购买就更快。CDN（Content Delivery Network）就是这样的边缘缓存网络。

```mermaid
sequenceDiagram
 participant U as User
 participant F as File Service
 participant E as CDN Edge
 participant S as Private Object Storage
 U->>F: Request download URL
 F->>F: Check ACL and current version
 F-->>U: Signed CDN URL
 U->>E: GET file with signed URL
 E->>E: Validate signature and policy
 alt Cache hit
 E-->>U: Cached bytes
 else Cache miss
 E->>S: Fetch authorized origin object
 S-->>E: File bytes
 E-->>U: File bytes
 end
```

重点：
- CDN 与 S3 都可以作为下载数据面；CDN signed URL 和 S3 presigned URL 不是同一套签名。
- Private origin：仅允许 CDN 的受信任身份访问来源，避免用户绕过 CDN 的访问控制。
- 缓存按 immutable objectKey/version 识别内容，不让不同版本混成一个对象。每次 CDN 请求仍需验证授权策略，缓存命中不应绕过签名。
- TTL（缓存时间）与 signed URL 的 TTL（授权时间）是两件事。
- 更新时换 versioned key；删除可用 invalidation，但 purge 不是即时撤销凭证的保证。
- 个人私密文件下载一次就结束，cache hit rate 可能很低；不要承诺 CDN 一定省钱或所有请求都更快。
- 大文件支持 HTTP Range：`Range: bytes=5000000-9999999`。返回 206 Partial Content，断线后从未获取的字节开始，需校验版本/ETag 避免拼错。

**数感：** 300 TB/day 下载、假设 CDN byte hit rate 80%，约 60 TB/day 回源，仍有 300 TB/day 从 CDN/下载端流向用户。缓存减少源站负载，不是让用户不用收文件。

## 3. 分享不是复制文件

你把宝宝照片分享给 David，并不意味着复制一份物理 5 MB 文件。只需加一条「David 有权限看照片 f1」的关系。

### A. FileMetadata 里放 sharelist

```json
{"fileId":"f1","owner":"Eva","sharelist":["David","Alice"]}
```

查「谁可以看 f1」很方便。但是 David 打开首页问「谁分享了文件给我」，就得扫描所有文件，像翻完整本户口簿找自己的名字。文件越多越慢；热门文件的数组也会无限长和产生写冲突。

### B. 增加反向缓存

```mermaid
flowchart LR
 M["File record: f1 -> David, Alice"] --- C["Reverse cache: David -> f1, f2"]
 W[Share mutation] --> M
 W --> C
```

读取很快，但要同步更新两处。DB 更新成功、cache 更新失败可能导致不一致，缓存也不该作为敏感授权的唯一真相。若同 DB 维护两份映射，可用事务保持一致，但更复杂。

### C. 共享关系单独建表（推荐起点）

| userId（partition key） | fileId（sort key） | role |
|---|---|---|
| David | f1 | viewer |
| David | f2 | viewer |
| Alice | f1 | viewer |

```mermaid
erDiagram
 USER ||--o{ FILE_METADATA : owns
 USER ||--o{ SHARED_FILES : receives
 FILE_METADATA ||--o{ SHARED_FILES : grants
 USER {
 string userId PK
 }
 FILE_METADATA {
 string fileId PK
 string ownerId
 string objectKey
 string status
 }
 SHARED_FILES {
 string userId PK
 string fileId PK
 string role
 }
```

两列组成 composite key；一人一文件的一条授权关系。

- Q1：Eva 自己的文件？ownerId 索引。
- Q2：David 收到哪些共享？按 userId 查询 SharedFiles，然后批量查 metadata（batch get），分页。
- Q3：David 能不能下载 f1？owner 匹配或查询 (David,f1) 权限记录。
- Q4：f1 更新时谁需要通知？增加 fileId 反向索引或按文件订阅的映射。不要扫描所有用户。
- Q5：撤销分享？删除关系并产生变更事件，后续不得签发新 URL。

关系表是单一权威（source of truth）；索引负责其他查询方向。极端热门文件可分片、分页、分批异步 fan-out。SQL join 或 NoSQL 批量 lookup 都行。

**面试模板：**

> I'd model sharing as a many-to-many relationship with a composite key of recipient ID and file ID. This supports listing shared files efficiently and checking authorization without duplicating the actual contents. A reverse index on file ID helps us fan out change notifications.

**心法：数据模型不要只问怎么写进去，要问用户会怎么查出来。**
