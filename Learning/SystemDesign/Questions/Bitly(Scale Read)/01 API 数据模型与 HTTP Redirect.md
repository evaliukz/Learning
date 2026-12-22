# API、Data Modeling 和 HTTP Redirect

## 1. Core Entities：先画名词，再画表

- Original URL：真实地址。
- Short URL：我们发出去的短链接。
- User：创建者（账号管理不在核心范围）。

这三个概念不等于必须建三张表。当前最常见的查询是用 short_code 找 long_url，完全可以先放一张表。

```mermaid
erDiagram
 URL_MAPPING {
 string short_code PK
 string long_url
 timestamp created_at
 timestamp expires_at
 string created_by
 }
```

```sql
CREATE TABLE url_mapping (
    short_code TEXT PRIMARY KEY,
    long_url TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at TIMESTAMPTZ,
    created_by TEXT
);
```

`short_code` 是 Primary Key：同一个编号只能出现一次，数据库会建立支持唯一约束的索引。Postgres 通常使用 B-tree。alias 直接作为 short_code，不需要重复保存相同内容。区分大小写，并明确最大长度、允许字符和保留路径（如 /urls、/health）。

相同 long_url 可以有多个 short_code。比如 Alice 的活动链接周五到期，Bob 的周六到期；虽然指向同一个网页，生命周期不同。若做全局 deduplication，就可能错误共享这些属性。

## 2. API 设计

```http
POST /urls
Content-Type: application/json

{"long_url":"https://shop.example/items/123","custom_alias":"sale","expiration_date":"2027-01-01T00:00:00Z"}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"short_url":"https://short.example/sale"}
```

POST 因为创建新资源；GET 因为查询已有映射。无效 URL 返回 400；自定义 alias 被占用返回 409 Conflict；服务暂不可用可返回 503。

工程拓展：如果客户端超时重试且需要得到同一个短码，可以使用 Idempotency-Key。把请求指纹与结果持久化，与创建映射放入同一个事务；相同 key 不同请求应拒绝。业务去重（相同长链接是否共用）与请求幂等（同一次提交是否重复创建）不同。

## 3. 创建流程

```mermaid
flowchart LR
 C[Client] -->|POST /urls| A[Primary Server]
 A --> V[Validate URL and alias]
 V --> G[Generate code or use alias]
 G --> D[(Insert mapping)]
 D -->|Commit success| A
 A -->|201 short URL| C
```

前台先检查表格，给一个编号，写入账本，确认账本写成功才发取号单。不要先返回链接再异步保存映射，否则用户刚收到链接就可能打不开。

自定义 alias 的预检查只用于友好提示。两个用户同时看到 sale 未使用时，必须让数据库的唯一约束作最终裁决。

## 4. 点击之后发生什么？

```mermaid
sequenceDiagram
 participant B as Browser
 participant S as Short URL Service
 participant D as Database
 participant T as Target Website
 B->>S: GET /sale
 S->>D: Lookup short_code
 D-->>S: long_url, expires_at
 S-->>B: 302 Location: target URL
 B->>T: GET target URL
 T-->>B: Destination content
```

这里有两次 HTTP 请求。第一次到短链接服务；第二次由浏览器直接访问目标网站。我们不需要下载目标网站再转发。

```http
HTTP/1.1 302 Found
Location: https://shop.example/items/123
Cache-Control: no-store
```

DNS 负责找到 short.example 对应的服务地址，不负责从 sale 找出目标 URL。HTTP Redirect 是应用层行为，不是 DNS 转发。

## 5. 301 vs 302：搬家通知

| 类型 | 生活比喻 | 实际含义 |
|---|---|---|
| 301 Moved Permanently | 永久搬家，下次直接去新家 | 永久重定向，通常可被缓存 |
| 302 Found | 今天临时在新办公室，下次再问 | 临时重定向，可结合缓存控制 |

如果浏览器把 301 记住了，下次可能不再访问短链接服务。这样降低延迟和负载，但修改、过期、撤销以及点击统计就难以控制。

原理修正：302 并不是绝对不会被缓存。要阻止缓存，应明确 `Cache-Control: no-store` 等策略；如果希望 CDN 缓存而浏览器不长期缓存，需要单独设计共享缓存策略。即使使用 302，也不能保证每一次真实点击都可被精确统计（预取、重复访问、机器人等）。

面试回答：

> I'd prefer a 302 redirect with appropriate cache-control headers because links may expire or be updated. A permanent redirect could bypass our service on subsequent visits.

## 6. 404 vs 410

不知道这个编号：404 Not Found。知道编号曾存在，但已经过期且不再可用：410 Gone。若后台删除过期记录，就可能只能返回 404，除非保留 tombstone（删除标记）。

```mermaid
flowchart TD
 A[GET code] --> B{Mapping exists?}
 B -->|No| C[404 Not Found]
 B -->|Yes| D{Expired?}
 D -->|Yes| E[410 Gone]
 D -->|No| F[302 Location]
```

过期检查必须发生在实际读取路径，不是等后台定时清理。TTL 不能超过剩余有效期，并在缓存值中保留 expires_at 以防执行时已经过期。

## 7. 工程拓展：基本安全

只接受允许的 URL scheme，例如 https/http，拒绝控制字符和不合法地址。仅做跳转并不等同于服务器主动抓取网页；如果新增预览或安全扫描，才需要特别考虑 SSRF、私网访问限制和 DNS rebinding。公开短码不是访问授权，私有资源仍需目标端认证。防滥用、举报、限流可作为额外功能讨论。

心法：**先确定 API 的业务语义，再选择 HTTP 方法；先可靠保存，再告诉用户成功。**
