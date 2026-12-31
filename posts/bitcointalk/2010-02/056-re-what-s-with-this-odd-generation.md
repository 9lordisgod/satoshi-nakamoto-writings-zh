# 回复：这奇怪的生成是怎么回事？

> **原文标题**：Re: What's with this odd generation?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-14 06:28 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=48.msg327#msg327> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/56/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/27/#8> |
| 主题帖 | 这奇怪的生成是怎么回事？（topic 48）· [本项目中该主题帖的首帖](052-re-what-s-with-this-odd-generation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=48.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/27/) |

---

## 译文

**[引用 theymos 的发言（February 12, 2010, 08:31:52 AM）](https://bitcointalk.org/index.php?topic=48.msg318#msg318)**

> 发送方的客户端会不会多发送一些 BitCoins 来覆盖手续费（这样接收方拿到的就是他预期的金额）？

会。

**[引用 SmokeTooMuch 的发言（February 12, 2010, 01:11:09 PM）](https://bitcointalk.org/index.php?topic=48.msg319#msg319)**

> 我们到底为什么还需要手续费？我原以为免手续费是 bitcoin 的优点之一来着？！

几乎所有交易都是免费的。如果一笔交易需要把 500 笔以上你收到的大额支付加在一起才能凑够金额，它就超过了最大大小上限。超过大小上限的交易，加一笔小额手续费仍然可以发送。

平均大小的交易，以及最大到平均值 500 倍的交易，都是免费的。

只有当你发送一笔真正巨大的交易时，交易费才会派上用场，而且即便那样，算下来也只占金额的 0.002% 左右。这不是从系统里抽走的钱，它只是流向了其他节点。如果你为支付这笔费用而难过，你随时可以反客为主，自己运行一个节点，说不定哪天你也能捞到一笔 0.44 的手续费。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: theymos on February 12, 2010, 08:31:52 AM](https://bitcointalk.org/index.php?topic=48.msg318#msg318)**

> Does the sending client send more BitCoins to account for the fee (so the recipient gets what he's expecting)?

Yes.

**[Quote from: SmokeTooMuch on February 12, 2010, 01:11:09 PM](https://bitcointalk.org/index.php?topic=48.msg319#msg319)**

> why do we even need fees ? i thougt the no-fees-feature was one of the advantages of bitcoin ?!

Almost all transactions are free.  A transaction is over the maximum size limit if it has to add up more than 500 of the largest payments you've received to make up the amount.  A transaction over the size limit can still be sent if a small fee is added.

The average transaction, and anything up to 500 times bigger than average, is free.

It's only when you're sending a really huge transaction that the transaction fee ever comes into play, and even then it only works out to something like 0.002% of the amount.  It's not money sucked out of the system, it just goes to other nodes.  If you're sad about paying the fee, you could always turn the tables and run a node yourself and maybe someday rake in a 0.44 fee yourself.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=48.msg327#msg327>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/56/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: What's with this odd generation?", BitcoinTalk, February 14, 2010. <https://bitcointalk.org/index.php?topic=48.msg327#msg327>
- **引用译文**：中本聪：《回复：这奇怪的生成是怎么回事？》，BitcoinTalk 论坛，2010 年 2 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/056-re-what-s-with-this-odd-generation.md>

---

[← 上一帖](055-re-deb-package.md) · [返回帖文索引](README.md) · [下一帖 →](057-re-what-s-with-this-odd-generation.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
