# 回复：tcatm 的 Linux 32/64 位 4 路 SSE2 0.3.9 rc2

> **原文标题**：Re: tcatm's 4-way SSE2 for Linux 32/64-bit 0.3.9 rc2  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 02:57 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=820.msg9655#msg9655> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/384/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/#19> |
| 主题帖 | tcatm 的 4 路 SSE2（Linux 32/64 位）已进入 0.3.10（topic 820）· [本项目中该主题帖的首帖](363-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in-0-3.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=820.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/) |

---

## 译文

**[引用 tcatm 的发言（August 16, 2010, 12:43:39 AM）](https://bitcointalk.org/index.php?topic=820.msg9617#msg9617)**

> 我建议用 -O3 -march=amdfamk10 来编译 sha256.cpp（32 位和 64 位都能用），因为只有支持这套指令集的 CPU（AMD Phenom、Intel i5 及更新的）才能从 -4way 获益，而且性能可提升约 9%。

GCC 4.3.3 不支持 -march=amdfamk10。我得到的是：

sha256.cpp:1: error: bad value (amdfamk10) for -march= switch

**[引用 NewLibertyStandard 的发言（August 16, 2010, 01:49:01 AM）](https://bitcointalk.org/index.php?topic=820.msg9630#msg9630)**

> 开 4way 时，把全部虚拟核心都启用，性能会明显更好。我觉得关掉超线程后，无论开不开 4way，哈希数都差不多。

嘿，你可能真发现了什么！

以前超线程帮不上忙，是因为所有工作都落在算术逻辑单元（arithmetic and logic units）上，而超线程恰恰是共享这个单元的。

tcatm 的 SSE2 代码一定是普通 x86 指令和 SSE2 指令的混合，这样一个线程执行 x86 代码时，另一个线程就能执行 SSE2。

开超线程你得到了多大提升？

有具体数字吗？那是什么 CPU？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: tcatm on August 16, 2010, 12:43:39 AM](https://bitcointalk.org/index.php?topic=820.msg9617#msg9617)**

> I propose to compile sha256.cpp with -O3 -march=amdfamk10 (will work on 32bit and 64bit) as only CPUs supporting this instruction set (AMD Phenom, Intel i5 and newer) benefit from -4way and it'll improve performance by ~9%.

GCC 4.3.3 doesn't support -march=amdfamk10.  I get:

sha256.cpp:1: error: bad value (amdfamk10) for -march= switch

**[Quote from: NewLibertyStandard on August 16, 2010, 01:49:01 AM](https://bitcointalk.org/index.php?topic=820.msg9630#msg9630)**

> With 4way, I get significantly better performance when I have all my virtual cores enabled. I think I get about the same amount of hashes when hyper threading is turned off with or without 4way.

Hey, you may be onto something!

hyperthreading didn't help before because all the work was in the arithmetic and logic units, which the hyperthreads share.

tcatm's SSE2 code must be a mix of normal x86 instructions and SSE2 instructions, so while one is doing x86 code, the other can do SSE2.

How much of an improvement do you get with hyperthreading?

Some numbers?  What CPU is that?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=820.msg9655#msg9655>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/384/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: tcatm's 4-way SSE2 for Linux 32/64-bit 0.3.9 rc2", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=820.msg9655#msg9655>
- **引用译文**：中本聪：《回复：tcatm 的 Linux 32/64 位 4 路 SSE2 0.3.9 rc2》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/384-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-0-3-9.md>

---

[← 上一帖](383-re-overflow-bug-serious.md) · [返回帖文索引](README.md) · [下一帖 →](385-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-0-3-9.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
