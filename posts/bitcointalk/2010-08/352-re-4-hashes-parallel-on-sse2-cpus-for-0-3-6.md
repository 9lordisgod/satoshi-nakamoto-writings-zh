# 回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）

> **原文标题**：Re: 4 hashes parallel on SSE2 CPUs for 0.3.6  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-12 22:07 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=648.msg8929#msg8929> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/352/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/#72> |
| 主题帖 | 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希（topic 648）· [本项目中该主题帖的首帖](../2010-07/302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=648.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/) |

---

## 译文

速度相差 4 倍或 6 倍这么大，感觉多半是老芯片存在某些怪异的薄弱环节，或是在某条指令上跑得特别慢。除非那是 i5 大肆宣传的特性，他们把 SSE2 提速了六倍。

快速汇总如下：

Xeon Quad        慢 41%

Core 2 Duo        慢 55%

Core 2 Duo        相同（vess）

Core 2 Quad      慢 50%

Core i5            快 200%（nelisky）

Core i5            快 100%（vess）

AMD Opteron    快 105%

aceat64：

我的系统从大约 7100 降到了大约 4200。

这台机器装的是两颗 Intel Xeon 四核 CPU（E5335），主频 2.00GHz。

impossible7：

在运行 x86\_64 linux 的 Intel Core 2 Duo T7300 上，相比原版（r121）慢了 55%

nelisky：

我的 Core2Quad（Q6600）慢了 50%，

我的 i5 提升了大约 200%，

impossible7：

在运行 x86\_64 linux 的 AMD Opteron 2374 HE 上，我获得了 105% 的提升（！）

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That big of a difference in speed, by a factor of 4 or 6, feels like it's likely to be some quirky weak spot or instruction that the old chip is slow with.  Unless it's a touted feature of the i5 that they made SSE2 six times faster.

A quick summary:

Xeon Quad        41% slower

Core 2 Duo        55% slower

Core 2 Duo        same (vess)

Core 2 Quad      50% slower

Core i5            200% faster (nelisky)

Core i5            100% faster (vess)

AMD Opteron    105% faster

aceat64:

My system went from ~7100 to ~4200.

This particular system has dual Intel Xeon Quad-Core CPUs (E5335) @ 2.00GHz.

impossible7:

on an Intel Core 2 Duo T7300 running x86\_64 linux it was 55% slower compared to the stock version (r121)

nelisky:

My Core2Quad (Q6600) slowed down 50%,

my i5 improved ~200%,

impossible7:

on an AMD Opteron 2374 HE running x86\_64 linux I got a 105% improvement (!)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=648.msg8929#msg8929>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/352/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 4 hashes parallel on SSE2 CPUs for 0.3.6", BitcoinTalk, August 12, 2010. <https://bitcointalk.org/index.php?topic=648.msg8929#msg8929>
- **引用译文**：中本聪：《回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）》，BitcoinTalk 论坛，2010 年 8 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/352-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md>

---

[← 上一帖](351-re-having-problems-specifing-datadir.md) · [返回帖文索引](README.md) · [下一帖 →](353-re-bugfixes-in-svn-rev-130.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
