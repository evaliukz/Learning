# 核心 Deep Dive：Multipart Upload、进度与断点续传

这是整道题最值得花时间的章节。面试时不要只是说一句「chunking 就可以了」，要能讲清楚切在哪里、怎么知道成功、掉线怎么继续、最后由谁组装。

## 1. 为什么 50GB 不能一口气传？

想象你搬 50 箱东西。已经运了 49 箱，车坏了；你不应该把已经到达仓库的 49 箱又搬一遍。

50GB 在 100 Mbps 上行的理想时间是 67 分钟。网络中断、客户端关掉、请求大小限制、proxy timeout 都可能使单次请求不可行。单次上传可以有字节进度，但失败后若无可续传协议，往往必须从头来；chunking 尤其方便做已确认进度、并行和恢复。

## 2. Chunking：客户端先切，而不是服务器切

```mermaid
flowchart LR
 F["Client: 40 MB file"] --> C1["Part 1: 10 MB"]
 F --> C2["Part 2: 10 MB"]
 F --> C3["Part 3: 10 MB"]
 F --> C4["Part 4: 10 MB"]
 C1 --> S[("Object Storage")]
 C2 --> S
 C3 --> S
 C4 --> S
 S --> O["Complete -> One 40 MB object"]
```

如果等 50GB 都到了 File Service，再切成小块，就没解决客户端第一次上传的风险和服务端数据面负载。

### 每块多大？

小块更易重试，但请求多、ETag 多；大块请求少，但失败重传更多。

| 文件 50 GB（十进制） | 每 part 大小 | 近似 parts |
|---|---:|---:|
| 50,000 MB | 5 MB | 10,000 |
| 50,000 MB | 10 MB | 5,000 |
| 50,000 MB | 16 MiB | 2,981 |
| 50,000 MB | 64 MiB | 746 |

S3 multipart 常见协议约束为非最后 part 至少 5 MiB、最多 10,000 parts；最后 part 可以更小。5 MB 不等于 5 MiB，因此不能把第一行直接作为该协议配置。这里选择 16 MiB 起步，大文件按约束增大 part；小文件直接 PUT。实际服务的精确限制在工程实现时以所选存储接口为准。

进度根据**确认成功的 bytes / 总 bytes**，而不是简单 parts 数：最后一个 part 可能短。实时 UI 可额外展示正在传输的 bytes，但要区分 confirmed progress。

### 并行会更快吗？

若上行 100 Mbps，一个连接只能利用 20 Mbps，4 个并行连接可能接近 80 Mbps。但如果一个连接已经占满 100 Mbps，增加连接不会凭空变出带宽，还可能造成拥堵、CPU 和内存压力。用 bounded concurrency（如 4）配合动态调整。

## 3. 四个容易混的 ID

| 名称 | 指代 | 类比 |
|---|---|---|
| fileId | 业务文件记录 | 仓库订单编号 |
| fingerprint | 文件内容的 SHA-256 等摘要 | 整箱货物的内容指纹 |
| uploadId | 一次 multipart session 的存储身份 | 这次分批搬运的批次号 |
| partNumber | 这一批次里的顺序位置 | 第几箱 |
| ETag | 存储返回的 part 验证标识 | 仓库收货凭证 |
| chunkHash | 分块内容摘要 | 每个箱子内容指纹 |
| objectKey | 存储对象位置 | 仓库货架编号 |

Fingerprint 识别 bytes，UUID 识别逻辑文件。两个用户上传同样照片可以同 fingerprint、不同 fileId、不同权限。文件名不可靠，同名内容可不同，改名也不代表内容变了。

ETag 不应无条件视为 MD5 或加密校验和；尤其 multipart 完成后的 object ETag 不等于完整文件的 MD5。内容完整性使用明确的 checksum（如支持的 SHA-256 或 CRC），以及文件长度校验。计算 50GB hash 本身也要成本，用流式读取，不把整文件载入内存。

## 4. 一次完整 multipart 的六步

```mermaid
sequenceDiagram
 participant C as Client
 participant F as File Service
 participant D as Metadata DB
 participant S as Object Storage
 C->>C: Split file and calculate fingerprints
 C->>F: Find or create upload session
 F->>S: CreateMultipartUpload
 S-->>F: uploadId
 F->>D: Persist expected size, key, session
 F-->>C: uploadId and signed part URLs (batch)
 loop Each missing part
 C->>S: UploadPart (signed URL + partNumber)
 S-->>C: ETag
 C->>F: PATCH progress with partNumber and ETag
 end
 F->>S: ListParts (paginate if needed)
 S-->>F: Actual uploaded parts and ETags
 F->>D: Update verified parts
 C->>F: Complete upload
 F->>S: CompleteMultipartUpload (ordered parts)
 S-->>F: Object assembled
 F->>S: Verify final size/checksum
 F->>D: Commit uploaded state and change event
 F-->>C: File available
```

1. 本地读取、计算指纹，查询该用户是否有匹配的未完成会话（同时绑定目标 logical file、预期长度和约定的 part layout）。
2. 新会话服务端调用 CreateMultipartUpload，得到 uploadId；安全记录 uploadId、objectKey、ownerId、预期大小和状态。
3. 服务端只为此会话及指定 partNumber 签发 UploadPart URL；每块一个请求，可分批签发、快过期时重新签名。
4. 客户端直接上传到存储，拿到 ETag，报告进度。
5. File Service 通过 ListParts 查询存储确认的信息，比较 partNumber、ETag、size/checksum（适用时）；最终提交前必须核对全部预期 parts。
6. 后端调用 CompleteMultipartUpload，按顺序提供 partNumber 和 ETag。确认完整对象后才事务性提交 DB 的可见状态，必要时同时写 outbox。通知重复可幂等处理。

## 5. 为什么不能只信任客户端 PATCH？

仓库前台收到你电话说全部箱子都到了，但实际上仓库里只有一半。前台不能直接把订单标记「全部送达」。

| 方案 | 好处 | 缺点 |
|---|---|---|
| Client PATCH 状态 | UI 快、简单 | 客户端可能说谎、崩溃、漏报 |
| 服务器每块都 ListParts | 权威 | 很多存储查询，可能放大 QPS |
| 客户端报告 + 批量服务端核验 | 低延迟反馈且可靠 | 需要区分 reported/verified |

记住：**Trust but verify**。客户端进度是观察信息，不是真相；存储服务返回的信息才是 part 上传是否存在的权威证据。S3 multipart 的对象创建事件只在最终对象组装完成产生，不能用它来逐块确认。普通独立对象 PUT 则可各自产生对象事件。

推荐进度表（小文件可先嵌入 metadata，数千 parts 单独放表，避免超大记录和并发更新整条 document）：

| uploadId | partNumber | expectedSize | reportedETag | verifiedETag | state |
|---|---:|---:|---|---|---|
| up1 | 1 | 16 MiB | tag1 | tag1 | verified |
| up1 | 2 | 16 MiB | tag2 | null | reported |
| up1 | 3 | 16 MiB | null | null | pending |

分区键 uploadId + 排序键 partNumber；大量并发上传时避免热行和每个 byte 都 PATCH，批量上报。

## 6. 断点续传（Resume）

假设有 4 块，每块 10 MB；1 和 2 已确认，3 传到一半断网，4 还没开始。

```mermaid
flowchart TD
 A[Reconnect] --> B[Find matching owner and upload session]
 B --> C{Session still valid?}
 C -->|No| D[Start fresh]
 C -->|Yes| E[Reconcile with ListParts]
 E --> F["Part 1, 2 verified"]
 E --> G["Part 3, 4 missing"]
 G --> H[Refresh signed URLs and upload missing parts]
 F --> I[Complete when all verified]
 H --> I
```

续传依据是同一份本地内容、同一个 uploadId 和有效的布局；不是文件名，也不是 UI 上次显示的百分比。若客户端崩溃，本地持久化 session 供重启恢复；浏览器不一定保留文件访问权限，可能需要用户重新选文件并确认 fingerprint。若文件在传输中被修改，使用快照或重启会话，不应把新旧 bytes 混在一起。

假如 part 成功但响应丢了，ListParts 同步后发现已成功，可不重传。如需重传同 partNumber，同一 uploadId 下会替换该 part，所以限制每 part 同时只有一个上传、最后核验 ETag。完成会话的重试如果得到不确定结果，先检查期望 objectKey 及版本/校验和是否已经完成，再决定是否重试。

过期的 multipart sessions 应主动 abort 并结合生命周期规则回收未完成 parts；避免持续存储费用。会话过期与 URL 过期不同：URL 过期可重新签发，uploadId 仍有效才可续传。

## 7. Multipart 与 Delta Sync 不一样

| | Multipart | Delta Sync |
|---|---|---|
| 解决问题 | 一次大文件上传失败后重试 | 已同步文件修改后少传 bytes |
| 切块单位 | 存储协议 part | 内容层 chunk |
| 存储结果 | 完成后一份完整对象 | 可用 manifest + 独立 chunks |
| 下载 | 普通 GET / Range | 需要 manifest 拼接，或物化完整对象 |
| 复用关系 | 同 upload session | 跨版本复用未变化内容 |

不要声称 S3 multipart 自动保存永久可复用 chunks。它最后组装为一个对象。如果要做跨版本 delta sync，需要独立块存储，或者使用服务器端 multipart copy 等专门方案。下一章讲清楚。

## 8. 面试时主动推进

> The most important challenge is large-file upload. I would split the file on the client and use multipart upload with a bounded number of parallel transfers. For each part, the storage service returns an ETag. The client reports progress, but the backend verifies the actual uploaded parts using ListParts before completing the object. If the network drops, we resume only the missing parts using the existing upload session.

追问：Why not rely on S3 notifications for each part?

> Multipart part uploads do not produce an object-created notification. I'd use ListParts for verification, and the completion event for final reconciliation.

追问：What if a client closes the browser?

> I'd persist the upload session and let the client reselect the same file if needed. After validating the fingerprint and reconciling uploaded parts, we can resume from the missing parts.

**心法：先切小，再记账；失败只补缺，全部核验才交货。客户端说的不是完成，仓库确认才算完成。**
