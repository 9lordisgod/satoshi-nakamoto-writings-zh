# 回复：发送比特币时 Bitcoin 崩溃

> **原文标题**：Re: Bitcoin crash when sending coins  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-01-27 21:52 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=27.msg156#msg156> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/32/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/16/#2> |
| 主题帖 | 发送比特币时 Bitcoin 崩溃（topic 27）· [本项目中该主题帖的首帖](032-re-bitcoin-crash-when-sending-coins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=27.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/16/) |

---

## 译文

把钱包文件到处复制就会出现这种事。如果你把钱包文件复制到第二台电脑上，那么两台电脑都会认为钱包里的钱是自己的。如果其中一台花掉了其中一些，另一台并不知道那些币已经花掉了，还会试图再花一遍，你就会撞上你遇到的这个错误。

既然已经清楚这是一个关键的错误信息，它应该改成更像这样：“钱看起来已经被花掉了……如果你在另一台电脑上用过钱包文件的副本，就可能发生这种情况。”

你可以移动或备份钱包文件，但它只能有一条“流转脉络”（lineage），并且同一时间只能在一个地方使用。每当你把钱从它转出去，就不能再使用它之前的任何副本了。

这引出了一个好问题。如果恢复的备份可能是你花掉某些币之前的，我们就需要加一个重新同步（resync）的功能，去发现哪些币已经被花掉。这不难做，只是一直没实现。我会把它加进清单。这样一来，它大多能把局面修复好，而不是给出那个错误信息。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That is what happens if you copy wallet files around.  If you copy your wallet file to a second computer, then they both think the money in the wallet is theirs.  If one spends any of it, the other doesn't know those coins are already spent and would try to spend them again, and that's the error you would hit.

Now that it's clear this is a key error message, it ought to be something more like "the money appears to be already spent...  this could happen if you used a copy of your wallet file on another computer."

You can move or backup your wallet file, but it needs to have only one "lineage" and only used in one place at a time.  Any time you transfer money out of it, then you must no longer use any previous copies.

This brings up a good point.  In the case of restoring a backup that may be from before you spent some coins, we need to add functionality to resync it to discover which coins have already been spent.  This would not be hard to do, it just hasn't been implemented yet.  I'll add it to the list.  This would make it mostly repair the situation instead of giving that error message.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=27.msg156#msg156>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/32/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin crash when sending coins", BitcoinTalk, January 27, 2010. <https://bitcointalk.org/index.php?topic=27.msg156#msg156>
- **引用译文**：中本聪：《回复：发送比特币时 Bitcoin 崩溃》，BitcoinTalk 论坛，2010 年 1 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-01/032-re-bitcoin-crash-when-sending-coins.md>

---

[← 上一帖](031-re-tor-and-i2p.md) · [返回帖文索引](README.md) · [下一帖 →](033-re-a-newb-s-test-anyone-want-to-buy-a-picture.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
