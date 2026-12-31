# 回复：Bitcoin 0.3.2 发布

> **原文标题**：Re: Bitcoin 0.3.2 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-18 18:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=437.msg4037#msg4037> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/241/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/118/#12> |
| 主题帖 | Bitcoin 0.3.2 发布（topic 437）· [本项目中该主题帖的首帖](232-bitcoin-0-3-2-released.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=437.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/118/) |

---

## 译文

变更清单基本上就涵盖在首帖列出的那些内容里。每个人都应该升级，以获得重要的安全性改进。

最小化到托盘这个功能在 Linux 上至少有 3 种不同的小毛病和 bug，其中还包括一种会导致崩溃的，所以我又把它禁用了。如果你无论如何都想用它，还是可以用 "-minimizetotray" 把这个选项重新打开。这些 bug / 小毛病出在 wxWidgets、GTK 或 Gnome 里的某处，我不知道该怎么修。抱歉，我实在不知道还能做什么，它实在太毛糙、太多 bug，不适合作为主线功能。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The change list is basically encompassed by what's listed in the first message.  Everyone should upgrade to get the important security improvements.

Minimizing to tray had at least 3 different glitches and bugs on Linux, including a crash one, so I disabled it again.  You can still re-enable the option with "-minimizetotray" if you want to use it anyway.  The bugs/glitches are somewhere in wxWidgets or GTK or Gnome and I don't know how to fix them.  Sorry, I just don't know what else to do, it's just too glitchy and buggy to have as a mainline feature.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=437.msg4037#msg4037>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/241/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin 0.3.2 released", BitcoinTalk, July 18, 2010. <https://bitcointalk.org/index.php?topic=437.msg4037#msg4037>
- **引用译文**：中本聪：《回复：Bitcoin 0.3.2 发布》，BitcoinTalk 论坛，2010 年 7 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/241-re-bitcoin-0-3-2-released.md>

---

[← 上一帖](240-re-uri-scheme-for-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](242-json-rpc-password.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
