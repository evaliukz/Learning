# 08　可选实操 · 用 Python 把柜台做出来

[目录](README.md) · [回到图解](01-node.md) · [面试前速记](07-review.md)

先看懂三个动作，再看代码。你可以把下面两个 Python 代码块按顺序复制到同一个文件里，用 Python 3 运行。练习只模拟单个进程的一个本地缓存，按条数限容。

## 1　拿笔在纸上挪一张卡

想象队伍有三张卡，顺序是 B、A、C。要让 A 到队首。

- **摘下 A**　让 B 的下一位指向 C，让 C 的上一位指向 B。这就是 `_unlink`。
- **插进队首**　先记住原队首 B，让 A 夹在 Head 和 B 中间，两边的邻居也指回 A。这两步一起叫 `_touch`。
- **彻底删除**　摘下后还要删除字典里的索引。这叫 `_remove`。仅仅挪动时保留索引。

始终守住一个条件。**字典中每个 Key 都指向链表里唯一的那个真实节点。** 两个哨兵 Head 和 Tail 不进字典。删除前先找准节点，改动时用同一把锁保护。

## 2　完整实现

```python
from threading import Lock
from time import monotonic


class Node:
    def __init__(self, key=None, value=None, expires=None):
        self.key = key
        self.value = value
        self.expires = expires
        self.prev = self.next = None


class Cache:
    def __init__(self, capacity, clock=monotonic):
        if not isinstance(capacity, int) or capacity < 1:
            raise ValueError("capacity must be a positive integer")
        self.capacity = capacity
        self.clock = clock
        self.data = {}
        self.head, self.tail = Node(), Node()
        self.head.next = self.tail
        self.tail.prev = self.head
        self.lock = Lock()

    def _unlink(self, node):
        left, right = node.prev, node.next
        left.next, right.prev = right, left
        node.prev = node.next = None

    def _touch(self, node):
        if node.prev is not None:
            self._unlink(node)
        first = self.head.next
        node.prev, node.next = self.head, first
        self.head.next, first.prev = node, node

    def _remove(self, node):
        self._unlink(node)
        del self.data[node.key]

    def get(self, key):
        with self.lock:
            node = self.data.get(key)
            if node is None:
                return False, None
            if node.expires is not None and self.clock() >= node.expires:
                self._remove(node)
                return False, None
            self._touch(node)
            return True, node.value

    def set(self, key, value, ttl=None):
        if ttl is not None and ttl <= 0:
            raise ValueError("ttl must be positive")
        with self.lock:
            deadline = None if ttl is None else self.clock() + ttl
            node = self.data.get(key)
            if node is None:
                node = Node(key)
                self.data[key] = node
            node.value, node.expires = value, deadline
            self._touch(node)
            if len(self.data) > self.capacity:
                self._remove(self.tail.prev)

    def delete(self, key):
        with self.lock:
            node = self.data.get(key)
            if node is not None:
                self._remove(node)

    def cleanup(self):
        # 方便理解的完整扫描。使用快照，避免边遍历字典边删除。
        with self.lock:
            now = self.clock()
            for node in list(self.data.values()):
                if node.expires is not None and now >= node.expires:
                    self._remove(node)
```

`get` 返回的第一项告诉你有没有命中，所以免费商品的 0 和空值 None 都能被正确识别。`clock` 可以换成我们控制的时钟，马上就能测试“刚好到期”的情况，无需真实等待一分钟。

## 3　先猜答案，再运行

```python
now = [0]
c = Cache(2, clock=lambda: now[0])
c.set("A", 18)
c.set("B", 16)
assert c.get("A") == (True, 18)       # A 移到最前面
c.set("C", 20)
assert c.get("B") == (False, None)    # 淘汰 B
assert c.get("C") == (True, 20)

c.set("A", 0, ttl=60)                # 覆盖旧值，免费也算命中
now[0] = 59
assert c.get("A") == (True, 0)
now[0] = 60
assert c.get("A") == (False, None)    # 读命中没有续期

c.set("D", 1, ttl=2)
now[0] = 61
c.set("D", 2)                        # 覆盖时清除原来的到期时间
now[0] = 62
c.cleanup()
assert c.get("D") == (True, 2)
c.delete("D")
c.delete("D")                        # 重复删除也安全
assert c.get("D") == (False, None)
c.set("E", 9, ttl=1)
now[0] = 63
c.cleanup()                          # 没人再读 E 也能回收
assert "E" not in c.data
assert c.get("C") == (True, 20)
print("All checks passed")
```

每个 `assert` 都在核对一个预测。运行成功会看到 `All checks passed`。想验证自己学会了没有，可以把第一次读 A 的整行删掉，再试着解释为什么断言失败。

## 4　这段练习离实际服务还差什么？

- **清理**　这里显式调用 `cleanup()`，没有启动定时线程。完整扫描要 O(n) 时间和 O(n) 临时空间，期间还占着锁。线上会限制每轮时间和工作量。
- **淘汰**　为了保持普通 SET 简单，超限就挑队尾。假如另一个刚过期的节点还没被清理，可能先淘汰一条有效记录。可以增加有限的过期回收预算，或用额外的过期索引换空间。
- **内存**　这里只数条目，真实服务还要按字节计费、限制大值，并处理一次写入挤走多条记录的情况。
- **时钟**　单机用单调时钟计算持续时间。不同机器的单调时钟起点可能不同，不能直接复制这个数。跨机应传递有统一含义的到期时间，并考虑时钟误差。
- **并发和分布式**　单锁容易讲清楚，但会限制并发。它只保护本进程。复制、主从切换和跨节点路由由其他模块处理。

> **白板口述**　I keep one node per key. The map points to that node, and the list tracks recency. Moving a node changes only the list. Deleting it changes both structures.
