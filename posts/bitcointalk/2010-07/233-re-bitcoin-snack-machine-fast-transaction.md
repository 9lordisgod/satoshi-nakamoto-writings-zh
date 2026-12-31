# 回复：比特币零食售货机（快速交易问题）

> **原文标题**：Re: Bitcoin snack machine (fast transaction problem)  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-17 22:29 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=423.msg3819#msg3819> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/233/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/114/#19> |
| 主题帖 | 比特币零食售货机（快速交易问题）（topic 423）· [本项目中该主题帖的首帖](233-re-bitcoin-snack-machine-fast-transaction.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=423.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/114/) |

---

## 译文

我相信一家支付处理公司可以把“快速分发交易”作为一种服务来提供，在大约 10 秒或更短的时间里完成足够好的检查。

网络节点只接受它们最先收到的那一版交易，纳入自己正在尝试生成的区块。当你广播一笔交易时，如果有人同时广播了一笔双重支付（double-spend），双方就是在赛跑，看谁先传播到最多的节点。谁哪怕只有一点点的先发优势，就会在网络里以几何级数扩散得更快，抢下大多数节点。

一个粗略的估算示例：

1         0

4         1

16        4

64        16

80%      20%

所以，一笔双重支付哪怕只要多等一秒钟，就会处于巨大的劣势。

支付处理商与许多节点都建有连接。收到一笔交易后，它立刻把它广播出去，同时监控网络里有没有双重支付出现。如果它那众多的监听节点中有任何一个收到了双重支付，它就会发出警报，说这笔交易有问题。一笔被双重支付的交易，不可能传播得很远还听不到任何一个监听节点的耳朵。双重支付者只能等到监听阶段结束再动手，但到那时候，支付处理商的广播已经到达了大多数节点，或者在传播上遥遥领先，让双重支付者根本没希望再抢到剩余节点中可观的份额。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I believe it'll be possible for a payment processing company to provide as a service the rapid distribution of transactions with good-enough checking in something like 10 seconds or less.

The network nodes only accept the first version of a transaction they receive to incorporate into the block they're trying to generate.  When you broadcast a transaction, if someone else broadcasts a double-spend at the same time, it's a race to propagate to the most nodes first.  If one has a slight head start, it'll geometrically spread through the network faster and get most of the nodes.

A rough back-of-the-envelope example:

1         0

4         1

16        4

64        16

80%      20%

So if a double-spend has to wait even a second, it has a huge disadvantage.

The payment processor has connections with many nodes.  When it gets a transaction, it blasts it out, and at the same time monitors the network for double-spends.  If it receives a double-spend on any of its many listening nodes, then it alerts that the transaction is bad.  A double-spent transaction wouldn't get very far without one of the listeners hearing it.  The double-spender would have to wait until the listening phase is over, but by then, the payment processor's broadcast has reached most nodes, or is so far ahead in propagating that the double-spender has no hope of grabbing a significant percentage of the remaining nodes.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=423.msg3819#msg3819>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/233/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin snack machine (fast transaction problem)", BitcoinTalk, July 17, 2010. <https://bitcointalk.org/index.php?topic=423.msg3819#msg3819>
- **引用译文**：中本聪：《回复：比特币零食售货机（快速交易问题）》，BitcoinTalk 论坛，2010 年 7 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/233-re-bitcoin-snack-machine-fast-transaction.md>

---

[← 上一帖](232-bitcoin-0-3-2-released.md) · [返回帖文索引](README.md) · [下一帖 →](234-re-assertion-failure-ubuntu-lucid.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
