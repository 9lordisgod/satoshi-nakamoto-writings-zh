# 回复：转载：比特币的成熟期

> **原文标题**：Re: Repost: Bitcoin Maturation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-11-22 18:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=6.msg31#msg31> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/8/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/3/#2> |
| 主题帖 | 比特币的成熟期（topic 6）· [本项目中该主题帖的首帖](006-repost-bitcoin-maturation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=6.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/3/) |

---

## 译文

在你尝试生成一枚币（一个区块）的过程中，以及它被成功生成的那一刻，有网络连接是很重要的。

1）生成期间——也就是状态栏显示"Generating"（正在生成）、你在用 CPU 寻找工作量证明（proof-of-work）的时候——你必须持续与网络保持联系，以接收最新的区块。如果你的区块没有链接到最新的区块，它可能不会被接受。

2）当你成功生成一个区块时，它会立即被广播到网络。其他节点必须收到它并链接到它上面，它才会被接受为新的最新区块。

不妨把这想象成一种协作造链的努力。你要加上一环，就得先找到链当前的末端。如果你找到最后一环之后，离开一个小时去打造自己的那一环，回来后把它接到一小时前还是末端的那一环上，而别人在此期间可能已经加了好几环，他们就不会愿意用你这一环——它如今是从链条中间分叉出去的。

区块创建出来之后，有 120 个区块的成熟期，为的是在该区块可以被花费之前，绝对确保它已属于主链。在这段时间里，你的节点对这个区块什么都不用做，只是等着其他区块被加到你的区块之后。这段时间你不必在线。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's important to have network connectivity while you're trying to generate a coin (block) and at the moment it is successfully generated.

1) During generation (when the status bar says "Generating" and you're using CPU to find a proof-of-work), you must constantly keep in contact with the network to receive the latest block. If your block does not link to the latest block, it may not be accepted.

2) When you successfully generate a block, it is immediately broadcast to the network.  Other nodes must receive it and link to it for it to be accepted as the new latest block.

Think of it as a cooperative effort to make a chain.  When you add a link, you must first find the current end of the chain.  If you were to locate the last link, then go off for an hour and forge your link, come back and link it to the link that was the end an hour ago, others may have added several links since then and they're not going to want to use your link that now branches off the middle.

After a block is created, the maturation time of 120 blocks is to make absolutely sure the block is part of the main chain before it can be spent.  Your node isn't doing anything with the block during that time, just waiting for other blocks to be added after yours.  You don't have to be online during that time.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=6.msg31#msg31>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/8/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Repost: Bitcoin Maturation", BitcoinTalk, November 22, 2009. <https://bitcointalk.org/index.php?topic=6.msg31#msg31>
- **引用译文**：中本聪：《回复：转载：比特币的成熟期》，BitcoinTalk 论坛，2009 年 11 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-11/008-re-repost-bitcoin-maturation.md>

---

[← 上一帖](007-repost-request-make-this-anonymous.md) · [返回帖文索引](README.md) · [下一帖 →](009-re-repost-request-make-this-anonymous.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
