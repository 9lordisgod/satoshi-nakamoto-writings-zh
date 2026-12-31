# 回复：如何推翻 GPU 寡头

> **原文标题**：Re: How to overthrow the GPU Oligarchs  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-03 21:30 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1332.msg15142#msg15142> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/479/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/231/#34> |
| 主题帖 | 如何推翻 GPU 寡头（topic 1332）· [本项目中该主题帖的首帖](479-re-how-to-overthrow-the-gpu-oligarchs.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1332.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/231/) |

---

## 译文

**[引用 theymos 的发言（October 02, 2010, 06:11:11 AM）](https://bitcointalk.org/index.php?topic=1332.msg14966#msg14966)**

> **[引用 lzsaver 的发言（October 02, 2010, 05:49:47 AM）](https://bitcointalk.org/index.php?topic=1332.msg14960#msg14960)**
>
> > 你能再多讲一点吗：
>>
> > “他们不得不用 extraNonce 做些奇怪的事情，这会增大区块头的大小”。

> 生成的时候，你计算的是区块头的哈希。哈希更多数据比哈希更少数据要慢，所以区块头对每个人来说都严格保持固定大小，只有一个例外。

这正是让人混淆的地方。extraNonce 不是区块头的一部分，而是第一笔交易的一部分。它不会减慢你的哈希速度，也不会改变区块头的大小。

我们必须保持警惕，把任何“你区块里的内容会拖慢你的哈希速度”的误解扼杀在萌芽状态。并不会这样。

extraNonce 永远不需要很大。只要我们愿意，完全可以每次时间变化时（每秒一次）就把它重置。最坏的情况，如果你不想费事去记录递增，extraNonce 也可以是 4 个随机字节，因碰撞而浪费时间的机会微乎其微。

分开的多台机器自动就不会碰撞，因为它们在第一笔交易里生成的公钥互不相同。每个线程也同样如此。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: theymos on October 02, 2010, 06:11:11 AM](https://bitcointalk.org/index.php?topic=1332.msg14966#msg14966)**

> **[Quote from: lzsaver on October 02, 2010, 05:49:47 AM](https://bitcointalk.org/index.php?topic=1332.msg14960#msg14960)**
>
> > Can you tell more about it:
>>
> > "they have to do weird things with extraNonce, which increases the size of the block header".
>
> When you generate, you calculate hashes of the block header. Hashing more data is slower than hashing less data, so the block header is critically of a fixed size for everyone, with one exception.

This is the point of confusion.  extraNonce is not part of the block header, it is part of the first transaction.  It does not slow down your hashing.  It does not change the size of the header.

We need to be vigilant and nip in the bud any misconception that the contents of your block slows down your hash speed.  It doesn't.

extraNonce never needs to be very big.  We could reset it every second whenever the time changes if we wanted.  Worst case, if you didn't want to keep track of incrementing it, extraNonce could be 4 random bytes and the chance of wasting time from collision would be negligible.

Separate machines are automatically collision proof because they have different generated public keys in the first transaction.  That also goes for each thread too.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1332.msg15142#msg15142>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/479/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: How to overthrow the GPU Oligarchs", BitcoinTalk, October 3, 2010. <https://bitcointalk.org/index.php?topic=1332.msg15142#msg15142>
- **引用译文**：中本聪：《回复：如何推翻 GPU 寡头》，BitcoinTalk 论坛，2010 年 10 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/479-re-how-to-overthrow-the-gpu-oligarchs.md>

---

[← 上一帖](478-re-increase-block-size-limit.md) · [返回帖文索引](README.md) · [下一帖 →](480-re-version-0-3-13-please-upgrade.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
