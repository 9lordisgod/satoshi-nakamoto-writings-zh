# 回复：UI 改进

> **原文标题**：Re: UI improvements  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-23 01:16 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=60.msg434#msg434> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/68/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/34/#4> |
| 主题帖 | UI 改进（topic 60）· [本项目中该主题帖的首帖](066-ui-improvements.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=60.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/34/) |

---

## 译文

地址簿里现在有了 “Sending”（发送）和 “Receiving”（接收）两个标签页。你自己的地址被称为 “receiving addresses”（接收地址）。

madhatter 之前在试着把它构建到 Mac 上。他遇到的错误可能是由 UTF-16 的 wxWidgets 2.8 引起的。换成 2.9.0 应该会顺利一些。wxWidgets 2.9.0 使用 UTF-8，不会有那个问题。

我记得他让它在 FreeBSD 上跑起来过，但他想要的是无界面版本。

命令行和 JSON-RPC 守护进程（daemon）版本我现在已经跑通了。一两天内会提交到 SVN。

我在 Ubuntu 系统上禁用了 gdm，这样开机就直接进入命令行。希望之后能用 rcconf 再把它启用回来。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

There are now "Sending" and "Receiving" tabs in the Address Book.  Your addresses are referred to as "receiving addresses".

madhatter was working on building it on Mac.  He had errors probably caused by UTF-16 wxWidgets 2.8.  Should have better luck now with 2.9.0.  wxWidgets 2.9.0 is UTF-8 and wouldn't have that problem.

I think he had it working on FreeBSD, but he wanted a non-UI version.

I have the command line and JSON-RPC daemon version working now.  Will SVN it in a day or two.

I disabled gdm on my Ubuntu system so it boots into command line.  I hope I will be able to get it enabled again with rcconf.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=60.msg434#msg434>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/68/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: UI improvements", BitcoinTalk, February 23, 2010. <https://bitcointalk.org/index.php?topic=60.msg434#msg434>
- **引用译文**：中本聪：《回复：UI 改进》，BitcoinTalk 论坛，2010 年 2 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/068-re-ui-improvements.md>

---

[← 上一帖](067-re-generation-slowed-down-dramatically.md) · [返回帖文索引](README.md) · [下一帖 →](069-re-bitcoin-address-collisions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
