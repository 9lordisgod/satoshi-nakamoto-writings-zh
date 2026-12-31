# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-17 17:24 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014863.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/15/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014863> |
| 回复对象 | James A. Donald，2008-11-16 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014861)） |

---

## 译文

James A. Donald 写道：

> > 幸运的是，只需要为当前的最佳分支保留一个待处理交易池（pending-transaction pool）。

>
> 这就要求我们知道——也就是说，要由一个诚实而守规矩、通信与数据存储都运转正常的对等节点（peer）来知道——当前的最佳分支是什么——

我的意思是，一个节点只需要为它所拥有的最佳分支保留待处理交易池。也就是它当前认为是最佳分支的那个分支。那正是它要拿来打包成区块的分支，交易池对它的用处也仅此而已。

> > 广播很可能会几乎完全可靠。

> 我们不能假设每条消息至少送达一次，而是必须设计一种机制，使得即便承载信息的消息经常无法送达，信息本身也最终能够到达。

我认为点对点网络的广播机制我已经解决了。

每个节点都把它所拥有的新区块和交易的哈希清单（inventory）发给邻居节点。邻居节点再请求自己还没有的条目。如果超时之后条目一直没有传过来，它们就向另一个有该条目的邻居去要。既然每一条数据最终都会为所有或大多数邻居所拥有，那么即使与其中一个节点的通信出了岔子，也可以从其他任何一个节点拿到，一个一个试过去就行。

这种“清单—请求—数据”的方案会引入一点延迟，但它能让多余的数据块不去挤占发送队列，又节省了带宽，最终对提速的帮助更大。

> 你已经有这样一个设计的提纲和提案，这是一大步进展，但魔鬼藏在细节里。

我相信在过去一年半编写它的过程中，我已经把所有这些小细节都处理过了，而且这类细节非常多。论文没有覆盖功能层面的细节，不过源代码很快就会发布。我已经把主要的文件发给了你。

（目前可来信索取，正式版很快就会发布）

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

James A. Donald wrote:

> > Fortunately, it's only necessary to keep a pending-transaction pool for the current best branch.
>
> This requires that we know, that is to say an honest well behaved peer whose communications and data storage is working well knows, what the current best branch is -

I mean a node only needs the pending-tx pool for the best branch it has.  The branch that it currently thinks is the best branch. That's the branch it'll be trying to make a block out of, which is all it needs the pool for.

> > Broadcasts will probably be almost completely reliable.
>
> Rather than assuming that each message arrives at least once, we have to make a mechanism such that the information arrives even though conveyed by messages that frequently fail to arrive.

I think I've got the peer networking broadcast mechanism covered.

Each node sends its neighbours an inventory list of hashes of the new blocks and transactions it has.  The neighbours request the items they don't have yet.  If the item never comes through after a timeout, they request it from another neighbour that had it.  Since all or most of the neighbours should eventually have each item, even if the coms get fumbled up with one, they can get it from any of the others, trying one at a time.

The inventory-request-data scheme introduces a little latency, but it ultimately helps speed more by keeping extra data blocks off the transmit queues and conserving bandwidth.

> You have an outline and proposal for such a design, which is a big step forward, but the devil is in the little details.

I believe I've worked through all those little details over the last year and a half while coding it, and there were a lot of them. The functional details are not covered in the paper, but the sourcecode is coming soon.  I sent you the main files.

(available by request at the moment, full release soon)

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014863.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/15/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 17, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014863.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/015-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](014-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](016-bitcoin-v0-1-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
