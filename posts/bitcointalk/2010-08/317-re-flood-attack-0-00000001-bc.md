# 回复：0.00000001 BC 的泛洪攻击

> **原文标题**：Re: Flood attack 0.00000001 BC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-04 16:25 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=287.msg7524#msg7524> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/317/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/#35> |
| 主题帖 | 0.00000001 BC 的泛洪攻击（topic 287）· [本项目中该主题帖的首帖](317-re-flood-attack-0-00000001-bc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=287.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/) |

---

## 译文

**[引用 Insti 的发言（August 04, 2010, 02:58:31 PM）](https://bitcointalk.org/index.php?topic=287.msg7498#msg7498)**

> 这么做似乎弊大于利，因为它妨碍了像 bytemaster 提议的那类小额支付的实现。

Bitcoin 目前还不适用于非常小的小额支付（micropayment）。在没有汇总机制的情况下，按次搜索或按页面浏览付费这类事情行不通，需要支付低于 0.01 的场景也行不通。这条针对“尘埃垃圾交易”（dust spam）的限制，就是有意防止此类过小额支付的第一步尝试。

Bitcoin 能实用地处理比现有支付方式所能支持的更小金额的交易，小到足以涵盖你或许会称为小额支付区间顶端的那一段。但它并没有宣称对任意小额度的支付都能实用。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Insti on August 04, 2010, 02:58:31 PM](https://bitcointalk.org/index.php?topic=287.msg7498#msg7498)**

> It seems to do more harm than good because it prevents micropayment implementations such as the one bytemaster is suggesting.

Bitcoin isn't currently practical for very small micropayments.  Not for things like pay per search or per page view without an aggregating mechanism, not things needing to pay less than 0.01.  The dust spam limit is a first try at intentionally trying to prevent overly small micropayments like that.

Bitcoin is practical for smaller transactions than are practical with existing payment methods.  Small enough to include what you might call the top of the micropayment range.  But it doesn't claim to be practical for arbitrarily small micropayments.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=287.msg7524#msg7524>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/317/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Flood attack 0.00000001 BC", BitcoinTalk, August 4, 2010. <https://bitcointalk.org/index.php?topic=287.msg7524#msg7524>
- **引用译文**：中本聪：《回复：0.00000001 BC 的泛洪攻击》，BitcoinTalk 论坛，2010 年 8 月 4 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/317-re-flood-attack-0-00000001-bc.md>

---

[← 上一帖](316-re-building-initial-transaction-trust-through.md) · [返回帖文索引](README.md) · [下一帖 →](318-re-flood-attack-0-00000001-bc.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
