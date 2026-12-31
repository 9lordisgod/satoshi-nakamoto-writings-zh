# 转载：比特币的成熟期

> **原文标题**：Repost: Bitcoin Maturation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-11-22 18:31 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=6.msg29#msg29> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/6/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/3/#1> |
| 主题帖 | 比特币的成熟期（topic 6）· [本项目中该主题帖的首帖](006-repost-bitcoin-maturation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=6.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/3/) |

---

## 译文

--------------------

bitcoinbitcoin:

比特币的成熟期

发表时间：Thu 01 of Oct, 2009（14:12 UTC）

从用户的角度看，比特币的成熟过程可以分解为 8 个阶段。

1. 你第一次点击 Generate Coins（生成比特币）时发生的那次初始网络交易。

2. 从那次初始网络交易起，到比特币条目即将出现在 All Transactions（所有交易）列表里为止，中间的这段时间。

3. 比特币条目从 All Transaction 字段之外移入其中的变化。

4. 从比特币出现在 All Transfers 列表，到 Description（描述）即将变成 Generated (50.00 matures in x more blocks)（已生成，50.00 还需 x 个区块才能成熟）为止，中间的这段时间。

5. Description 变成 Generated (50.00 matures in x more blocks) 的变化。

6. 从 Description 显示 Generated (50.00 matures in x more blocks)，到它即将变成 Generated 为止，中间的这段时间。

7. Description 变成 Generated 的变化。

8. Description 已经变成 Generated 之后的那段时间。

哪些阶段需要网络连接、大量的本地 CPU 占用和 / 或大量的远程 CPU 占用？这些阶段有没有名称？

--------------------

sirius-m:

回复：比特币的成熟期

发表时间：Thu 22 of Oct, 2009（02:36 UTC）

据我所知，点击 Generate Coins 时并没有什么网络交易——你的计算机只是开始计算下一个工作量证明（proof-of-work）。生成比特币的时候，CPU 占用率是 100%。

在这个例子里，当你广播关于你所创建的工作量证明区块（正是它使你有权获得新币）的信息时，就会用到网络连接。要成功生成比特币，需要持续的网络连接，这样当有人抢在你之前拿到当前区块时，你才能马上开始投入下一个区块的工作。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

--------------------

bitcoinbitcoin:

Bitcoin Maturation

Posted:Thu 01 of Oct, 2009 (14:12 UTC)

From the user's perspective the bitcoin maturation process can be broken down into 8 stages.

1. The initial network transaction that occurs when you first click Generate Coins.

2. The time between that initial network transaction and when the bitcoin entry is ready to appear in the All Transactions list.

3. The change of the bitcoin entry from outside the All Transaction field to inside it.

4. The time between when the bitcoin appears in the All Transfers list and when the Description is ready to change to Generated (50.00 matures in x more blocks).

5. The change of the Description to Generated (50.00 matures in x more blocks).

6. The time between when the Description says Generated (50.00 matures in x more blocks) to when it is ready to change to Generated.

7 The change of the Description to Generated.

8. The time after the Description has changed to Generated.

Which stages require network connectivity, significant local CPU usage and or significant remote CPU usage? Do any of these stages have names?

--------------------

sirius-m:

Re: Bitcoin Maturation

Posted:Thu 22 of Oct, 2009 (02:36 UTC)

As far as I know, there's no network transaction when you click Generate Coins - your computer just starts calculating the next proof-of-work.  The CPU usage is 100% when you're generating coins.

In this example, the network connection is used when you broadcast the information about the proof-of-work block you've created (that which entitles you to the new coin). Generating coins successfully requires constant connectivity, so that you can start working on the next block when someone gets the current block before you.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=6.msg29#msg29>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/6/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Repost: Bitcoin Maturation", BitcoinTalk, November 22, 2009. <https://bitcointalk.org/index.php?topic=6.msg29#msg29>
- **引用译文**：中本聪：《转载：比特币的成熟期》，BitcoinTalk 论坛，2009 年 11 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-11/006-repost-bitcoin-maturation.md>

---

[← 上一帖](005-welcome-to-the-new-bitcoin-forum.md) · [返回帖文索引](README.md) · [下一帖 →](007-repost-request-make-this-anonymous.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
