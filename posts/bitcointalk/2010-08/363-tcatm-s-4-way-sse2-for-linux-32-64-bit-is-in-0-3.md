# tcatm 的 4 路 SSE2（Linux 32/64 位）已进入 0.3.10

> **原文标题**：tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-15 15:52 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=820.msg9452#msg9452> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/363/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/#1> |
| 主题帖 | tcatm 的 4 路 SSE2（Linux 32/64 位）已进入 0.3.10（topic 820）· [本项目中该主题帖的首帖](363-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in-0-3.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=820.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/) |

---

## 译文

0.3.10 已将 tcatm 的 4 路 SSE2 作为可选开关加入。

使用 "-4way" 开关即可开启。不加该开关时，使用的是 Crypto++ 的 ASM SHA-256。

我只在 Linux 上把它跑通了。

下载：

从 [http://bitcointalk.org/index.php?topic=827.0](http://bitcointalk.org/index.php?topic=827.0) 获取 0.3.10

请报告你的 CPU 型号和测试结果！已经相当清楚的是：Core 2 及以下的型号会更慢，i5 更快。i7 的结果我们好像还一个都没听到。我们还需要了解 AMD 各个型号以及其他不太常见的 CPU 的情况。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

0.3.10 has tcatm's 4-way SSE2 as an option switch.

Use the switch "-4way" to turn it on.  Without the switch you get Crypto++ ASM SHA-256.

I could only get this working with Linux.

Download:

Get 0.3.10 from [http://bitcointalk.org/index.php?topic=827.0](http://bitcointalk.org/index.php?topic=827.0)

Please report back your CPU and results!  I think it's pretty clear that Core 2 and lower are slower, i5 faster.  I don't think we've heard any i7 results yet.  We need to know about the different models of AMD or other less common CPUs.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=820.msg9452#msg9452>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/363/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10", BitcoinTalk, August 15, 2010. <https://bitcointalk.org/index.php?topic=820.msg9452#msg9452>
- **引用译文**：中本聪：《tcatm 的 4 路 SSE2（Linux 32/64 位）已进入 0.3.10》，BitcoinTalk 论坛，2010 年 8 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/363-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in-0-3.md>

---

[← 上一帖](362-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](364-re-potential-disaster-scenario.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
