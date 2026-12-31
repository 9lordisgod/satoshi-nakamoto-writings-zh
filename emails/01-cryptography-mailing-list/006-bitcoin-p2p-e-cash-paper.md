# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-09 01:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014832.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/6/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014832> |
| 回复对象 | Hal Finney，2008-11-07 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014827)） |

---

## 译文

Hal Finney 写道：

> 论文中提到，如果一笔广播出去的交易没有到达所有节点也没有关系，因为它用不了多久就会进入区块链。这是怎么发生的呢——假如创建“下一个”区块的节点（第一个找到 hashcash 碰撞的节点）没有听到这笔交易，随后又有几个区块被同样没听到这笔交易的节点加入进来，那会怎样？所有听到过这笔交易的节点，是否会把这笔交易一直保留在手，盼着自己哪天足够幸运、成为找到下一个碰撞的那一个，好把它并入区块？

对，节点会把交易保留在工作集中，直到它们进入区块。如果一笔交易到达了 90% 的节点，那么每次发现新区块时，它就有 90% 的概率被包含在内。

> 再举个例子，如果一个节点同时保留着两条或更多条链，等待看哪条增长得最快，而此时一个属于链 A 的区块到来，其中会包含对链 B 中某枚币的双重支付（double-spending），这种情况会被检查吗？（如果有人双重支付，而两组不同的节点分别听到了同一枚币的两笔不同交易，就可能出现这种情况。）

这不需要专门检查。无论哪个分支最终领先，其中的交易就成为有效的那笔，另一笔则无效。如果有人试图这样双重支付，有且只有一笔花费会成为有效的，其余的都无效。

交易的接收方通常需要把交易保留大约一小时或更久，给这类可能性留出化解的时间。他们仍然可以立即把币再次花出去，但在采取发货之类的行动之前应该先等一等。

> 我也不太明白，一个能够集结起超过所有诚实参与者算力（computing power）的强大攻击者，究竟是如何实现双重支付或撤销交易的。我看到他可以创建新区块并把它们加上去构成最长链，但他怎么能抹掉或添加链中的旧交易呢？当攻击者发出他的新区块时，难道没有一致性检查可供诚实节点执行，以确保没有任何东西被抹掉吗？多解释一下这种攻击会很有帮助，以便权衡攻击者从中能捞到多少好处，与老老实实用自己的算力去铸造新币相比又如何。

攻击者并不是把区块加到末尾。他必须回过头去，重做他的交易所在的那个区块以及它之后的所有区块，还要重做在他重做期间网络不断追加到末尾的任何新区块。他是在改写历史。一旦他的分支更长，它就成为新的有效分支。

这触及了一个关键点。即使在场的每个人都看到这些把戏正在上演，也没有办法利用这一事实。

必须严格地把最长链始终视为有效的那条。在场的节点也许记得某条分支先出现、后来被另一条取代，但他们没有办法让不在场的人相信这一点。我们不能让节点分成几派：一派死守他们认为是第一个出现的分支，另一派先看到的是另一条分支，还有一些人加入得晚、根本没见过当时发生了什么。必须由基于算力的工作量证明（proof-of-work）投票说了算。要让所有人保持一致的唯一办法，就是无条件地相信最长链永远是有效的。

> 至于花费交易，一枚币的接收方需要执行哪些检查？她是否需要回溯这枚币的全部转账历史，确认清单上的每一笔交易都确实链接进了“时间戳”区块链？还是只需要检查最新一笔？

接收方只需要把验证回溯到区块链中足够靠前的深度即可，这通常只需要 2 笔交易的深度。在此之前的所有交易都可以丢弃。

> 时间戳节点会检查交易吗？比如确认一枚币的上一笔交易在链中，从而强制执行“链中所有交易都代表有效的币”这条规则？

对，正是如此。节点收到区块时，会对照区块里的先前交易，检查其中每一笔交易的签名。区块只能包含那些依赖于先前区块或同一区块中有效交易的交易。交易 C 可以依赖同一区块里的交易 B，而 B 又依赖更早区块里的交易 A。

> 抱歉问了这么多问题，但正如我所说，这确实是一个非常有前景、也非常原创的想法，我期待看到这个概念如何进一步发展。如果能有一份更面向过程的描述会很有帮助：包括各类对象（币、区块、交易）的数据结构的具体细节、消息中所包含的数据，以及对这个系统中会发生的各类事件的处理流程的算法描述。你提到你正在做实现，但我认为，下一步如果能有一份更正式的文字描述，会很有帮助。

感谢你提出这些问题。其实我的顺序是反过来的。我得先把所有代码写完，才能说服自己每个问题都能解决，然后才写了论文。我想我能比写出详细的规范说明书更早发布代码。在你自行填补空白的地方，你的大多数假设都已经是对的。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Hal Finney wrote:

> it is mentioned that if a broadcast transaction does not reach all nodes, it is OK, as it will get into the block chain before long. How does this happen - what if the node that creates the "next" block (the first node to find the hashcash collision) did not hear about the transaction, and then a few more blocks get added also by nodes that did not hear about that transaction? Do all the nodes that did hear it keep that transaction around, hoping to incorporate it into a block once they get lucky enough to be the one which finds the next collision?

Right, nodes keep transactions in their working set until they get into a block.  If a transaction reaches 90% of nodes, then each time a new block is found, it has a 90% chance of being in it.

> Or for example, what if a node is keeping two or more chains around as it waits to see which grows fastest, and a block comes in for chain A which would include a double-spend of a coin that is in chain B? Is that checked for or not? (This might happen if someone double-spent and two different sets of nodes heard about the two different transactions with the same coin.)

That does not need to be checked for.  The transaction in whichever branch ends up getting ahead becomes the valid one, the other is invalid.  If someone tries to double spend like that, one and only one spend will always become valid, the others invalid.

Receivers of transactions will normally need to hold transactions for perhaps an hour or more to allow time for this kind of possibility to be resolved.  They can still re-spend the coins immediately, but they should wait before taking an action such as shipping goods.

> I also don't understand exactly how double-spending, or cancelling transactions, is accomplished by a superior attacker who is able to muster more computing power than all the honest participants. I see that he can create new blocks and add them to create the longest chain, but how can he erase or add old transactions in the chain? As the attacker sends out his new blocks, aren't there consistency checks which honest nodes can perform, to make sure that nothing got erased? More explanation of this attack would be helpful, in order to judge the gains to an attacker from this, versus simply using his computing power to mint new coins honestly.

The attacker isn't adding blocks to the end.  He has to go back and redo the block his transaction is in and all the blocks after it, as well as any new blocks the network keeps adding to the end while he's doing that.  He's rewriting history.  Once his branch is longer, it becomes the new valid one.

This touches on a key point.  Even though everyone present may see the shenanigans going on, there's no way to take advantage of that fact.

It is strictly necessary that the longest chain is always considered the valid one.  Nodes that were present may remember that one branch was there first and got replaced by another, but there would be no way for them to convince those who were not present of this.  We can't have subfactions of nodes that cling to one branch that they think was first, others that saw another branch first, and others that joined later and never saw what happened.  The CPU power proof-of-work vote must have the final say.  The only way for everyone to stay on the same page is to believe that the longest chain is always the valid one, no matter what.

> As far as the spending transactions, what checks does the recipient of a coin have to perform? Does she need to go back through the coin's entire history of transfers, and make sure that every transaction on the list is indeed linked into the "timestamp" block chain? Or can she just do the latest one?

The recipient just needs to verify it back to a depth that is sufficiently far back in the block chain, which will often only require a depth of 2 transactions.  All transactions before that can be discarded.

> Do the timestamp nodes check transactions, making sure that the previous transaction on a coin is in the chain, thereby enforcing the rule that all transactions in the chain represent valid coins?

Right, exactly.  When a node receives a block, it checks the signatures of every transaction in it against previous transactions in blocks.  Blocks can only contain transactions that depend on valid transactions in previous blocks or the same block.  Transaction C could depend on transaction B in the same block and B depends on transaction A in an earlier block.

> Sorry about all the questions, but as I said this does seem to be a very promising and original idea, and I am looking forward to seeing how the concept is further developed. It would be helpful to see a more process oriented description of the idea, with concrete details of the data structures for the various objects (coins, blocks, transactions), the data which is included in messages, and algorithmic descriptions of the procedures for handling the various events which would occur in this system. You mentioned that you are working on an implementation, but I think a more formal, text description of the system would be a helpful next step.

I appreciate your questions.  I actually did this kind of backwards.  I had to write all the code before I could convince myself that I could solve every problem, then I wrote the paper.  I think I will be able to release the code sooner than I could write a detailed spec.  You're already right about most of your assumptions where you filled in the blanks.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014832.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/6/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 9, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014832.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/006-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](005-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](007-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
