# 区块数减 1

> **原文标题**：blocks minus 1  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 15:59 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=837.msg9757#msg9757> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/390/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/190/#1> |
| 主题帖 | 区块数减 1（topic 837）· [本项目中该主题帖的首帖](390-blocks-minus-1.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=837.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/190/) |

---

## 译文

我想把状态栏里显示的区块数减 1。这样第一次加载程序时会显示 0 个区块，而不是 1 个：

"0 connections    0 blocks     0 transactions"

这个数字一直都是 "nBestHeight + 1"，因为它把创世区块（genesis block）也算进去了。严格说来，创世区块确实是一个区块。它是你一开始就自带的、硬编码在程序里的区块。你不可能*没有*创世区块。或许可以把它想成一枚基准币，其他币都拿它来衡量。而大家想看的区块数，其实是自己下载到的区块数量。

主要的好处是，区块数将等于当前最佳区块的区块号。如果区块数是 10，那么你拥有的最高区块号就是 10。这意味着你有区块 10，而没有区块 11。

这能减少我们在这里碰到的那种困惑：

**[引用 kencausey 的发言（August 15, 2010, 11:45:26 PM）](https://bitcointalk.org/index.php?topic=823.msg9588#msg9588)**

> **[引用 davidonpda 的发言（August 15, 2010, 11:31:37 PM）](https://bitcointalk.org/index.php?topic=823.msg9580#msg9580)**
>
> > ……它现在已经在区块 74638 上了。我猜这意味着那个区块现在是好的了吧？

> 我自己在这上面也有点糊涂，后来在 #bitcoin-dev 里得到了澄清：

> 坏块是 74638 号，最后一个好块是 74637 号。编号从 0 开始，所以当你的客户端显示有 74638 个区块时，意思是你手里最多到区块号 74637，也就是最后一个好块。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I'd like to reduce the number of blocks displayed in the status bar by 1.   When you first load the program, it'll display 0 blocks instead of 1:

"0 connections    0 blocks     0 transactions"

It's always been "nBestHeight + 1" because it's counting the genesis block.  Technically, yes, the genesis block is a block.  It's a hardcoded block that you start out with.  You can't *not* have the genesis block.  Maybe think of it as a reference coin that you measure other coins against.  The block count people are looking for is the number of blocks they've downloaded.

The main benefit is that blocks will be equal to the block number of the current best block.  If blocks is 10, then the highest block number you have is 10.  It means you have block 10 and you don't have block 11.

It would reduce the confusion we had here:

**[Quote from: kencausey on August 15, 2010, 11:45:26 PM](https://bitcointalk.org/index.php?topic=823.msg9588#msg9588)**

> **[Quote from: davidonpda on August 15, 2010, 11:31:37 PM](https://bitcointalk.org/index.php?topic=823.msg9580#msg9580)**
>
> > ... It already is on block 74638. I assume that means that block is now a good one?
>
> I had some confusion on this myself and got clarification in #bitcoin-dev:
>
> The bad block was number 74638, the last good one was 74637.  The numbers start at 0, so when your client shows there are 74638 blocks then that means you have up to block number 74637, the last good one.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=837.msg9757#msg9757>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/390/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "blocks minus 1", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=837.msg9757#msg9757>
- **引用译文**：中本聪：《区块数减 1》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/390-blocks-minus-1.md>

---

[← 上一帖](389-re-automatic-block-validation.md) · [返回帖文索引](README.md) · [下一帖 →](391-re-blocks-minus-1.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
