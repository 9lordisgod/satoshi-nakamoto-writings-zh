# 回复：新的演示版 CPU 矿工已可用

> **原文标题**：Re: New demonstration CPU miner available  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-26 22:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1925.msg24719#msg24719> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/516/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/247/#13> |
| 主题帖 | 新的演示版 CPU 矿工已可用（topic 1925）· [本项目中该主题帖的首帖](516-re-new-demonstration-cpu-miner-available.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1925.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/247/) |

---

## 译文

你应该试试把它与 sha256.cpp 里 tcatm 的 4 路 SSE2 SHA 搭配使用。它可以作为 C 文件顺利编译，只要把 sha256.cpp 改名为 sha256.c 就行。在 Windows 上的简单测试中我能让它跑起来，但在与 Bitcoin 链接到一起时却不行。作为 C 程序而不是 C++ 程序的一部分，它也许更有希望正常工作。

目前它只在 Linux 构建中被启用，所以如果你能让它跑起来，就可以把它提供给 Windows 用户。在 AMD CPU 上它大约能带来 100% 的提速。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

You should try it with tcatm's 4-way SSE2 SHA in sha256.cpp.  It compiles fine as a C file, just rename sha256.cpp to sha256.c.  I was able to get it to work in simple tests on Windows, but not when linked in with Bitcoin.  It may have a better chance of working as part of a C program instead of C++.

Currently it's only enabled in the Linux build, so if you get it to work you could make it available to Windows users.  It's about 100% speedup on AMD CPUs.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1925.msg24719#msg24719>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/516/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: New demonstration CPU miner available", BitcoinTalk, November 26, 2010. <https://bitcointalk.org/index.php?topic=1925.msg24719#msg24719>
- **引用译文**：中本聪：《回复：新的演示版 CPU 矿工已可用》，BitcoinTalk 论坛，2010 年 11 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/516-re-new-demonstration-cpu-miner-available.md>

---

[← 上一帖](515-re-new-getwork.md) · [返回帖文索引](README.md) · [下一帖 →](517-re-cooperative-mining.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
