# 02 Multipart Upload：大文件如何断点续传？

## 1. 99% 时断网，为什么特别痛苦？

你搬家，有 100 个箱子。搬到第 99 个时，卡车坏了。如果仓库要求所有箱子同时送到才记账，你可能得把前面的箱子全部重新运输。如果每个箱子都有编号，仓库会记得哪些已经收到，只需要补剩下的箱子。

一个 5 GB 视频，上行 100 Mbps，理想上传 400 秒（约 6 分 40 秒）。在 99% 失败，普通单次 PUT 如果无法恢复，需要重新发送整个文件。Multipart Upload 将失败成本限制在未成功的部分。

## 2. Chunk、Part、Upload Session 是什么？

| 名词 | 大白话 |
|---|---|
| Chunk / Part | 一个编号箱子 |
| Upload ID | 整次搬家订单的编号 |
| Part Number | 箱子编号，不是到达顺序 |
| Checksum | 核对箱子内容是否损坏的指纹 |
| ETag | 存储服务返回的对象或分片标识，不能一概当成内容 MD5 |
| Complete Multipart Upload | 仓库按编号组装所有箱子 |
| Abort | 取消搬家、清理临时箱子 |

```mermaid
flowchart LR
    F[File: 100 MB] --> P1[Part 1: 25 MB]
    F --> P2[Part 2: 25 MB]
    F --> P3[Part 3: 25 MB]
    F --> P4[Part 4: 25 MB]
    P1 --> S[Upload Session]
    P2 --> S
    P3 --> S
    P4 --> S
    S -->|Complete ordered parts| O[(Single final object)]
```

上传分片不是将成品永久切成很多对象。对于 S3 multipart，Complete 成功后，用户按一个对象访问成品。视频播放分段 HLS 是另一种设计（见第 04 章）。

## 3. S3 风格 Multipart 完整流程

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as DB
    participant S as Object Storage
    C->>A: Initialize upload
    A->>D: Store file record
    A->>S: CreateMultipartUpload
    S-->>A: Upload ID
    A->>D: Save session ID
    A-->>C: file ID and upload session
    C->>A: Request signed URLs for parts 1 to 3
    A-->>C: Scoped part URLs
    par Part 1
        C->>S: UploadPart 1
        S-->>C: ETag 1
    and Part 2
        C->>S: UploadPart 2
        S-->>C: ETag 2
    and Part 3
        C->>S: UploadPart 3
        S-->>C: ETag 3
    end
    C->>A: Complete with part numbers and ETags
    A->>S: CompleteMultipartUpload
    S-->>A: Result
    A-->>C: Uploaded or checking status
    S-->>D: Completion handled through event consumer
```

最后一个箭头是逻辑简写，真实路径为 Storage → Event Notification → Queue → Consumer → DB（见第 03 章）。服务端发起 Complete 方便统一校验和授权；另一种方案可以给客户端相应的受限能力直接完成操作，但也需要后端验证结果。

S3 典型 part 大小下限为 5 MiB（最后一片可更小），且分片总数、对象总大小受服务限制。不要将不同厂商的最小块大小背成通用规则。GCS resumable 和 Azure block blob 的机制稍有不同。

## 4. 具体例子：一个 100 MB 文件

假设切成 10 个 10 MB part（为方便心算按十进制），并发上传 3 个。

| Part | 状态 |
|---|---|
| 1–5 | SUCCESS |
| 6 | FAILED |
| 7–8 | SUCCESS |
| 9–10 | NOT STARTED |

网络恢复后，不能简单从第 6 个开始全部重传，因为 7、8 已经成功。应该从存储服务查询已成功的 parts（例如 S3 ListParts），再算出缺少 6、9、10。

```mermaid
flowchart TD
    R[Resume upload] --> L[Load upload ID and query remote parts]
    L --> V{Session valid and same file?}
    V -->|No| N[Create new session or ask user to reselect]
    V -->|Yes| M[Find missing or invalid parts]
    M --> U[Retry only missing parts]
    U --> C[Complete with ordered part list]
    C --> H[Verify final object and status]
```

本地记录（例如浏览器本地保存的 session ID）能帮助恢复，但不能当权威。请求可能已到存储服务，响应却丢了。网络超时是结果未知，不是确定失败。

工程拓展：页面重启后还要能够访问原始文件，可能需要用户重新选择。校验文件大小、修改时间或内容指纹，不能把另一份文件的后半部分拼到旧文件上。会话 ID 与签名 URL 要按敏感信息管理，不应公开；有权限的 API 才能续签。

## 5. Chunk Size 怎么选？

箱子太大：一个箱子损坏，损失大；箱子太小：每个箱子都要贴标签、扫描，手续太多。

| 5 GB 文件（十进制） | 10 MB/part | 50 MB/part |
|---|---:|---:|
| Part 数量 | 500 | 100 |
| 100 Mbps 下单片理想上传时间 | 0.8 秒 | 4 秒 |
| 单片失败重传量上限 | 10 MB | 50 MB |

Part size = max(业务合理块大小, 满足厂商分片上限的最小大小)，还要满足厂商约束。网络差的移动端可能选择较小分片；稳定高速网络可选择较大分片减少请求开销。

**Chunk Size 是重试成本与请求成本的平衡。**

## 6. 并行传输为什么可能更快？

如果一条连接被限制 10 Mbps，而总上行 100 Mbps，4 条连接可能达到约 40 Mbps；如果唯一瓶颈是家中 100 Mbps 上行，一条连接已经跑满，则 4 条连接也不会凭空变成 400 Mbps。

并行度过大还会占内存、连接、增加失败率。先试适度并发（如 3–5，仅为教学起点），用监控调整。

```python
# 教学伪代码：限制并发、按缺失分片上传
async def resume(session, file):
    confirmed = await list_uploaded_parts(session)
    missing = required_parts(file) - confirmed.keys()
    semaphore = asyncio.Semaphore(4)

    async def upload(part_no):
        async with semaphore:
            url = await request_fresh_part_url(session, part_no)
            data = read_part(file, part_no)
            etag = await retry_with_backoff(lambda: put_part(url, data))
            return part_no, etag

    results = await asyncio.gather(*(upload(n) for n in missing))
    # 真实实现还需错误处理、逐批调度、校验 ETag、再次对账
    confirmed.update(dict(results))
    await complete(session, sorted(confirmed.items()))
```

不要在 part URL 过期后无限重试旧 URL；让 API 再检查用户、会话和状态后签发新的 URL。断点续传是 session 的寿命问题，单个 URL 的寿命是授权问题。

## 7. 进度条怎么算？

已确认上传的字节数 ÷ 总字节数 × 100%。

三个分片大小为 10 MB、10 MB、2 MB，前两个完成：20/22 ≈ 91%，不是 2/3 = 67%。若所有块等大才可以按块数算。UI 也可以显示尚未确认的传输进度，但应区分客户端已发送与服务端已确认。

```mermaid
stateDiagram-v2
    [*] --> Uploading
    Uploading --> Paused: network lost
    Paused --> Uploading: resume
    Uploading --> Finalizing: all parts confirmed
    Finalizing --> Verifying: storage completed
    Verifying --> Available: validation passed
    Uploading --> Aborted: cancel or expire
    Verifying --> Rejected: validation failed
```

100% bytes transferred 不等于 Complete 成功，更不等于安全审核结束。UI 可以显示 Uploading 100% → Finalizing → Processing → Ready。

## 8. 为什么需要清理未完成上传？

仓库收到了 99 个箱子，最后一个永远没送来，仓库还是被占用了。未完成 parts 通常会产生存储成本。

使用 lifecycle / abort incomplete multipart 策略及后台清理会话。1–2 天只是示例，要根据最长合理上传时间选择。清理任务要检查状态和会话期限，防止误删正在进行的上传。不同厂商生命周期能力不同，必要时应用负责清理。

Complete 响应丢失：先检查预期 key、版本、大小、校验和，确认对象已完成，再恢复 DB 状态，而不是盲目创建另一个上传。

## 9. 面试 30 秒模板

> For large files, I'll use multipart or resumable uploads. The client retains the upload session ID, tracks confirmed parts, and retries only missing parts after a failure. Once all parts are uploaded, we finalize the object and verify completion. I'll also bound parallelism and clean up abandoned sessions.

**本章心法：大任务切小块，失败少重做；本地进度可丢，服务端事实可查；满格进度不代表业务完成。**
