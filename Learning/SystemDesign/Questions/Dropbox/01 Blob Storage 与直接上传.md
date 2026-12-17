# Blob Storage 与直接上传（Direct Upload）

## 1. 先分清文件和 Metadata

文件（Blob）就是实际字节，例如 5 MB 的照片。Metadata 是描述照片的登记资料，例如文件名、大小、owner、MIME type、对象位置和状态，可能只占几百字节到几 KB。

像搬家：箱子放仓库，Excel 清单写箱号、重量、主人。不会把整个沙发塞到清单里。

| Entity | 职责 |
|---|---|
| User | 用户身份 |
| File | 原始 bytes，存 Object Storage |
| FileMetadata | 文件身份、状态、位置、所有者 |
| SharedFiles | 用户共享权限 |
| UploadSession / Part | 大文件上传状态（进阶） |

DynamoDB 或 PostgreSQL 都能实现此模型。按 fileId 查文件、按 owner 查列表、按 recipient 查共享。选择数据库取决于访问模式、事务、规模与运维需求，而不是盲选 NoSQL。

```mermaid
flowchart LR
 U["User"] --> M["Metadata DB: id, name, size, owner"]
 M -->|objectKey| S[("Private Blob Storage: bytes")]
```

## 2. 三步演化：从能用到好用

### 方案 A：文件存在 File Service 本地磁盘

```mermaid
flowchart LR
 C[Client] --> G[Gateway / LB] --> A[File Service]
 A --> D[("Local Disk: file")]
 A --> M[("Metadata DB")]
```

缺点：磁盘会满、机器坏了文件不可达、多台服务器之间还得找文件、扩容困难。适合非常小的原型，不适合大规模服务。

### 方案 B：文件放 S3，但先经过应用服务器

```mermaid
flowchart LR
 C[Client] -->|50 GB| G[Gateway / LB] --> A[File Service]
 A -->|50 GB| S[("Object Storage")]
 A --> M[("Metadata DB")]
```

解决持久存储和独立扩容，但 File Service 仍然是文件搬运工。即使 streaming、不把整个文件放内存，它也同时消耗进出带宽、连接、CPU、网关资源；50GB 并不是网络上只走一次。两段可流水重叠，不能简单断言耗时恰好翻倍。

### 方案 C：File Service 只发临时钥匙（Presigned URL）

```mermaid
sequenceDiagram
 participant C as Client
 participant A as File Service
 participant M as Metadata DB
 participant S as Object Storage
 C->>A: POST /files/uploads (metadata)
 A->>A: Authenticate and authorize
 A->>M: Create uploading record
 A-->>C: Short-lived signed PUT URL
 C->>S: PUT actual bytes directly
 S-->>C: Upload accepted
 S-->>A: Object-created event (async)
 A->>S: Verify object and expected metadata
 A->>M: Conditional update to uploaded
```

大白话：酒店前台给你短期有效的储物柜钥匙，你自己把箱子放进仓库。前台不需要搬箱子。

- Control Plane（控制面）：验证身份、授权、生成临时 URL、管理状态。
- Data Plane（数据面）：实际的大文件直接在客户端和 Blob Storage / CDN 之间传输。
- 签名 URL 绑定操作、资源和有效期，可绑定某些请求头；服务端使用受限凭证签名，普通 S3 URL 的签名可本地生成，不需要为签名本身请求 S3。
- URL 不是把用户名密码给客户端，也不是给整个 bucket 的权限。Bucket 保持 private。
- 单次 PUT 的通知和 multipart 完成事件不同，不能把成功上传一个 part 当成整个文件上传完成。

**数字直觉：** 100 TB/day 的文件如果都经过服务端，服务端要接收约 100 TB 再向存储发送约 100 TB。直传之后主要处理小请求；它并未消灭客户端必须传的 100 TB，而是把重量交给专门的基础设施。

## 3. API：先画粗框，再逐步精化

| 操作 | 初始接口 | 最终可用接口示意 |
|---|---|---|
| 上传 | POST /files | POST /files/uploads |
| 下载 | GET /files/{fileId} | GET /files/{fileId}/download-url |
| 分享 | POST /files/{fileId}/share | PUT /files/{fileId}/shares/{recipientId} |
| 同步 | GET /files/changes?since=timestamp | GET /files/changes?cursor=... |
| 我的文件 | GET /files | GET /files?cursor=... |
| 共享给我 | GET /shared-files | GET /shared-files?cursor=... |

认证从经过验证的 session / JWT 获取 callerId，不信任客户端请求体自称的 userId。recipientId 是被分享对象，不是调用人身份。

Metadata 示例：

```json
{
  "fileId": "f-uuid",
  "ownerId": "u-123",
  "name": "Thomas.jpg",
  "sizeBytes": 5000000,
  "mimeType": "image/jpeg",
  "objectKey": "objects/random-id",
  "status": "uploading",
  "version": 1
}
```

DB 存 objectKey，不保存即将过期的签名 URL。文件名可重复也可改名，fileId 才是记录身份。

## 4. Blob 与 DB 的一致性

这里没有天然的跨 S3 + DB ACID transaction。上传前先写 pending metadata，上传成功且验证后才发布可见状态。

```mermaid
stateDiagram-v2
 [*] --> uploading
 uploading --> verifying: Object ready
 verifying --> uploaded: Verify success and commit
 verifying --> failed: Invalid object
 uploading --> expired: Session timeout
 failed --> [*]
 expired --> [*]
 uploaded --> [*]
```

| 故障 | 做法 |
|---|---|
| DB 已写但客户端离线 | 保持 uploading；过期清理 |
| 对象已写但通知丢失 | 定时 reconciliation 找到并验证后提交 |
| 事件重复或乱序 | 按 objectKey/session/version 幂等条件更新 |
| 错误大小/对象位置 | 对照服务端预期，拒绝发布 |
| 上传接口超时重试 | Idempotency key，避免两个会话 |
| 未完成对象 | 不允许普通下载；过期清理 |

不要在事务里卡着数据库锁等待大文件网络传输。分阶段状态机 + 重试 + 补偿才是这类题的通用做法。

> I'd separate metadata from file contents. The application service becomes a control plane, while clients transfer bytes directly to object storage through scoped, short-lived presigned URLs. I would only make the file visible after verifying that the object has been successfully persisted.

**心法：大文件不过业务服务器，小单据走 API，大箱子直接进仓库。**
