# 07｜五分钟实验，把三个事件换个顺序

[学习地图](README.md) · [上一章](06-design.md) · [下一章](08-review.md)

## 1 · 先拿纸笔猜，不写代码也能做

只跟踪第 37 号鞋盒。12:00 小林拿到 R701，12:10:00 到期。从正午开始计秒，`598` 是 12:09:58，`600` 是 12:10:00。小陈准备在鞋空出来时拿 R702。

**事件按下面的时间顺序到达。** 你试着填写最后一列。

| 情况 | 第一件事 | 第二件事 | 第三件事 | 鞋最终归谁？ |
| --- | --- | --- | --- | --- |
| A | 598 秒，商家接受小林付款 | 601 秒，回收任务到 | 603 秒，支付成功通知到 | ？ |
| B | 600 秒，回收任务到 | 601 秒，小陈拿到 R702 | 602 秒，小林的旧回收任务重复到 | ？ |
| C | 598 秒，小林付款 | 601 秒，支付结果未知 | 620 秒，确认已经取消且不可能再扣款 | ？ |
| D | 600 秒，小林才开始付款 | 同一秒，回收任务执行 | 601 秒，小陈申请 | ？ |

### 看答案之前，问自己三句话

1. 操作携带的预留编号，和鞋上那张纸条的编号还一致吗？
2. 纸条当前的状态允许这个动作吗？
3. 原支付仍有成功的可能吗？

这三个条件比“谁的消息最后到”重要。迟到的消息不能凭自己来得晚，就覆盖更新的事实。

## 2 · 可运行的 Python 3 小实验

只演示单件库存的状态转换。复制下面一整段即可运行，无需安装第三方库。把每一行调用理解成数据库已经把这些动作排出了一个先后次序。真实并发仍需要事务、条件写和唯一约束。

```python
class Shoe:
    def __init__(self):
        self.state = "FREE"
        self.rid = None
        self.deadline = None

    def act(self, second, action, rid):
        if action == "claim" and self.state == "FREE":
            self.rid = rid
            self.deadline = second + 600
            self.state = "ACTIVE"
        elif rid != self.rid:
            pass  # 旧留货单不能操作新主人的鞋
        elif self.state == "ACTIVE":
            if action == "pay" and second < self.deadline:
                self.state = "PAYING"
            elif action == "expire" and second >= self.deadline:
                self.state, self.rid = "FREE", None
        elif self.state == "PAYING":
            if action == "success":
                self.state = "SOLD"
            elif action == "closed":  # 已核实，旧支付不可能再成功
                if second < self.deadline:
                    self.state = "ACTIVE"
                else:
                    self.state, self.rid = "FREE", None

        return self.state, self.rid


def run(events):
    shoe = Shoe()
    shoe.act(0, "claim", "R701")
    for second, action, rid in events:
        state = shoe.act(second, action, rid)
        print(second, action, rid, "=>", state)
    return shoe.state, shoe.rid


a = run([(598, "pay", "R701"), (601, "expire", "R701"),
         (603, "success", "R701")])
b = run([(600, "expire", "R701"), (601, "claim", "R702"),
         (602, "expire", "R701")])
c = run([(598, "pay", "R701"), (601, "unknown", "R701"),
         (620, "closed", "R701")])
d = run([(600, "pay", "R701"), (600, "expire", "R701"),
         (601, "claim", "R702")])

assert a == ("SOLD", "R701")
assert b == ("ACTIVE", "R702")
assert c == ("FREE", None)
assert d == ("ACTIVE", "R702")
```

### 对答案

| 情况 | 最终状态 | 原因 |
| --- | --- | --- |
| A | SOLD，R701，小林成交 | 598 秒已进入 PAYING，601 秒普通回收无权释放 |
| B | ACTIVE，R702，小陈暂时持有 | 重复回收针对旧单 R701，不能碰 R702 |
| C | FREE，可以重新领 | 到 620 秒才拿到关闭证据，601 秒只能等待 |
| D | ACTIVE，R702，小陈暂时持有 | 发起资格要求严格早于 600 秒。刚好 600 秒时新付款已不允许 |

代码把已回收的状态记作 FREE，现实中还会保留 EXPIRED 的旧预留历史。SOLD 对应数据库中 Reservation 为 PURCHASED，Purchase 为 COMPLETE。

**自己再试一次。** 把 A 的成功通知推迟到 900 秒，然后在 605 秒插入小陈领取的动作。按本例的支付保护规则，小陈仍拿不到它。这样做防止了一鞋两卖，但支付服务长期没回应时会压住可售量，所以未决支付必须有主动对账和超时调查。

## 3 · 再做一个不用代码的锁实验

把三张便利贴写成 37、38、39。请一个人压住 37，第二个人按下面两条规则各拿一次。

- 规则一，只能等 37。即使 38 和 39 摆在旁边，也要停下来。
- 规则二，任何同款都可以。看到 37 被压着，直接拿 38，这就是 `SKIP LOCKED`。

如果三张都有人压着，你目前拿不到任何一张。只要有一个人松开手并且取消交易，新的请求就可能拿到它。**暂时不可领取，不能推断已经全部成交。**

[下一章 · 20 分钟复习和闭卷自测 →](08-review.md)
