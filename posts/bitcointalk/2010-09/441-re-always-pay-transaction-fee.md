# 回复：总是要付交易费吗？

> **原文标题**：Re: Always pay transaction fee?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-08 17:30 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=994.msg12237#msg12237> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/441/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/213/#9> |
| 主题帖 | 总是要付交易费吗？（topic 994）· [本项目中该主题帖的首帖](439-re-always-pay-transaction-fee.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=994.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/213/) |

---

## 译文

目前，是否付交易费由 -paytxfee 开关手动控制。要让软件自动检查近期区块的大小、判断是否应该付交易费，是很容易实现的。但我们离阈值还远得很，暂时用不着。反正先看看手动控制的效果如何，也是个好主意。

就算到了阈值也没什么大不了。免费交易只是要花更长时间才能进入区块。

我从大约 74000-78000 这段范围粗略统计了 4000 个区块。其中不包括区块奖励交易：

平均每区块 2 笔交易，每小时 17 笔，每天 400 笔。

每区块交易平均 428 字节，即每笔交易 214 字节。

目前的阈值是每区块 200KB，约合每区块 1000 笔交易。我认为应该降到每区块 50KB。即便如此，也还是平均每区块交易数的 100 倍以上。

阈值以后可以很容易地修改。到时候我们可以再决定调高。把阈值保持在较低水平当作断路器（circuit breaker），需要时再调高，是个好主意。如果我们现在就触及阈值，那几乎可以肯定是某种泛洪，而不是真实使用。保持较低的阈值有助于在这种情况下限制被浪费的磁盘空间。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Currently, paying a fee is controlled manually with the -paytxfee switch.  It would be very easy to make the software automatically check the size of recent blocks to see if it should pay a fee.  We're so far from reaching the threshold, we don't need that yet.  It's a good idea to see how things go with controlling it manually first anyway.

It's not a big deal if we reach the threshold.  Free transactions would just take longer to get into a block.

I did a rough tally of 4000 blocks from around 74000-78000.  This is excluding the block reward transactions:

There were average 2 transactions per block, 17 transactions per hour, 400 transactions per day.

Average transaction bytes per block was 428 bytes, or 214 bytes per transaction.

The current threshold is 200KB per block, or about 1000 transactions per block.  I think it should be lowered to 50KB per block.  That would still be more than 100 times the average transactions per block.

The threshold can easily be changed in the future.  We can decide to increase it when the time comes.  It's a good idea to keep it lower as a circuit breaker and increase it as needed.  If we hit the threshold now, it would almost certainly be some kind of flood and not actual use.  Keeping the threshold lower would help limit the amount of wasted disk space in that event.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=994.msg12237#msg12237>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/441/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Always pay transaction fee?", BitcoinTalk, September 8, 2010. <https://bitcointalk.org/index.php?topic=994.msg12237#msg12237>
- **引用译文**：中本聪：《回复：总是要付交易费吗？》，BitcoinTalk 论坛，2010 年 9 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/441-re-always-pay-transaction-fee.md>

---

[← 上一帖](440-version-0-3-12.md) · [返回帖文索引](README.md) · [下一帖 →](442-re-version-0-3-12.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
