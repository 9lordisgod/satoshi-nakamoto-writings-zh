# 回复：最快的计算机生成比特币有多快？

> **原文标题**：Re: How fast do the fastest computers generate bitcoins?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-22 04:35 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=197.msg1656#msg1656> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/135/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/70/#8> |
| 主题帖 | 最快的计算机生成比特币有多快？（topic 197）· [本项目中该主题帖的首帖](135-re-how-fast-do-the-fastest-computers-generate.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=197.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/70/) |

---

## 译文

我注意到，哈希性能在不同 CPU 之间的差异没有你预期的那么大。跟旧 CPU 相比，新 CPU 在哈希上的提速幅度不如它在通用基准测试中的提速幅度。

我猜近来的 CPU 优化一定集中在 I/O、分支预测这类方面。大多数程序就是一堆内存访问、比较和分支，很少会长时间埋头做数学运算。

最新的 SVN 版本带有 khash/s 显示。每个处理器大约 400 khash/s 是典型水平。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I've noticed that hashing performance doesn't vary as much between CPUs as you'd expect.  Compared to an old CPU, a newer CPU doesn't show as much of a speedup at hashing as it does on general benchmarks.

I guess recent CPU optimizations must have concentrated on things like I/O and branch prediction.  Most programs are a bunch of memory access, comparisons and branching, they rarely get down to cranking away at maths for very long.

The latest SVN version has a khash/s display.  Around 400 khash/s per processor is typical.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=197.msg1656#msg1656>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/135/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: How fast do the fastest computers generate bitcoins?", BitcoinTalk, June 22, 2010. <https://bitcointalk.org/index.php?topic=197.msg1656#msg1656>
- **引用译文**：中本聪：《回复：最快的计算机生成比特币有多快？》，BitcoinTalk 论坛，2010 年 6 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/135-re-how-fast-do-the-fastest-computers-generate.md>

---

[← 上一帖](134-0-3-almost-ready-please-test-the-mac-version.md) · [返回帖文索引](README.md) · [下一帖 →](136-re-bitcoin-in-ubuntu-10-04.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
