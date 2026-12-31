# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-09 03:09 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014833.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/7/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014833> |
| 回复对象 | Satoshi Nakamoto，2008-11-06 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014823)） |

---

## 译文

James A. Donald 写道：

> 核心概念是：由大量实体来保存关于谁拥有哪些比特币的完整且一致的信息。
>
> 但保持一致是很棘手的事。我不清楚，当一个人向某一个维护者报告一笔交易、而另一个人向另一个维护者传送另一笔交易时，会发生什么。一笔交易在被纳入所有过去交易的全球共享视图之前，无法知道它是否有效；而且只有经过一段时间、许多新交易已经到来之后，人们才能知道所有过去交易的全球共享视图确实是全球共享的。
>
> 你是已经解释过该怎么做到这一点、而我没能领会，还是你确信这事能做成、只是对细节说得有些含糊？

工作量证明（proof-of-work）链就是同步问题的解决方案，也是不必信任任何人就能知道全球共享视图是什么的办法。

一笔交易会迅速传播到整个网络，所以如果同一交易的两个版本在接近的时间被报告，抢先一步的那一版就有很大优势率先到达更多节点。节点只会接受自己最先看到的那一笔，拒收随后到达的第二笔，因此较早的那笔交易会有多得多的节点在努力把它纳入下一个工作量证明。实际上，每个节点都在通过把交易纳入自己的工作量证明，为“自己先看到的是哪笔交易”这一观点投票。

如果两笔交易确实在同一时刻到达、打成了平局，那就要看哪一笔先进入工作量证明，凭运气定夺，而这也就决定了哪一笔有效。

当某个节点找到工作量证明后，新区块会传播到整个网络，所有人都把它加到链上，并开始在它后面的下一个区块上工作。任何持有另一笔交易的节点都会停止试图把它纳入区块，因为按照已被接受的链，它现在已经是无效的了。

工作量证明链本身就是不证自明的证据，证明它来自全球共享视图。只有网络中的多数合力，才有足够的算力（CPU power）来生成这样一条困难的工作量证明链。任何用户在收到工作量证明链时，都能看到网络中的多数认可了什么。一笔交易一旦被哈希进链中往前数几个环节的链接，它就被牢牢刻进了全球历史。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

James A. Donald wrote:

> The core concept is that lots of entities keep complete and consistent information as to who owns which bitcoins.
>
> But maintaining consistency is tricky. It is not clear to me what happens when someone reports one transaction to one maintainer, and someone else transports another transaction to another maintainer. The transaction cannot be known to be valid until it has been incorporated into a globally shared view of all past transactions, and no one can know that a globally shared view of all past transactions is globally shared until after some time has passed, and after many new transactions have arrived.
>
> Did you explain how to do this, and it just passed over my head, or were you confident it could be done, and a bit vague as to the details?

The proof-of-work chain is the solution to the synchronisation problem, and to knowing what the globally shared view is without having to trust anyone.

A transaction will quickly propagate throughout the network, so if two versions of the same transaction were reported at close to the same time, the one with the head start would have a big advantage in reaching many more nodes first.  Nodes will only accept the first one they see, refusing the second one to arrive, so the earlier transaction would have many more nodes working on incorporating it into the next proof-of-work.  In effect, each node votes for its viewpoint of which transaction it saw first by including it in its proof-of-work effort.

If the transactions did come at exactly the same time and there was an even split, it's a toss up based on which gets into a proof-of-work first, and that decides which is valid.

When a node finds a proof-of-work, the new block is propagated throughout the network and everyone adds it to the chain and starts working on the next block after it.  Any nodes that had the other transaction will stop trying to include it in a block, since it's now invalid according to the accepted chain.

The proof-of-work chain is itself self-evident proof that it came from the globally shared view.  Only the majority of the network together has enough CPU power to generate such a difficult chain of proof-of-work.  Any user, upon receiving the proof-of-work chain, can see what the majority of the network has approved.  Once a transaction is hashed into a link that's a few links back in the chain, it is firmly etched into the global history.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014833.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/7/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 9, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014833.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/007-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](006-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](008-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
