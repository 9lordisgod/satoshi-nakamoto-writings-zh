# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-09 16:31 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014838.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/8/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014838> |
| 回复对象 | Satoshi Nakamoto，2008-11-09 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014833)） |

---

## 译文

James A. Donald 写道：

> 好，假设一个节点把一批交易纳入它的工作量证明（proof-of-work），全部都是诚实合法的单次花费；另一个节点把另一批不同的交易纳入它的工作量证明，同样全部都是诚实合法的单次花费；而两份工作量证明是在差不多相同的时间生成的。
>
> 那么接下来会发生什么？

双方都会广播自己的区块。所有节点都会收到并把两个区块都保留下来，但只在先收到的那一个上工作。我们不妨假设恰好各有一半节点先收到其中一个。

用不了多久，所有交易都会传播完毕，每个人手里都有完整的交易集合。在两边工作的节点会设法把各自这边缺少的交易补上。当下一个工作量证明被找到时，无论那个节点此前是在哪个区块上工作，那条分支就会变得更长，平局就此打破。无论哪一边胜出，新区块都会包含另一半交易，所以无论哪种情况，这条分支都会包含全部交易。即使万一分叉连续发生了两次，第二次分叉的两边也终归都会包含完整的交易集合。

交易不得不多等一两个周期才能进入区块，这不算什么问题。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

James A. Donald wrote:

> OK, suppose one node incorporates a bunch of transactions in its proof of work, all of them honest legitimate single spends and another node incorporates a different bunch of transactions in its proof of work, all of them equally honest legitimate single spends, and both proofs are generated at about the same time.
>
> What happens then?

They both broadcast their blocks.  All nodes receive them and keep both, but only work on the one they received first.  We'll suppose exactly half received one first, half the other.

In a short time, all the transactions will finish propagating so that everyone has the full set.  The nodes working on each side will be trying to add the transactions that are missing from their side.  When the next proof-of-work is found, whichever previous block that node was working on, that branch becomes longer and the tie is broken.  Whichever side it is, the new block will contain the other half of the transactions, so in either case, the branch will contain all transactions.  Even in the unlikely event that a split happened twice in a row, both sides of the second split would contain the full set of transactions anyway.

It's not a problem if transactions have to wait one or a few extra cycles to get into a block.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014838.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/8/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 9, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014838.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/008-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](007-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](009-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
