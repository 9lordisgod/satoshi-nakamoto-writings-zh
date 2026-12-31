# 回复：新手的测试——有人想花 1 美元买一张图片吗？

> **原文标题**：Re: A newb's test - anyone want to buy a picture for $1?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-01-29 00:22 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=25.msg173#msg173> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/37/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/15/#15> |
| 主题帖 | 新手的测试——有人想花 1 美元买一张图片吗？（topic 25）· [本项目中该主题帖的首帖](033-re-a-newb-s-test-anyone-want-to-buy-a-picture.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=25.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/15/) |

---

## 译文

为订单付款的推荐方式：

1) 商家有一个固定 IP，客户带着备注向它发送。

2) 商家创建一个新的比特币地址，交给客户，客户向该地址发送。这将成为网站软件的标准做法。

RSA 与 ECDSA 之争：关键不在可执行文件的大小，而在数据的尺寸。我考虑的是，如果区块链、比特币地址、磁盘空间和带宽需求全都大上一个数量级，那就很不切实际了。而且，即便消息部分用 RSA，让整个比特币网络都用 ECDSA、只对消息这一部分并行使用 RSA，也仍然说得通。那样的话，迄今为止已实现的一切都还是会完全照现在这样实现。

怎么做最好，我们可以很久之后再研究。它可以借助另一套（也许是现成的）电子邮件或 IM 基础设施来传递消息；也可以不用 RSA，只需在交易里放进消息的哈希，用来证明这笔交易针对的正是消息中描述的订单。消息里必须包含一个盐值（salt），这样任何人都无法靠暴力破解哈希来还原出短消息。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The recommended ways to do a payment for an order:

1) The merchant has a static IP, the customer sends to it with a comment.

2) The merchant creates a new bitcoin address, gives it to the customer, the customer sends to that address.  This will be the standard way for website software to do it.

RSA vs ECDSA: it's not the size of the executable but the size of the data.  I thought it would be impractical if the block chain, bitcoin addresses, disk space and bandwidth requirements were all an order of magnitude bigger.  Also, even if using RSA for messages, it would still make sense to do all the bitcoin network with ECDSA and use RSA in parallel for only the message part.  In that case, everything that's been implemented up to now would be implemented exactly as it has been.

We can figure out the best way to do this much later.  It could use a separate (maybe existing) e-mail or IM infrastructure to pass messages, and instead of RSA, maybe just put a hash of the message in the transaction to prove that the transaction is for the order described in the message.  The message would have to include a salt so nobody could brute force the hash to reveal a short message.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=25.msg173#msg173>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/37/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A newb's test - anyone want to buy a picture for $1?", BitcoinTalk, January 29, 2010. <https://bitcointalk.org/index.php?topic=25.msg173#msg173>
- **引用译文**：中本聪：《回复：新手的测试——有人想花 1 美元买一张图片吗？》，BitcoinTalk 论坛，2010 年 1 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-01/037-re-a-newb-s-test-anyone-want-to-buy-a-picture.md>

---

[← 上一帖](036-re-payment-server.md) · [返回帖文索引](README.md) · [下一帖 →](038-re-64bit-support.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
