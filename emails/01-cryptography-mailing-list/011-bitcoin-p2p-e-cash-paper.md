# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-13 22:56 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014849.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/11/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014849> |
| 回复对象 | James A. Donald，2008-11-13 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014847)） |

---

## 译文

James A. Donald 写道：

> 仅仅每个人都知道 X 还不够。我们还需要每个人都知道“每个人都知道 X”，并且每个人都知道“每个人都知道‘每个人都知道 X’”
>
> ——正如拜占庭将军问题（Byzantine Generals problem）中的情形，这是分布式数据处理中经典的难题。

工作量证明（proof-of-work）链正是拜占庭将军问题的一个解。我来试着在这个情境下把它重新表述一遍。

一群拜占庭将军每人有一台电脑，想通过暴力破解密码来入侵国王的 wi-fi，他们已经打探到这个密码有一定个数的字符长度。一旦他们触发网络生成一个数据包，就必须在限定时间内破解密码、闯进去抹掉日志，否则就会被发现并惹上麻烦。只有当大多数人同时发起攻击时，他们的算力（CPU power）才足以在这么快的时间内破解密码。

他们并不特别在意攻击定在什么时候，只要大家达成一致就行。他们已经决定：谁愿意谁就宣布一个时间，最先被听到的那个时间就是正式的攻击时间。问题在于网络并非即时，如果两个将军在几乎同一时刻宣布了不同的攻击时间，可能有的人先听到一个，有的人先听到另一个。

他们用工作量证明链来解决这个问题。每位将军一旦收到他最先听到的攻击时间，就让自己的电脑去解一道极其困难的工作量证明题，这道题的哈希里包含该攻击时间。这道题难到预计要他们全体同时算上 10 分钟，才会有人找到一个解。一旦某位将军找到了工作量证明，就把它广播到网络，所有人都把自己当前的工作量证明计算改为在所算的哈希中纳入这个工作量证明。如果有人原本在算别的攻击时间，也会切换到这个时间，因为它的工作量证明链现在更长。

两个小时之后，某个攻击时间应该已经由一条 12 个工作量证明组成的链完成哈希。每位将军只需验证这条工作量证明链的难度，就能估算出每小时有多少并行算力耗费在上面，并看出要在限定时间内产出这么多工作量证明，必然需要大多数电脑参与。他们必然都见到过它，因为工作量证明本身就证明他们曾在它上面工作过。如果这条工作量证明链展现出的算力足以破解密码，他们就可以放心地在约定时间发起攻击。

你问过的所有同步、分布式数据库和全局视图问题，正是靠工作量证明链来解决的。

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

James A. Donald wrote:

> It is not sufficient that everyone knows X. We also need everyone to know that everyone knows X, and that everyone knows that everyone knows that everyone knows X
>
> - which, as in the Byzantine Generals problem, is the classic hard problem of distributed data processing.

The proof-of-work chain is a solution to the Byzantine Generals' Problem.  I'll try to rephrase it in that context.

A number of Byzantine Generals each have a computer and want to attack the King's wi-fi by brute forcing the password, which they've learned is a certain number of characters in length.  Once they stimulate the network to generate a packet, they must crack the password within a limited time to break in and erase the logs, otherwise they will be discovered and get in trouble.  They only have enough CPU power to crack it fast enough if a majority of them attack at the same time.

They don't particularly care when the attack will be, just that they all agree.  It has been decided that anyone who feels like it will announce a time, and whatever time is heard first will be the official attack time.  The problem is that the network is not instantaneous, and if two generals announce different attack times at close to the same time, some may hear one first and others hear the other first.

They use a proof-of-work chain to solve the problem.  Once each general receives whatever attack time he hears first, he sets his computer to solve an extremely difficult proof-of-work problem that includes the attack time in its hash.  The proof-of-work is so difficult, it's expected to take 10 minutes of them all working at once before one of them finds a solution.  Once one of the generals finds a proof-of-work, he broadcasts it to the network, and everyone changes their current proof-of-work computation to include that proof-of-work in the hash they're working on.  If anyone was working on a different attack time, they switch to this one, because its proof-of-work chain is now longer.

After two hours, one attack time should be hashed by a chain of 12 proofs-of-work.  Every general, just by verifying the difficulty of the proof-of-work chain, can estimate how much parallel CPU power per hour was expended on it and see that it must have required the majority of the computers to produce that much proof-of-work in the allotted time.  They had to all have seen it because the proof-of-work is proof that they worked on it.  If the CPU power exhibited by the proof-of-work chain is sufficient to crack the password, they can safely attack at the agreed time.

The proof-of-work chain is how all the synchronisation, distributed database and global view problems you've asked about are solved.

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014849.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/11/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 13, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014849.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 13 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/011-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](010-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](012-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
