# 短码生成：Base62、Hash Collision 与唯一性

## 1. 为什么不能直接截取网址？

假设两个人都住在 123 Main Street，但一个住 101 房间，一个住 102 房间。如果只保留街道地址，就不知道要找谁。两个商品 URL 的前八个字符也可能完全相同。截取原地址不是有效的唯一编号策略。

我们想同时做到三件事：短（Short）、唯一（Unique）、生成快（Efficient）。它们之间有 Trade-off。

## 2. Base62 从小学数学开始

我们平常用十进制（Base10），有 0 到 9 十种符号。一位有 10 种可能，两位有 10×10=100 种，三位有 1000 种。

Base62 用 62 个符号：`0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`（这是本文约定的字符表，也可以选其他固定顺序）。每增加一位，容量乘 62。

| 长度 | 固定长度码空间 | 数量级 |
|---|---:|---|
| 1 | 62 | 几十 |
| 2 | 3,844 | 几千 |
| 3 | 238,328 | 约 238K |
| 4 | 14,776,336 | 约 15M |
| 5 | 916,132,832 | 约 916M |
| 6 | 56,800,235,584 | 约 56.8B |
| 7 | 3,521,614,606,208 | 约 3.5T |
| 8 | 218,340,105,584,896 | 约 218T |

假如要发 1B 个编号，五位不够，因为五位只有约 916M 个组合；六位就够。这里假设允许全部符号，没有保留前缀或其他限制。若变长且允许前导零，必须约定唯一的规范形式。

为什么不用普通 Base64？其中 `+`、`/` 在 URL 某些位置需要特别处理。Base64url 是另一种可用方案；Base62 不是唯一选择。

### 手工算 125 怎么变成 Base62

125 ÷ 62 = 2 余 1。再把商 2 除以 62，商 0 余 2。从后往前读余数，得到 `21`。验算：2×62+1=125。

```python
ALPHABET = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'

def base62(n: int) -> str:
    if n < 0:
        raise ValueError('non-negative integer required')
    if n == 0:
        return '0'
    digits = []
    while n:
        n, remainder = divmod(n, 62)
        digits.append(ALPHABET[remainder])
    return ''.join(reversed(digits))

def decode(code: str) -> int:
    if not code:
        raise ValueError('empty code')
    n = 0
    for ch in code:
        n = n * 62 + ALPHABET.index(ch)
    return n
```

**Base62 只是换一种写法，不会制造唯一性，不是加密，也不是压缩网页。** 如果两个输入编号都等于 125，输出也一样。

## 3. 方案一：随机数或 Hash

想象给每位顾客随机发一个储物柜号码。只要号码足够多，就很少撞号，但不能保证永远不撞。

- Random：每次随机选择一个编号。适合让链接不容易被猜测，使用安全随机数生成器（CSPRNG）。
- Hash Function：同样的输入得到同样的固定长度结果，例如 SHA-256。它不是随机数生成器；它是确定性的。
- Truncation：把长 Hash 缩短到 8 位。虽然完整 SHA-256 很长，但截断后只有短码空间那么多可能。
- Salt / Nonce：给输入加一个变化的值，让同一长链接能产生多个候选短码。HMAC 使用秘密密钥，固定输入仍然得到固定结果；需要多个结果时还要改变 nonce。

```mermaid
flowchart LR
 U[Long URL plus optional nonce] --> H[SHA-256 or HMAC]
 H --> E[Encode to Base62]
 E --> T[Choose short candidate]
 T --> D[(Unique insert)]
 D -->|Conflict| N[New nonce]
 N --> H
```

URL canonicalization（规范化）不能随意删除末尾斜杠或排序查询参数，因为目标服务器可能认为这些 URL 不同。可以安全地做适当的 host 大小写处理等，但保存原始跳转目标，并明确去重语义。

工程拓展：直接截取变长 Base62 Hash 的前 N 位不一定均匀。需要均匀随机短码时，直接用 `secrets.choice` 独立选择字符，或者使用无偏采样。不要认为 SHA-256 输出长就必然让 8 位短码唯一。

## 4. Collision：两种概率不要混淆

把码空间想成 100 个柜子，已经有 20 个被占用。下一位随机选柜子，撞到已占用柜子的概率是 20/100 = 20%。这就是 n/S。

如果 1B 个不同码已占用：

| 固定长度 | 下一次均匀随机尝试撞号概率 |
|---|---:|
| 6 位 | 约 1.76% |
| 8 位 | 约 0.000458% |

这个数字不是从零发十亿次号码时发生过任何一次碰撞的概率。后者是 Birthday Problem（生日问题）。一间教室有 23 个人，即使有 365 个可能生日，至少两人同生日的概率也已经约一半。因为每个人都可能和之前所有人撞，而不是只和一个人比较。

工程拓展：对 n 次独立均匀抽样，期望碰撞对数约 n(n-1)/(2S)。1B 次、8 位空间，约 2,290 对；虽然单次风险很低，整体仍几乎必然发生碰撞。唯一性必须由权威存储保证，不是概率保证。

## 5. 为什么先查再插入不够？

```mermaid
sequenceDiagram
 participant A as Writer A
 participant B as Writer B
 participant D as Database
 A->>D: Is abc free?
 D-->>A: Yes
 B->>D: Is abc free?
 D-->>B: Yes
 A->>D: INSERT abc
 D-->>A: Success
 B->>D: INSERT abc
 D-->>B: Unique conflict
```

两人都看见最后一个停车位空着，但最终只能一个人停进去。数据库的 UNIQUE 约束就是最后的裁决者。

```python
import secrets

def create_random_code(url, db):
    for attempt in range(5):
        code = ''.join(secrets.choice(ALPHABET) for _ in range(8))
        # 教学接口：原子 INSERT ... ON CONFLICT DO NOTHING
        if db.insert_if_absent(code, url):
            return code
    raise RuntimeError('code allocation temporarily unavailable')
```

自定义 alias 冲突不能自动换成别的名字，因为用户指定了名字；返回 409 让用户另选。生成的短码可以重试 3–5 次，次数应有上限。不要把数据库超时当作确定的冲突；超时可能实际已写成功，应根据请求幂等记录确认结果。

## 6. 方案二：Unique Counter + Base62

银行取号机每次按一下给下一个号码。只要取号机不重复发号，号码天然唯一。Base62 只是把这个号码写得更短。

```mermaid
flowchart LR
 C[Client] --> W[Write Service]
 W --> I[Atomic counter]
 I -->|Unique integer| W
 W --> E[Base62 encode]
 E --> D[(Mapping DB)]
 D -->|Commit| W
 W -->|Short URL| C
```

优点：正常情况下无需不断处理随机碰撞；短码紧凑；生成成本低。缺点：多台服务需要协调编号；数字可预测；如果分配器故障回退，会重复发号。不要把编号连续和唯一混为一谈：跳过一些数字没关系，重复发号才有问题。

可以使用数据库 sequence 或共享 Redis INCR（下一章深入）。Base62 六位能覆盖 1B 个连续编号，但如果大量预留后浪费编号，实际最大 ID 可能大于 URL 数量。

## 7. Alias namespace 与安全

自动码和自定义别名共用同一域名时，未来可能发生冲突。可让自动码带一个专用前缀，例如 `_`，并禁止用户自定义别名以 `_` 开头；也可以使用不同路径命名空间。注意仍要检查保留路径并保留唯一约束。

顺序编号可能被枚举。简单 XOR 只是一种可逆混淆，不能视为可靠的密码学保护。工程拓展：如果不可预测性重要，采用足够长的 CSPRNG 短码或经审查的密钥置换方案，同时限流。链接不应代替真正的访问权限。

## 8. 面试怎么选？

| 方法 | 优点 | 代价 |
|---|---|---|
| 截取长 URL | 简单 | 大量撞号，不采用 |
| 随机/截断 Hash | 无全局计数器，可分散生成 | 需要原子去重和重试 |
| Counter + Base62 | 紧凑、可确定分配 | 协调、故障恢复、可预测 |

> With one billion mappings, six Base62 characters provide enough capacity for sequential IDs. I'd use a counter-based allocator for compact codes, or random codes with a unique database constraint if unpredictability is more important.

心法：**编码解决长度，分配解决唯一，数据库解决最后裁决。概率很低不等于不会发生。**
