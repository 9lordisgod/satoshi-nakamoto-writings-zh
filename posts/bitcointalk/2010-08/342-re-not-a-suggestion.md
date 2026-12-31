# 回复：不算建议

> **原文标题**：Re: Not a suggestion  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-11 21:07 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=770.msg8798#msg8798> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/342/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/#11> |
| 主题帖 | 不算建议（topic 770）· [本项目中该主题帖的首帖](339-re-not-a-suggestion.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=770.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/) |

---

## 译文

还在继续琢磨这个想法……

网络唯一需要做的事，就是判断对某个输出点（outpoint）的花费是不是第一次。

如果我们愿意让客户端为自己拥有的钱保存历史，那么有些信息可能就不需要由网络来存储，比如：

- 金额

- 一笔交易中输入点（inpoint）与输出点之间的关联

网络只需跟踪一堆相互独立的输出点。它不知道这些输出点属于哪些交易、金额是多少。客户端可以查明某个输出点是否已被花费，并可以提交一个能满足验证条件的输入点，把它标记为已花费。网络保存该输出点，以及证明其已被花费的第一个有效输入点。输入点会对它所关联的下一个输出点与一个盐值（salt）一起算出的哈希进行签名，这样，只要知道盐值，就能私下证明这个签名对应的是某个特定的下一个输出点；但从公开信息看，网络并不知道下一个输出点是什么。

我认为客户端必须保存追溯到最初生成的币的全部历史。付款人除了要向接收方发送数据，还得继续与网络通信，把输出点标记为已花费，并确认这次花费是第一次花费。也许数据传输可以用电子邮件附件来完成。

客户端必须保存全部历史这一点削弱了隐私方面的好处。经手大量资金的人仍然会看到大量交易历史。由于历史会向后回溯式地扩散开，他们最终可能看到大部分历史。可以把面额划分得更细来限制扩散，但经手大量资金的商家最终可能还是会看到很多历史。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Still thinking this idea through...

The only job the network needs to do is to tell whether a spend of an outpoint is the first or not.

If we're willing to have clients keep the history for their own money, then some of the information may not need to be stored by the network, such as:

- the value

- the association of inpoints and outpoints in one transaction

The network would track a bunch of independent outpoints.  It doesn't know what transactions or amounts they belong to.  A client can find out if an outpoint has been spent, and it can submit a satisfying inpoint to mark it spent.  The network keeps the outpoint and the first valid inpoint that proves it spent.  The inpoint signs a hash of its associated next outpoint and a salt, so it can privately be shown that the signature signs a particular next outpoint if you know the salt, but publicly the network doesn't know what the next outpoint is.

I believe the clients would have to keep the entire history back to the original generated coins.  Someone sending a payment would have to send data to the recipient, as well as still communicating with the network to mark outpoints spent and check that the spend is the first spend.  Maybe the data transfer could be done as an e-mail attachment.

The fact that clients have to keep the entire history reduces the privacy benefit.  Someone handling a lot of money still gets to see a lot of transaction history.  The way it retrospectively fans out, they might end up seeing a majority of the history.  Denominations could be made granular to limit fan-out, but a business handling a lot of money might still end up seeing a lot of the history.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=770.msg8798#msg8798>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/342/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Not a suggestion", BitcoinTalk, August 11, 2010. <https://bitcointalk.org/index.php?topic=770.msg8798#msg8798>
- **引用译文**：中本聪：《回复：不算建议》，BitcoinTalk 论坛，2010 年 8 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/342-re-not-a-suggestion.md>

---

[← 上一帖](341-re-compile-error-in-svn-r127.md) · [返回帖文索引](README.md) · [下一帖 →](343-re-lost-large-number-of-bitcoins.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
