# 04 Download：CDN、Range Request 与视频播放

## 1. 上传快了，下载怎么优化？

假设你在东京买书，出版社在美国。每一次都从美国寄一本书，时间长且运输费高。如果东京书店提前储存畅销书，顾客可以直接去附近取书。

这个附近书店就是 CDN（Content Delivery Network）的 Edge Server。原始仓库叫 Origin。缓存命中叫 Cache Hit，没货向原仓库取叫 Cache Miss / Origin Fetch。

### 1.1 Direct Download：直接从对象存储读

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as DB
    participant S as Object Storage
    C->>A: GET /files/id/download
    A->>D: Check ownership and available status
    A-->>C: Short-lived signed GET URL
    C->>S: GET object directly
    S-->>C: File bytes
```

适合低频访问、用户专属文件、私有导出结果等。应用服务器不搬运 bytes。注意所有权检查不能仅靠知道 file_id。

### 1.2 CDN Download：就近获取缓存

```mermaid
flowchart LR
    C[Tokyo Client] -->|Request signed access| A[API Server]
    A -->|CDN signed URL| C
    C -->|GET content| E[Nearby CDN Edge]
    E --> H{Cache hit?}
    H -->|Yes| R[Return cached bytes]
    H -->|No| S[(Origin Storage)]
    S -->|Fetch and cache| E
    R --> C
```

CDN 不只是简单的转发服务器，它缓存响应、分散流量，并可根据协议能力优化连接和传输。公共内容通常可用普通 CDN URL，私有内容则需要相应的访问控制。

冷缓存第一次请求仍要回源。CDN 不保证任何请求都在 5 ms 完成；距离、命中率、对象大小和最后一公里网络都会影响实际速度。

## 2. Signed URL：S3 和 CDN 签名有什么不同？

想象演唱会有两个入口。一个是仓库入口（S3），另一个是分店入口（CDN）。仓库发行的票不一定能被分店接受，分店有自己的验票规则。

| 维度 | Storage Presigned URL | CDN Signed URL / Cookie（CloudFront 风格） |
|---|---|---|
| 验证者 | 对象存储服务 | CDN Edge |
| 常见签名机制 | SigV4 / HMAC 等 | 公私钥签名 |
| 授权范围 | 对象请求、方法、期限 | 指定资源或策略范围、期限 |
| 数据路径 | Client → Storage | Client → CDN → Origin（miss 时） |

对于公私钥签名，API 持有私钥签发，CDN 持有受信任公钥验签，无需每次向 API 请求验证。Cookie 适用于同一用户需要访问许多受保护的文件或视频 segments 的场景；具体策略依 CDN 实现。

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API (private key)
    participant E as CDN (public key)
    participant S as Private Origin
    C->>A: Request viewing access
    A->>A: Check entitlement
    A-->>C: Signed URL or cookie
    C->>E: GET with signed access
    E->>E: Verify signature and policy
    alt Cache hit
        E-->>C: Cached bytes
    else Cache miss
        E->>S: Authorized origin fetch
        S-->>E: Object
        E-->>C: Object
    end
```

工程拓展：私有源站需要阻止用户绕过 CDN 直接访问，否则 CDN 验签就没有意义。CDN 缓存键应根据内容变体和访问模型设计；只有在每次访问正确鉴权、内容确实可共享的条件下，才能忽略每用户签名参数以提高命中率。用户私有响应不能因为缓存设置错误而泄漏给别人。

URL 有效期和 Cache TTL 是两件事：前者规定还能不能拿货，后者规定分店缓存多久。已授权下载到用户设备的数据无法靠 URL 过期远程收回。撤销共享还需要短期授权、权限策略、适当的 purge 或版本策略。

## 3. 下载的数字直觉：为什么 CDN 能节省源站带宽？

假设每秒 1000 个用户下载同一张 1 MB 图片，用户侧共需要 1000 MB/s = 1 GB/s = 8 Gbps。

如果 CDN 按字节的命中率达到 95%，忽略额外请求与重复回源，Origin 只需提供约 50 MB/s = 400 Mbps。用户总共仍然下载 1 GB/s；只是 CDN 承担绝大部分。

| Byte Hit Rate | Origin Bandwidth（简化） |
|---|---:|
| 0% | 8 Gbps |
| 90% | 800 Mbps |
| 95% | 400 Mbps |
| 99% | 80 Mbps |

Request Hit Rate 和 Byte Hit Rate 不一样：100 个小图全部命中，1 个 1 GB 视频未命中，按请求计命中率很高，但按字节可能很低。媒体系统尤其应该看 Byte Hit Rate。

如果用户下载速度只有 10 Mbps，一张 10 MB 图片即使就在附近的 CDN，也至少需要约 8 秒传输；低 RTT 不代表高吞吐。

## 4. Range Request：下载到 99% 断网怎么办？

一本 1000 页的书，前 900 页已经到手，没必要再寄整本。你可以请求第 901 页开始的部分。

HTTP Range 允许请求特定字节区间：

```http
GET /movie.mp4 HTTP/1.1
Range: bytes=0-9999999
```

这里的范围包含两端，共 10,000,000 bytes，即十进制 10 MB。服务支持且范围有效时，可以返回：

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-9999999/100000000
Content-Length: 10000000
```

HTTP 200 可能表示服务忽略 Range 并返回整对象，416 表示请求范围不可满足。客户端不能假设每次响应一定是 206。

```mermaid
sequenceDiagram
    participant C as Client
    participant E as CDN or Storage
    C->>E: GET bytes=0-9999999
    E-->>C: 206 first 10 MB
    C->>E: GET bytes=10000000-19999999
    Note over C,E: Network fails
    C->>E: Retry missing range with If-Range
    E-->>C: 206 if object version unchanged
    C->>C: Assemble confirmed ranges
```

工程拓展：断点续传要确保两次读取是同一个版本，否则可能把旧文件的前半部分和新文件的后半部分拼接在一起。使用不可变版本 URL 或强 ETag 搭配 `If-Range`，如果版本变化且服务返回 200，则按新文件重新开始。最终可校验长度和 checksum。

## 5. Parallel Download

可以同时下载多个互不重叠的 byte range，然后按偏移量重新组装。适合超大数据集、游戏更新、单连接限速场景。它不增加用户物理带宽，过高并发还会加重内存、磁盘、连接和服务端限流压力。

默认先使用正常 CDN + Range，真实监控显示单连接瓶颈才增加并行下载。服务端支持范围、客户端是否自动恢复、签名是否允许相关请求均需验证。

## 6. 工程拓展：YouTube 视频播放为什么不仅是 Range？

上传分片 Multipart Part、下载 Range、播放 Segment 是三件事。

| 技术 | 目的 | 数据形态 |
|---|---|---|
| Multipart Upload | 可靠上传、失败重试 | 临时 parts，完成后成为一个对象 |
| Range Request | 从对象任意 byte 区间下载 | 一个对象的一部分 |
| HLS / DASH Segments | 视频逐段播放和切换码率 | 编码后可独立请求的媒体分段及 manifest |

想象吃自助餐，不用先把整锅汤倒进碗里才开始吃。播放器先下载 manifest（菜单），再下载几秒钟的 segment；网速变差，就选低码率版本。

```mermaid
flowchart TD
    V[(Original video)] --> Q[Job Queue]
    Q --> W[Transcoding Workers]
    W --> H[1080p segments]
    W --> M[720p segments]
    W --> L[480p segments]
    H --> O[(Media Storage)]
    M --> O
    L --> O
    W --> O
    O --> E[CDN]
    E --> C[Player: manifest and segments]
```

Adaptive Bitrate（ABR）根据实际吞吐、缓冲区和设备等选择合适质量；CDN 缓存媒体分段，应用不负责每一秒的视频传输。不同码率的存储开销需要单独估算。

例：同时 100K 人观看 4 Mbps 视频，理论下行需求 = 100K × 4 Mbps = 400 Gbps。不是上传文件数决定下载带宽，而是同时观看人数 × 每路实际码率。若 CDN 字节命中 99%，简化回源约 4 Gbps。

## 7. 面试表达

> I'll serve frequently accessed media through a CDN, using signed URLs or cookies when access is restricted. The origin remains private. For large downloads, I'll support HTTP range requests and version-aware resumption. For video playback, I'd use transcoded segments and adaptive bitrate streaming.

**本章心法：热门货物放近处；近不等于宽；只补缺的字节；先确认版本再拼接；用户侧流量和源站流量分别算。**
