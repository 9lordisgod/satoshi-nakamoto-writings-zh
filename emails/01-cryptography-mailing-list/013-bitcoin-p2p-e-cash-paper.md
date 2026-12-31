# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-15 04:43 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014858.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/13/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014858> |
| 回复对象 | Ray Dillinger，2008-11-15 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014857)） |

---

## 译文

我会抓紧尽快把源代码发布出来，作为参考，帮助澄清所有这些实现方面的问题。

Ray Dillinger (Bear) 写道：

> 一枚币被花费时，买家和卖家会对一份（盲化的）交易记录做数字签名。

只有买家签名，而且并不存在盲化。

> 如果有人双重支付，这份交易记录就可以被去盲，揭露作弊者的身份。

系统不使用身份，也不依赖事后追索。靠的全是预防。

> 这是通过一种相当标准的“切分—选择”（cut-and-choose）算法完成的：买家用秘密份额回应若干挑战

没有挑战，也没有秘密份额。一笔基本交易就是你在第 2 节图中看到的样子：一个满足上一笔交易公钥的签名（来自买家），以及一个下次花费时必须被满足的新公钥（来自卖家）。

> 他们在工作过程中也可能收到与正在尝试延长的链等长的链，这些链的末尾几个“环节”与他们正在工作的链*并不*共用。对这些链，他们不予理会。

对，如果长度相等，就以保留最早收到的那条来打破平局。

> 如果它包含一笔双重支付，他们就创建一个“交易”——即双重支付的证明——把它加入自己的 A 池，广播出去，然后继续工作。

不需要那种“双重支付证明”的报告。如果同一条链上同时包含了这两笔花费，那么该区块就是无效的，会被拒绝。

区块的工作量证明（proof-of-work）不够也一样。那个区块无效，会被拒绝。没必要为它传播什么报告。每个节点自己就能看出来，并在转发之前就拒绝它。

如果有两条相互竞争的链，各自包含同一笔交易的不同版本——一条想把钱给某个人，另一条想把同样的钱给另一个人——那么裁决哪笔花费有效，正是整个工作量证明链要解决的事情。

我们不会“守着”双重支付，拉响警报去抓作弊者。我们只是裁决哪一笔花费有效。交易的接收方必须等上几个区块，确保裁决有时间完成。想作弊的人尽管随意尝试同时双重支付，他们能做到的不过是：在几个区块之内，其中一笔花费变得有效，其余的变成无效。一旦主链上已经有了某笔花费，之后的双重支付都会立即被拒绝。

即使较早的那笔花费尚未进入链中，只要它已经进入所有节点的交易池，第二笔花费就会被所有已保有第一笔花费的节点拒之门外。

> 如果新链被接受，他们就放弃添加当前的环节，把 L 池里的全部交易倒回 A 池（连同自开始工作以来收到或创建的交易），从 A 池中剔除那些已成为新链上某个环节一部分的交易记录，然后重新开始工作，尝试延长新链。

对。而且每当有新交易进来，他们都会刷新，所以 L 池几乎随时都装着 A 池里的全部内容。

> 用计算密集的数字签名算法，对包含新区块 L 的链进行签名

这是 Hashcash 风格的 SHA-256 工作量证明（partial pre-image of zero），而不是签名。

> 有没有机制能确保“链”不会仅由最快的 3、4 个节点添加的环节构成？因为一条广播出去的交易记录很可能错过那 3、4 个节点；一旦真的错过，而那些节点又持续主导这条链，这笔交易可能就永远加不进去了。

如果你把它想成计算密集的数字签名，那你想到的可能是一场看谁先完成长运算的比赛，而且总是最快的那个赢。

工作量证明是 Hashcash 风格的寻找 SHA-256 碰撞。这是一个无记忆的过程：你每秒做数百万次哈希，每一次都有很小的机会找到一个。最快的 3、4 个节点的主导地位只与其占总算力的份额成正比。任何人在任何时刻找到解的机会都与自己的算力成正比。

会有交易费（transaction fee），所以节点有动力尽可能多地接收并打包交易。当已产生的币总量达到预定上限时，节点最终将仅靠交易费获得报酬。

> 另外，向链上添加一个环节所需的工作量，应随前一周加到该链上的环节数而变化（同样是指数式地），从而使币的生成速率（进而通货膨胀）受到严格控制。

对。

> 要让这套东西可扩展，你需要币的聚合。需要存在一种“可证明”的交易：某人把十枚单枚的币注销，铸造一枚面额为十的新币，等等。

每一笔交易都是这样的交易。见第 9 节“价值的合并与拆分”。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I'll try and hurry up and release the sourcecode as soon as possible to serve as a reference to help clear up all these implementation questions.

Ray Dillinger (Bear) wrote:

> When a coin is spent, the buyer and seller digitally sign a (blinded) transaction record.

Only the buyer signs, and there's no blinding.

> If someone double spends, then the transaction record can be unblinded revealing the identity of the cheater.

Identities are not used, and there's no reliance on recourse.  It's all prevention.

> This is done via a fairly standard cut-and-choose algorithm where the buyer responds to several challenges with secret shares

No challenges or secret shares.  A basic transaction is just what you see in the figure in section 2.  A signature (of the buyer) satisfying the public key of the previous transaction, and a new public key (of the seller) that must be satisfied to spend it the next time.

> They may also receive chains as long as the one they're trying to extend while they work, in which the last few "links" are links that are *not* in common with the chain on which they're working. These they ignore.

Right, if it's equal in length, ties are broken by keeping the earliest one received.

> If it contains a double spend, then they create a "transaction" which is a proof of double spending, add it to their pool A, broadcast it, and continue work.

There's no need for reporting of "proof of double spending" like that.  If the same chain contains both spends, then the block is invalid and rejected.

Same if a block didn't have enough proof-of-work.  That block is invalid and rejected.  There's no need to circulate a report about it.  Every node could see that and reject it before relaying it.

If there are two competing chains, each containing a different version of the same transaction, with one trying to give money to one person and the other trying to give the same money to someone else, resolving which of the spends is valid is what the whole proof-of-work chain is about.

We're not "on the lookout" for double spends to sound the alarm and catch the cheater.  We merely adjudicate which one of the spends is valid.  Receivers of transactions must wait a few blocks to make sure that resolution has had time to complete.  Would be cheaters can try and simultaneously double-spend all they want, and all they accomplish is that within a few blocks, one of the spends becomes valid and the others become invalid.  Any later double-spends are immediately rejected once there's already a spend in the main chain.

Even if an earlier spend wasn't in the chain yet, if it was already in all the nodes' pools, then the second spend would be turned away by all those nodes that already have the first spend.

> If the new chain is accepted, then they give up on adding their current link, dump all the transactions from pool L back into pool A (along with transactions they've received or created since starting work), eliminate from pool A those transaction records which are already part of a link in the new chain, and start work again trying to extend the new chain.

Right.  They also refresh whenever a new transaction comes in, so L pretty much contains everything in A all the time.

> CPU-intensive digital signature algorithm to sign the chain including the new block L.

It's a Hashcash style SHA-256 proof-of-work (partial pre-image of zero), not a signature.

> Is there a mechanism to make sure that the "chain" does not consist solely of links added by just the 3 or 4 fastest nodes? 'Cause a broadcast transaction record could easily miss those 3 or 4 nodes and if it does, and those nodes continue to dominate the chain, the transaction might never get added.

If you're thinking of it as a CPU-intensive digital signing, then you may be thinking of a race to finish a long operation first and the fastest always winning.

The proof-of-work is a Hashcash style SHA-256 collision finding.  It's a memoryless process where you do millions of hashes a second, with a small chance of finding one each time.  The 3 or 4 fastest nodes' dominance would only be proportional to their share of the total CPU power.  Anyone's chance of finding a solution at any time is proportional to their CPU power.

There will be transaction fees, so nodes will have an incentive to receive and include all the transactions they can.  Nodes will eventually be compensated by transaction fees alone when the total coins created hits the pre-determined ceiling.

> Also, the work requirement for adding a link to the chain should vary (again exponentially) with the number of links added to that chain in the previous week, causing the rate of coin generation (and therefore inflation) to be strictly controlled.

Right.

> You need coin aggregation for this to scale. There needs to be a "provable" transaction where someone retires ten single coins and creates a new coin with denomination ten, etc.

Every transaction is one of these.  Section 9, Combining and Splitting Value.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014858.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/13/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 15, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014858.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/013-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](012-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](014-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
