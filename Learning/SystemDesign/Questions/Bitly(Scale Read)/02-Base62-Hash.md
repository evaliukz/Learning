Eva，我觉得你理解不了这道题，可能是因为你把 **Hash、Sequence Number、Base62、Database** 当成了同一个流程里必须使用的四个组件。

其实这道题的本质非常简单。

# 一、Short URL 本质上就是一个寄存柜

假设你去超市寄存一个很大的行李箱，工作人员给你一张小纸条，写着 `A123`。

以后你只需要拿着这张小纸条，就能取回行李箱。

Short URL 就是这个原理。

| 生活例子 | Short URL |
|---|---|
| 大行李箱 | Long URL |
| 小纸条上的号码 | Short Code |
| 寄存柜 | Database |
| 凭号码取行李 | Redirect |

例如：

```text
Long URL:
https://www.amazon.com/products/123456789?color=red&size=small

Short URL:
https://tiny.url/aB3x
```

**Short URL 本质上是给 Long URL 起了一个简短的代号。**

---

# 二、Database 到底怎么存？

你甚至只需要一张非常简单的表。

| short_code (PK) | long_url | created_at |
|---|---|---|
| aB3x | https://www.amazon.com/products/123456789 | 2026-12-01 |
| k92D | https://www.google.com/search?q=hello | 2026-12-02 |
| xb7K | https://www.youtube.com/watch?v=12345 | 2026-12-03 |

这就是一个典型的 **Key-Value Mapping**。

- Key = Short Code
- Value = Long URL

## Write Flow：生成短链接

```mermaid
flowchart LR
    A["用户提交 Long URL"] --> B["Short URL Service"]
    B --> C["生成 Short Code"]
    C --> D[("DB 存储映射")]
    D --> E["返回短链接"]
```

## Read Flow：用户点击短链接

```mermaid
flowchart LR
    A["点击 tiny.url/aB3x"] --> B["Short URL Service"]
    B --> C[("DB 查询 aB3x")]
    C --> D["找到 Long URL"]
    D --> E["HTTP 302 Redirect"]
```

数据库查询甚至就是：

```sql
SELECT long_url
FROM urls
WHERE short_code = 'aB3x';
```

然后浏览器跳转到原来的网站。

**到这里，我们还没有用到 Hash。**

---

# 三、为什么需要 Hash？

因为现在有一个问题需要解决。

我们需要给每个 Long URL 生成一个简短且不重复的 Short Code。

有三种常见方案。

| 方案 | 大白话 |
|---|---|
| Hash | 根据网址内容算出一个号码 |
| Sequence Number + Base62 | 按顺序发号，再把号码写短 |
| Random String | 随机生成一个号码 |

它们是**可以互相替代的方案**。

## 方案一：Hash

把 Long URL 输入 Hash Function，得到一个固定长度的结果，再编码并截取其中一部分。

```text
amazon.com/very-long-url
        ↓ Hash
8f3a92bc71e55d...
        ↓ 截取
8f3a92b
```

然后存入数据库。

| short_code | long_url |
|---|---|
| 8f3a92b | amazon.com/very-long-url |

### Hash 的问题：Collision

假设两个不同的 URL 恰好生成了相同的短码。

```text
Amazon URL  → 8f3a92b
Google URL  → 8f3a92b
```

这就叫 **Hash Collision（哈希碰撞）**。

需要通过数据库唯一约束发现冲突，再更换候选短码重试。

所以 Hash 并不能天然保证短码唯一。

还有一个重点：

**Hash 无法直接还原 Long URL，所以仍然需要 Database 保存映射。**

---

# 四、Sequence Number 到底用来干什么？

我建议你先把这个方案彻底理解，因为它最符合生活直觉。

Sequence Number 就是银行取号机。

```text
第一个用户 → 1
第二个用户 → 2
第三个用户 → 3
第四个用户 → 4
```

每来一个创建短链接的请求，就发一个新的唯一号码。

Database 可以这样存。

| id (PK) | long_url |
|---|---|
| 1 | amazon.com/xxxx |
| 2 | google.com/xxxx |
| 3 | youtube.com/xxxx |
| 4 | microsoft.com/xxxx |

甚至可以直接生成：

```text
tiny.url/1
tiny.url/2
tiny.url/3
tiny.url/4
```

这已经是一个可以工作的 URL Shortener 了！

**Sequence Number 的唯一核心作用就是生成不重复的 ID。**

但是随着用户越来越多，数字越来越长。

```text
tiny.url/100000000000
```

于是我们引入 Base62。

---

# 五、Base62 又是干什么的？

Base62 只负责一件事。

**把一个很长的数字，用更少的字符表达。**

平时我们用十进制，只有 10 个字符。

```text
0123456789
```

Base62 有 62 个字符。

```text
0123456789
abcdefghijklmnopqrstuvwxyz
ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

相同长度下，它就能表达更多的数字。

假设使用上面的字符顺序：

| Sequence Number | Base62 |
|---:|---|
| 0 | 0 |
| 9 | 9 |
| 10 | a |
| 35 | z |
| 36 | A |
| 61 | Z |
| 62 | 10 |
| 1,000,000 | 4c92 |

原来需要七位数字，现在只需要四个字符。

```text
tiny.url/1000000
```

变成：

```text
tiny.url/4c92
```

Base62 还有一个重要特点：

**它可以反向解码（Decode）。**

```text
1000000 → Base62 Encode → 4c92
4c92 → Base62 Decode → 1000000
```

因此它和 Hash 是两个完全不同的概念。

---

# 六、我最推荐你记忆的完整架构

## Sequence Number + Base62 + Database

### 创建短链接

```mermaid
flowchart LR
    A["Long URL"] --> B["发号器"]
    B --> C["ID = 1000000"]
    C --> D["Base62 = 4c92"]
    C --> E[("DB 保存 ID 和 URL")]
    D --> F["返回 tiny.url/4c92"]
    E --> F
    classDef key fill:#dbeafe,stroke:#2563eb,color:#173e70
    class B,D key
```

### 访问短链接

```mermaid
flowchart LR
    A["tiny.url/4c92"] --> B["Base62 Decode"]
    B --> C["ID = 1000000"]
    C --> D[("DB 查询 ID")]
    D --> E["Redirect 到原网址"]
```

此时数据库甚至不需要额外保存 Short Code。

| id (PK) | long_url |
|---|---|
| 1000000 | amazon.com/xxxx |
| 1000001 | google.com/xxxx |
| 1000002 | youtube.com/xxxx |

因为 ID 和 Short Code 之间可以互相转换。

---

# 七、Sequence Number 在分布式情况下怎么办？

这里就和你昨天学的 **Contention** 联系起来了。

假设有三台 API Server，每台都自己从 1 开始发号，就会出现重复 ID。

最简单的办法是大家共用数据库的 Sequence。

```mermaid
flowchart LR
    A["Server A"] --> D["Atomic Sequence"]
    B["Server B"] --> D
    C["Server C"] --> D
    D --> E["唯一 ID"]
```

但如果请求量特别高，共享发号器可能成为瓶颈。

这时可以使用 **Range Allocation（分段发号）**。

| Server | 提前领取的号码段 |
|---|---|
| Server A | 1–10000 |
| Server B | 10001–20000 |
| Server C | 20001–30000 |

每台 Server 在自己的范围内独立发号，用完再申请下一段。

这和你之前学习的 Distributed Rate Limiter 分配额度有相似的底层思维。

**把共享资源提前划分成互不重叠的份额，减少每次操作都要进行的协调。**

---

# 八、最后只记住这张表

| 技术 | 解决什么问题 | 心法 |
|---|---|---|
| Sequence Number | Uniqueness | 发一个不重复的号码 |
| Base62 | Compactness | 把号码写短 |
| Hash | Generate Code | 根据内容生成候选号码 |
| Database | Mapping | 保存号码对应的原网址 |
| Cache | Scale Reads | 热门网址不用反复查 DB |
| Range Allocation | Scale Writes | 分段发号，减少竞争 |
| Redirect | Navigation | 把用户送到原网址 |

**面试最简单的起手方案：**

> Sequence Number 保证唯一，Base62 负责缩短，Database 负责映射，Cache 加速读取，Redirect 完成跳转。

你完全可以先不用 Hash 来设计这道题。
