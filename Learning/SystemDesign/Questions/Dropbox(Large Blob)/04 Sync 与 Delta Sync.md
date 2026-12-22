# Sync：多设备同步、Real-time Updates 与 Delta Sync

## 1. 两个方向

你在家里的电脑改了照片目录，手机不知道；等你出门，手机也要自动更新。云端已提交版本是 authoritative state（权威状态）。

```mermaid
flowchart LR
 L[Local Device A] -->|Local to remote: upload| R[("Cloud: committed version")]
 R -->|Remote to local: fetch changes| D[Local Device B]
 D -->|Local edit| R
 R -->|Remote change| L
```

### Local -> Remote：谁发现本地修改？

客户端 Sync Agent 监听 Dropbox 文件夹，使用 OS 文件系统事件（如 Windows FileSystemWatcher 或 macOS FSEvents）。发现新建、修改、重命名、删除，放入本地持久队列，debounce 合并短时间多次保存，待文件稳定再读取并上传。重启/监听溢出时定期扫描，防止漏事件。ignore 自己下载产生的回写，避免无限来回同步。

### Remote -> Local：谁通知其他设备？

| 方法 | 直觉 | 优缺点 |
|---|---|---|
| Polling | 不断问前台「有新信吗」 | 简单，浪费空请求，延迟取决于周期 |
| WebSocket | 一条双向对讲连接 | 实时，需要维护长连接 |
| SSE | 一条服务器到客户端通知通道 | 单向事件够用，客户端仍可 HTTP 上传 |
| Push + periodic poll | 前台主动通知，同时定时检查信箱 | 及时且可恢复，推荐 |

每个活跃设备/session 一条连接，**不是每个文件一条连接**。推送的是轻量事件（fileId、version 等），不是 50GB bytes。

## 2. 与之前 Real-time Updates Pattern 的关联

First Hop：持有连接的服务器到客户端怎么通知（SSE/WebSocket/poll）。
Second Hop：事件在哪台服务产生，不一定知道用户挂在哪台连接服务器，如何路由（Pub/Sub / connection registry）。

```mermaid
flowchart LR
 F[File Service commits file] --> O[Durable outbox / Change Log]
 O --> P[Event router / PubSub]
 P --> G[Connection Gateway B]
 G -->|First Hop: SSE or WebSocket| C[Phone]
 C -->|Catch-up cursor| A[Changes API]
 A --> O
 C -->|Download URL and bytes| S[CDN or Blob Storage]
```

Second Hop 是 File Service 到正确 Connection Gateway 的内部事件路由（借助用户订阅或在线连接注册表）。First/Second 是系统通信层次的命名，并不意味着事件实际先经过 First Hop。

Pub/Sub 实时通知允许临时丢失，但 durable change log 不丢。用 DB transaction 提交 metadata + outbox，异步 relay 把消息送到通知服务，重复消息按 eventId/version 幂等。Redis Pub/Sub 不能替代持久变更日志。

## 3. Cursor 比 timestamp 更稳

初版：GET /files/changes?since=lastSyncTimestamp。
风险：两个事件时间戳相同、时钟偏移、分页时插入、晚到提交。推荐使用不透明的 cursor（服务端产生、与用户 change feed 绑定），对应有序的提交位置。每用户 feed 需定义可靠的顺序/水位线，并避免并发扇出出现缺口；不要依赖客户端时钟。

```json
{
 "events":[
  {"eventId":"e281","fileId":"f1","type":"updated","version":7},
  {"eventId":"e282","fileId":"f2","type":"deleted","version":3}
 ],
 "nextCursor":"opaque-282",
 "hasMore":false
}
```

客户端重连：
1. 用最后持久化 cursor 追拉所有缺失事件，处理分页。
2. 根据 fileId/version 应用新版本；旧事件和重复事件忽略。
3. 下载或删除成功、局部状态落盘后，再持久化 cursor（或持久记录待处理事件后推进）。
4. 若 cursor 超出 retention，做一次完整快照同步，再从快照对应的水位线继续。
5. Delete/revoke 要记录 tombstone（删除标记），不能仅查询现存文件；撤销共享只撤销系统权限，不能收回用户此前下载的副本。

```mermaid
sequenceDiagram
 participant A as Laptop
 participant F as File Service
 participant L as Change Log
 participant G as Push Gateway
 participant B as Phone
 A->>F: Commit new version
 F->>L: Record committed change
 L-->>G: Publish notification
 G-->>B: File f1 changed
 B->>F: GET changes?cursor=last
 F-->>B: Events and next cursor
 B->>F: Request authorized download URL
 F-->>B: URL of committed version
 B->>B: Download, verify, atomically replace local file
 B->>B: Persist cursor
 Note over B,F: Reconnect or periodic polling runs the same catch-up
```

**心法：Push 保快，Pull 保全（前提是持久日志、正确 cursor、重试和全量兜底）。**

## 4. 同时编辑冲突（Conflict Resolution）

电脑 A 和手机 B 都从 v5 开始编辑，A 先提交 v6，B 离线后才上传。

- Last Write Wins（LWW）：最晚被服务器接受的写入成为当前版本。实现简单，但可能覆盖 A 的修改。不要按不可信客户端时间戳。
- Optimistic Concurrency Control（OCC）：提交时带 expectedVersion=5；A 成功，B 发现当前 v6，不允许静默覆盖，创建 conflict copy 或提示用户合并。
- 对普通二进制文件，自动 merge 不一定可行。实时协同编辑可用 OT/CRDT，但不在本题范围。

```mermaid
flowchart TD
 V["Both read v5"] --> A["Laptop: commit expected v5"]
 V --> B["Phone: commit expected v5"]
 A --> C["CAS success -> v6"]
 B --> D["Server sees v6, not v5"]
 D --> E["Conflict copy or user decision"]
```

基础设计可选 LWW（清楚说出风险）；Senior 面试主动提出 immutable version + CAS（compare-and-set）防止丢写。Cloud pointer 为当前版本，旧版本若需要恢复可保留一段时间。

## 5. Delta Sync：只运变化过的箱子

一个 1GB 文件只改了 10MB，若每次都上传完整 1GB，非常浪费。识别旧块和新块的内容 hash，复用相同块，只上传缺失的数据。

```mermaid
flowchart TD
 subgraph Old["Version 1"]
 A1[Chunk A] --- B1[Chunk B] --- C1[Chunk C]
 end
 subgraph New["Version 2"]
 A2[Chunk A reused] --- B2[Chunk X new] --- C2[Chunk C reused]
 end
 A1 -. same hash .-> A2
 C1 -. same hash .-> C2
 B2 --> S[Upload only X]
```

### Fixed-size chunking 的坑

每 4 个字符切一块：
原来 ABCD | EFGH | IJKL。
开头插入 X 后：XABC | DEFG | HIJK | L。
内容大多没变，边界却全部错位，导致 hash 几乎全不同。

### Content-Defined Chunking（CDC）

根据内容找边界，不是固定每 N 个字节切刀。Rolling hash（如 Rabin fingerprint）维护滑动窗口摘要，满足某个模式就切块，并限制最小/最大长度。插入少量字节会改变附近的边界，但之后窗口内容重新对齐，就可能恢复相同边界，复用后续 chunks。不是所有修改都一定能保留相同切点。

大白话：固定切分像每 10 页装订，如果前面加了一页，每本都得重装；CDC 像按章节标题装订，前面加页也不一定影响后面章节。

### 真实的内容存储方案（扩展设计）

```mermaid
flowchart TD
 M[("File metadata: currentVersion")] --> V["Version manifest: ordered chunk IDs"]
 V --> A[("Chunk A")]
 V --> X[("Chunk X")]
 V --> C[("Chunk C")]
 W["Previous version"] --> A
 W --> C
 W --> B[("Chunk B")]
```

客户端生成有序 manifest（hash、length、offset 等）；向服务器询问此租户可复用的块，只签发缺失块的上传权。核验所有 chunk 存在并完整，原子提交新 manifest/版本。下载可按 manifest 取缺失块或由后台物化成完整对象供 CDN；不能假设独立 chunks 直接拼成普通 S3 URL。

GC：只有没有任何有效 manifest 引用的块才可在 grace period 后删除，考虑在途上传和并发提交；用引用计数或 mark-and-sweep。跨租户全局去重可能泄露其他人是否拥有某文件；更简单安全是租户内去重，并始终单独验证权限。Hash 极低碰撞但不是身份授权。

**数字直觉：** 1 GB 文件只改变 10 MB，理想情况下少传 99% bytes；在 100 Mbps 下由约 80s 纯传输降到 0.8s（不含 hash、请求和处理）。对已压缩或重编码视频可能改变许多块，收益不一定这么大。

## 6. Compression（压缩）

- 可压缩文本 5GB -> 1GB（例子），纯传输 400s -> 80s，省 320s。
- 已压缩 JPEG/PNG/视频通常难以再压缩，不一定值得 CPU 耗时。
- Gzip：兼容广；Brotli：文本压缩率常好；Zstandard：速度和压缩率可调。用基准测试选择。
- 客户端压缩再上传，存储压缩 representation；记录 encoding、original size、checksum 等，下载时解压。若需要 random access/delta sync，可按块压缩并在原始内容层算 hash，明确块布局。
- 压缩通常在加密前，否则密文近似随机，压不动；避免把攻击者控制内容与敏感秘密混合压缩引入侧信道。

> I'd use a hybrid push-and-pull approach. Push notifications provide low latency, while a durable change feed allows devices to recover missed events. For large updates, I'd consider content-defined chunking and a version manifest so unchanged chunks can be reused across versions.

**心法：只告诉变化，领取缺失内容；推送让人快知道，补拉保证最后对得上。**
