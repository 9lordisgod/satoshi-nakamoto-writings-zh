# 回复：支付服务器

> **原文标题**：Re: Payment server  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-01-28 23:26 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=29.msg172#msg172> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/36/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/18/#8> |
| 主题帖 | 支付服务器（topic 29）· [本项目中该主题帖的首帖](036-re-payment-server.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=29.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/18/) |

---

## 译文

正如 riX 所说，那样做就对了。软件可以在你每笔付款需要地址时随时生成一个新的比特币地址。“请向 [一次性比特币地址] 发送 X bc，以完成你的订单”。当服务器收到该比特币地址上的这笔金额时，就可以触发它自动完成订单，或者给店主发一封电子邮件。

增加命令行支持是高优先级的事。问题只是要抽出时间来写代码。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That's the right way to do it as riX says.  The software can generate a new bitcoin address whenever you need one for each payment.  "Please send X bc to [single-use bitcoin address] to complete your order"  When the server receives that amount to the bitcoin address, that could trigger it to automatically fulfil the order or e-mail the shop owner.

Adding command line support is a high priority.  It's just a matter of getting the time to code it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=29.msg172#msg172>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/36/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Payment server", BitcoinTalk, January 28, 2010. <https://bitcointalk.org/index.php?topic=29.msg172#msg172>
- **引用译文**：中本聪：《回复：支付服务器》，BitcoinTalk 论坛，2010 年 1 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-01/036-re-payment-server.md>

---

[← 上一帖](035-re-bitcoin-crash-when-sending-coins.md) · [返回帖文索引](README.md) · [下一帖 →](037-re-a-newb-s-test-anyone-want-to-buy-a-picture.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
