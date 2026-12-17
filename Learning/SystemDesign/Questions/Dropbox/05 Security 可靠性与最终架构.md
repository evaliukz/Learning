# Security、可靠性与最终架构

## 1. 完整设计：画出四条路

```mermaid
flowchart TD
 C["Desktop / mobile client: sync agent, chunking, hash"]
 G["API Gateway / Load Balancer: auth, rate limits, routing"]
 F["Stateless File Service: ACL, state, signed URLs"]
 M[("Metadata DB: Files, Shares, UploadSessions, Parts")]
 S[("Private Object Storage: actual bytes")]
 E["CDN Edge: signed download, cache"]
 N["Event worker: reconcile object events"]
 O[("Durable change log / outbox")]
 P["Push router / PubSub"]
 W["SSE or WebSocket Gateway"]
 C -->|Control requests| G --> F
 F --> M
 C <-->|Direct signed upload / range GET| S
 S -->|Object-created event| N --> F
 F -->|Commit metadata and outbox| O
 O --> P --> W -->|Small change notification| C
 C -->|Signed download| E -->|Cache miss| S
```

图中 commit metadata and outbox 表示同一数据库事务中的写入，之后异步投递；不是声称两个独立数据库可自动原子提交。连接网关可独立于普通 REST 服务扩展。API Gateway 做认证/限流，File Service 仍需资源级授权。

### 逐条 narrate（不要一下子画完所有盒子）

- 上传：客户端向 File Service 申请会话和签名，bytes 直传 S3，核验后提交 metadata。
- 下载：验证授权，签发 S3 或 CDN URL，直接拿文件。
- 分享：在 SharedFiles 写授权关系，用户反向索引展示列表。
- 同步：本地监听触发上传；云端提交写 change log，推送提示其他设备补拉，再下载缺失内容。
- 大文件：Multipart + server verification。
- 进一步降低大量同步成本：可选 manifest + CDC 架构；基础 multipart 不等于跨版本去重。

## 2. Security 三件事 + 一条重要边界

| 关键词 | 大白话 | 方案 |
|---|---|---|
| Authentication | 你是谁 | 登录 token/session |
| Authorization | 你能看哪份文件 | owner 和 ACL / sharing table |
| Encryption in Transit | 运送路上上锁 | TLS/HTTPS |
| Encryption at Rest | 仓库内上锁 | 存储端 SSE / KMS，适当 key policy |
| Least Privilege | 钥匙只开一个该开的柜子 | IAM、指定 method/object/part 的签名 URL |

注意：加密 at rest 不是 end-to-end encryption（E2EE）。服务端持有/可调用解密密钥时，不保证它不能读取文件。E2EE 会影响去重、预览和恢复，需要单独设计。这里的 SSE（Server-Side Encryption）与同步的 SSE（Server-Sent Events）是不同缩写。

### Signed URL（签名链接）怎么工作？

```mermaid
sequenceDiagram
 participant C as Client
 participant F as File Service
 participant E as CDN / Storage
 C->>F: Request download for fileId
 F->>F: Authenticate, check ACL
 F-->>C: Signed URL scoped to object and expiration
 C->>E: Request using URL
 E->>E: Verify signature, expiry and restrictions
 alt Allowed
 E-->>C: File
 else Invalid or expired
 E-->>C: Reject
 end
```

S3 presigned URL 通常通过 AWS SigV4 使用凭证签名；CDN 签名 URL 可由应用持有私钥签名、CDN 用对应公钥验证。不要混用两个安全机制。

URL 是 bearer capability（持有者凭证）。犹如停车场临时取车票，拿到有效票的人可能就能取东西。如果 David 把 URL 发给别人，对方在有效时间内也可能下载。设置短有效期（如下载 5 分钟为设计示例），按用户授权刷新；大文件传输中断或再发 Range 请求可能要重新签名，不能假设每个存储都在传输途中强制截断现有连接。结合 IP 条件（可能限制移动网络用户）、身份绑定的 edge authorization 等视要求加强安全。

**权限撤销：** 不再签发新 URL；此前有效 URL 并不因删除 ACL 立即作废。若要求立即撤销，需要边缘每次授权检查、短 token 结合撤销机制、可撤销访问网关等。不能仅依赖 CDN cache invalidation。

额外 guardrails：随机存储 key、限制上传目标/大小/类型（适用的签名约束与服务端验证）、rate limit、审计敏感操作、租户隔离、避免在日志记录完整签名 URL，清理异常会话。MIME type 可由客户端伪造。

## 3. Durability、Availability、Consistency 区别

- Durability：文件保存后长期不丢。照片一直在仓库。
- Availability：用户现在能否访问服务。仓库开没开门。
- Consistency：用户读到哪个版本。各家看到的清单是否一致。

对象存储使用冗余/多可用区能力并不等于应对误删、恶意删除或区域灾难的备份。按恢复要求提供 version retention、soft delete、跨区域复制、定期备份 metadata、恢复演练；验证权限、manifest 与对象一起恢复。

RPO（Recovery Point Objective）最多能接受丢多久的数据；RTO（Recovery Time Objective）多久要恢复服务。问面试官：需不需要容忍单区域故障？能接受多长的恢复时间？跨区域复制是异步时可能有 lag，故障切换时要防止旧元数据引用未复制对象。

## 4. 常见故障表（Senior 要主动讲）

| 故障 | 现象 | 解决 |
|---|---|---|
| File Service crash | 请求重试 | Stateless replicas、idempotency key |
| DB 暂时不可用 | 无法安全签发 URL/提交 | fail closed for auth；重试及退避 |
| 上传对象完成但 DB 提交失败 | orphan / uploading | reconciliation；条件提交 |
| DB 提交完成但通知失败 | 其他手机不知道 | durable outbox 重试 + change feed |
| 同一事件重复 | 重复同步 | eventId/version 幂等 |
| 用户断网 | part 中断或事件丢失 | resumable upload、cursor catch-up |
| 大规模同时断线重连 | reconnect storm | 随机抖动、指数退避、连接限速 |
| 热门共享文件 | 通知和下载集中 | CDN、分批 fan-out、索引 |
| 恶意上传大量 sessions | orphan parts 和费用激增 | 限额/限流、abort、生命周期 |
| 文件删除 | 旧设备仍看到 | tombstone 和快照补偿 |
| 下载损坏 | 传输或存储异常 | checksum、重试、备份恢复 |

## 5. 扩容与可观察性

File Service 处理 metadata QPS、认证、签名和 reconciliation；无状态水平扩展。
Object Storage 承担 bytes throughput；独立预算入口和出口带宽。
Metadata DB 按查询负载分片/索引（fileId、ownerId、recipientId），热点用户/文件可能需要分页、分散负载。
Push Gateway 关注活跃连接、每连接内存、心跳与重连风暴；event worker 根据 queue lag 扩容。
CDN 关注 byte hit ratio、回源带宽、缓存成本、签名错误率。

指标例子：
- upload completion rate / p95 completion time（按大小分桶），resume success rate。
- part retry rate、unfinished multipart bytes。
- sync lag（commit 到客户端反映），change feed backlog、cursor-too-old rate。
- metadata p99、ACL 拒绝数、对象校验失败、pending metadata age。
- CDN hit ratio、egress cost、签名过期率。

**不要对比不同大小文件的原始上传延迟就得出服务慢；按大小/网络条件归类。**

## 6. 怎么把题迁移到 AI Infra？

你现在研究 AI infra/agent systems，模型 checkpoints、数据集、agent artifacts、trace attachments 也是大文件。可以用相同套路：
- API 返回 jobId / artifact metadata，真正模型文件走对象存储。
- checkpoints 上传中断时续传，大规模下载使用可授权的对象链接或 CDN/区域缓存。
- 推送只通知训练完成或新 artifact ready，客户端按版本拉取内容。
- 不能拿未完成 checkpoint 当作可恢复版本；验证后才发布 pointer。多文件 checkpoint 要核验完整 manifest。

> My main trade-off is separating the lightweight control plane from the high-throughput data plane. I also distinguish authoritative storage state from asynchronous notification state. That allows us to improve performance without compromising file integrity or access control.

**心法：大数据走专用通道，成功状态由权威系统确认，消息可重试，失败可恢复。**
