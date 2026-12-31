# 回复：bug：交易期间“未成熟”的币在 wallet.dat 里丢失

> **原文标题**：Re: Bug: "Immature" coins lost in wallet.dat during transaction  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-30 19:19 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=642.msg6701#msg6701> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/298/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/149/#2> |
| 主题帖 | bug：交易期间“未成熟”的币在 wallet.dat 里丢失（topic 642）· [本项目中该主题帖的首帖](298-re-bug-immature-coins-lost-in-wallet-dat-during.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=642.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/149/) |

---

## 译文

我没想明白，既然还没有成熟，它怎么会让发送成功。你的余额应该低于这笔金额才对。它当时应该会显示余额 0.01，对吧？如果是我来试，它会提示 "you don't have enough money"，或者在命令行下提示 "Insufficient funds"。

你发送的时候，它显示还差多少个区块才能成熟？

这笔交易还有可能正常完成。

你有没有以任何方式复制或移动过 wallet.dat？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I don't get how it let you send if it was not matured.  Your balance would have been lower than the amount.  It would have said balance 0.01, right?  If I try that it says "you don't have enough money" or "Insufficient funds" from the command line.

How many blocks did it say it had left to mature when you sent?

There's a chance it might still go through.

Have you copied or moved your wallet.dat in any way?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=642.msg6701#msg6701>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/298/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bug: "Immature" coins lost in wallet.dat during transaction", BitcoinTalk, July 30, 2010. <https://bitcointalk.org/index.php?topic=642.msg6701#msg6701>
- **引用译文**：中本聪：《回复：bug：交易期间“未成熟”的币在 wallet.dat 里丢失》，BitcoinTalk 论坛，2010 年 7 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/298-re-bug-immature-coins-lost-in-wallet-dat-during.md>

---

[← 上一帖](297-re-alert-upgrade-to-0-3-6-asap.md) · [返回帖文索引](README.md) · [下一帖 →](299-re-implement-listtransactions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
