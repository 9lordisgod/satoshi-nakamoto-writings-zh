# 回复：优先处理的交易与交易费

> **原文标题**：Re: Prioritized transactions, and tx fees  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-30 18:11 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1314.msg14732#msg14732> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/468/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/228/#4> |
| 主题帖 | 优先处理的交易与交易费（topic 1314）· [本项目中该主题帖的首帖](468-re-prioritized-transactions-and-tx-fees.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1314.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/228/) |

---

## 译文

随着区块被填满，交易费要求会逐级上调：

&lt;50KB 免费

50KB 0.01

250KB 0.02

333KB 0.03

375KB 0.04

以此类推

这是典型的定价机制。头 50KB 卖完后，价格上调到 0.01；250KB 卖出后，涨到 0.02。到了某个价位，只要你愿意出价比其他客户高，几乎总能挤进去。

只要附上最低的 0.01，效果就很好了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It ramps up the fee requirement as the block fills up:

&lt;50KB  free

50KB   0.01

250KB  0.02

333KB  0.03

375KB  0.04

etc.

It's a typical pricing mechanism.  After the first 50KB sells out, the price is raised to 0.01.  After 250KB is sold, it goes up to 0.02.  At some price, you can pretty much always get in if you're willing to outbid the other customers.

Just including the minimum 0.01 goes a long way.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1314.msg14732#msg14732>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/468/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Prioritized transactions, and tx fees", BitcoinTalk, September 30, 2010. <https://bitcointalk.org/index.php?topic=1314.msg14732#msg14732>
- **引用译文**：中本聪：《回复：优先处理的交易与交易费》，BitcoinTalk 论坛，2010 年 9 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/468-re-prioritized-transactions-and-tx-fees.md>

---

[← 上一帖](467-re-bitcoin-wikipedia-page-deleted.md) · [返回帖文索引](README.md) · [下一帖 →](469-re-prioritized-transactions-and-tx-fees.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
