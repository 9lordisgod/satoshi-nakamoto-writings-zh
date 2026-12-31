# 回复：一个半自动托管（escrow）机制的提案

> **原文标题**：Re: A proposal for a semi-automated Escrow mechanism  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-05 18:08 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=645.msg7712#msg7712> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/325/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/151/#7> |
| 主题帖 | 一个半自动托管（escrow）机制的提案（topic 645）· [本项目中该主题帖的首帖](325-re-a-proposal-for-a-semi-automated-escrow.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=645.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/151/) |

---

## 译文

可以写出一笔交易，使它在下一次被花费时需要两个签名。你可以写一笔付款，要求同时有接收方和发送方的签名才能花费。要解除托管，你把你那一半的签名交给接收方即可；收款方也可以把他签好名的那一半交给你，从而把钱退回来。在这个简单的情形里没有中介。追索手段就是永远拒绝释放它，这实际上等于把钱烧掉。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

A transaction can be written that requires two signatures to spend it next.  You write a payment that requires the signature of both the recipient and the sender to spend it.  To release the escrow, you give the recipient the signature for your half, or the payee can return it by giving you his signed half.  There's no mediator in this simple case.  The recourse is to refuse to ever release it, essentially burning the money.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=645.msg7712#msg7712>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/325/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A proposal for a semi-automated Escrow mechanism", BitcoinTalk, August 5, 2010. <https://bitcointalk.org/index.php?topic=645.msg7712#msg7712>
- **引用译文**：中本聪：《回复：一个半自动托管（escrow）机制的提案》，BitcoinTalk 论坛，2010 年 8 月 5 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/325-re-a-proposal-for-a-semi-automated-escrow.md>

---

[← 上一帖](324-re-flood-attack-0-00000001-bc.md) · [返回帖文索引](README.md) · [下一帖 →](326-re-latency-and-locality.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
