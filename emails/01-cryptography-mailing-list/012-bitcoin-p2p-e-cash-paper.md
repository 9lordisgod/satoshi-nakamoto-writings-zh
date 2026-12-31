# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-14 18:55 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014853.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/12/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014853> |
| 回复对象 | Hal Finney，2008-11-13 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014848)） |

---

## 译文

Hal Finney 写道：

> 我认为节点有必要为每条候选链单独维护一个待处理交易列表。……可能还会有人问……平均而言，一个给定的节点同一时间要跟踪多少条候选链？

所幸只需要为当前最佳分支维护一个待处理交易池。当最佳分支收到新区块时，ConnectBlock 会把该区块的交易从待处理交易池中移除。如果另一条分支变得更长，程序会对主分支一路调用 DisconnectBlock 直到分叉点，把这些区块的交易退回待处理交易池，再对新分支调用 ConnectBlock，把那些同时出现在两条分支中的交易重新吸纳回来。预计这样的重组（reorg）会很少发生、也很浅。

有了这个优化，候选分支实际上并不构成什么负担。它们只是待在磁盘上，除非哪天成了主链，否则无须理会。

> 或者像 James 早先提出的那样：如果网络广播是可靠的，但依赖一个可能很慢的泛洪算法，这对性能会有什么影响？

广播大概会几乎完全可靠。如今 TCP 传输几乎不会被丢弃，而且广播协议带有重试机制，过一会儿就能从其他节点把数据取回来。如果广播在实践中比预期慢，可能就得拉长区块之间的目标时间，以免浪费资源。我们希望区块的传播时间通常远小于生成它所需的时间，否则节点会把太多时间花在已经过时的区块上。

我打算跑一个自动化测试：让各台电脑随机互相付款，并随机丢包。

> 3. 比特币系统最终被证明对社会有用、有价值，节点运营者会觉得自己正在通过努力为世界做出有益的贡献（类似于各种“@Home”计算项目，人们自愿把自己的计算资源贡献给公益事业）。在这种情形下，在我看来，单靠朴素的利他主义就足以让网络正常运转。

如果我们能把它解释清楚，这对自由意志主义（libertarian）的观点会非常有吸引力。不过，比起文字，我更擅长写代码。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Hal Finney wrote:

> I think it is necessary that nodes keep a separate pending-transaction list associated with each candidate chain. ... One might also ask ... how many candidate chains must a given node keep track of at one time, on average?

Fortunately, it's only necessary to keep a pending-transaction pool for the current best branch.  When a new block arrives for the best branch, ConnectBlock removes the block's transactions from the pending-tx pool.  If a different branch becomes longer, it calls DisconnectBlock on the main branch down to the fork, returning the block transactions to the pending-tx pool, and calls ConnectBlock on the new branch, sopping back up any transactions that were in both branches.  It's expected that reorgs like this would be rare and shallow.

With this optimisation, candidate branches are not really any burden.  They just sit on the disk and don't require attention unless they ever become the main chain.

> Or as James raised earlier, if the network broadcast is reliable but depends on a potentially slow flooding algorithm, how does that impact performance?

Broadcasts will probably be almost completely reliable.  TCP transmissions are rarely ever dropped these days, and the broadcast protocol has a retry mechanism to get the data from other nodes after a while.  If broadcasts turn out to be slower in practice than expected, the target time between blocks may have to be increased to avoid wasting resources.  We want blocks to usually propagate in much less time than it takes to generate them, otherwise nodes would spend too much time working on obsolete blocks.

I'm planning to run an automated test with computers randomly sending payments to each other and randomly dropping packets.

> 3. The bitcoin system turns out to be socially useful and valuable, so that node operators feel that they are making a beneficial contribution to the world by their efforts (similar to the various "@Home" compute projects where people volunteer their compute resources for good causes). In this case it seems to me that simple altruism can suffice to keep the network running properly.

It's very attractive to the libertarian viewpoint if we can explain it properly.  I'm better with code than with words though.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014853.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/12/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 14, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014853.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/012-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](011-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](013-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
