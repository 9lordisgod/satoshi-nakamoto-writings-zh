# 回复：在 OSX 中把 bitcoind 用作守护进程

> **原文标题**：Re: bitcoind as daemon in OSX  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-06 21:52 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=992.msg12135#msg12135> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/438/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/212/#2> |
| 主题帖 | 在 OSX 中把 bitcoind 用作守护进程（topic 992）· [本项目中该主题帖的首帖](438-re-bitcoind-as-daemon-in-osx.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=992.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/212/) |

---

## 译文

你能编译通过吗？

试着把 init.cpp 第 78 行的：

#ifdef _\_WXGTK\__

改为：

#ifndef _\_WXMSW\__

如果这样能行，我就去改源代码。应该会管用的。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Can you build?

Try changing line 78 of init.cpp from:

#ifdef _\_WXGTK\__

to:

#ifndef _\_WXMSW\__

If that works, I'll change the source.  It should work.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=992.msg12135#msg12135>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/438/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoind as daemon in OSX", BitcoinTalk, September 6, 2010. <https://bitcointalk.org/index.php?topic=992.msg12135#msg12135>
- **引用译文**：中本聪：《回复：在 OSX 中把 bitcoind 用作守护进程》，BitcoinTalk 论坛，2010 年 9 月 6 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/438-re-bitcoind-as-daemon-in-osx.md>

---

[← 上一帖](437-re-auto-backing-up-of-wallet-dat.md) · [返回帖文索引](README.md) · [下一帖 →](439-re-always-pay-transaction-fee.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
