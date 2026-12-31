# Bitcoin 客户端与网站翻译

> **原文标题**：Bitcoin client and website translation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-08 01:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=47.msg279#msg279> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/48/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/26/#1> |
| 主题帖 | Bitcoin 客户端与网站翻译（topic 47）· [本项目中该主题帖的首帖](048-bitcoin-client-and-website-translation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=47.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/26/) |

---

## 译文

谢谢你主动提出帮忙翻译。这大概是你能帮上的最好的忙了。

我得先把代码改造成便于翻译的形式。wxWidgets 有本地化（locale）支持，而且大多数字符串都在生成的代码里、已经包装好了，所以应该不会太难。我们还必须完成向 wxWidgets-2.9.0 的升级以获得 UTF-8 支持。我已经用 2.9.0 做过测试构建，还剩一个 bug 要修。

你用的是什么操作系统？Windows、Linux 32 位还是 64 位？

从[另一个主题帖](https://www.bitcoin.org/smf/index.php?topic=44)拆分而来。

sirius-m

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Thank you for the offer to help translate.  That is probably the best way you could help.

I will need to prepare the code for translation first.  wxWidgets has locale support, and most strings are in generated code that is already wrapped, so it shouldn't be too hard.  We also must finish upgrading to wxWidgets-2.9.0 to get UTF-8 support.  I've done test builds with 2.9.0 and there is one bug left to fix.

What operating system are you using?  Windows, Linux 32-bit or 64 bit?

Split from [another thread](https://www.bitcoin.org/smf/index.php?topic=44).

sirius-m

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=47.msg279#msg279>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/48/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin client and website translation", BitcoinTalk, February 8, 2010. <https://bitcointalk.org/index.php?topic=47.msg279#msg279>
- **引用译文**：中本聪：《Bitcoin 客户端与网站翻译》，BitcoinTalk 论坛，2010 年 2 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/048-bitcoin-client-and-website-translation.md>

---

[← 上一帖](047-re-make-your-we-accept-bitcoin-logo.md) · [返回帖文索引](README.md) · [下一帖 →](049-bitcoin-client-and-website-translation.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
