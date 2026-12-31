# 回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）

> **原文标题**：Re: 4 hashes parallel on SSE2 CPUs for 0.3.6  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-14 22:06 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=648.msg9278#msg9278> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/361/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/#85> |
| 主题帖 | 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希（topic 648）· [本项目中该主题帖的首帖](../2010-07/302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=648.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/) |

---

## 译文

MinGW GCC 4.5.0：

Crypto++ 无法工作，X86\_SHA256\_HashBlocks() 一直不返回

我只让 4 路版本在 test.cpp 里跑通了，被 BitcoinMiner 调用时则不行

MinGW GCC 4.4.1：

Crypto++ 可以工作

4 路版本 SIGSEGV

GCC 肯定没有对齐 _\_m128i。

即使我们把自己定义的 _\_m128i 变量对齐了，编译器也可能在暗地里用一个 _\_m128i 作临时变量。

在把我们的 _\_m128i 变量改为对齐、并把下面这些 inline 函数改成宏定义之后，我让它跑通了——但仅限 4.4.1，而且只能用 -O0：

#define Ch(b, c, d)  ((b & c) ^ (~b & d))

#define Maj(b, c, d)  ((b & c) ^ (b & d) ^ (c & d))

#define ROTR(x, n) (_mm\_srli\_epi32(x, n) | _mm\_slli\_epi32(x, 32 - n))

#define SHR(x, n)  _mm\_srli\_epi32(x, n)

不过那是在 -O0 下才行。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

MinGW GCC 4.5.0:

Crypto++ doesn't work, X86\_SHA256\_HashBlocks() never returns

I only got 4-way working with test.cpp but not when called by BitcoinMiner

MinGW GCC 4.4.1:

Crypto++ works

4-way SIGSEGV

GCC is definitely not aligning _\_m128i.

Even if we align our own _\_m128i variables, the compiler may decide to use a _\_m128i behind the scenes as a temporary variable.

By making our _\_m128i variables aligned and changing these inlines to defines, I was able to get it to work on 4.4.1 with -O0 only:

#define Ch(b, c, d)  ((b & c) ^ (~b & d))

#define Maj(b, c, d)  ((b & c) ^ (b & d) ^ (c & d))

#define ROTR(x, n) (_mm\_srli\_epi32(x, n) | _mm\_slli\_epi32(x, 32 - n))

#define SHR(x, n)  _mm\_srli\_epi32(x, n)

But that's with -O0.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=648.msg9278#msg9278>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/361/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 4 hashes parallel on SSE2 CPUs for 0.3.6", BitcoinTalk, August 14, 2010. <https://bitcointalk.org/index.php?topic=648.msg9278#msg9278>
- **引用译文**：中本聪：《回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）》，BitcoinTalk 论坛，2010 年 8 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/361-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md>

---

[← 上一帖](360-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](362-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
