# 回复：为 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希

> **原文标题**：Re: 4 hashes parallel on SSE2 CPUs for 0.3.6  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-07 21:16 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=648.msg8145#msg8145> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/330/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/#65> |
| 主题帖 | 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希（topic 648）· [本项目中该主题帖的首帖](../2010-07/302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=648.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/) |

---

## 译文

**[引用 impossible7 的发言（August 06, 2010, 11:37:20 AM）](https://bitcointalk.org/index.php?topic=648.msg7838#msg7838)**

> CRITICAL\_BLOCK 是一个包含 for 循环的宏。断言失败说明 break 是在循环体内被调用的。这个代码块里唯一的 break 语句在第 2762 行。在原始源文件里，这个 critical block 中没有任何 break 语句。我认为你必须删掉第 2759-2762 行。原始的 main.cpp 里没有这种东西。

抱歉，这是我的疏忽。CRITICAL\_BLOCK 并不完美。你必须小心，不要从它里面 break 或 continue 出去。有一个 assert 会捕获 break 并发出警告。用它这件事确实可以挨批评，但没有它，语法会臃肿得多，也更容易出错。

有没有可能，SSE2 代码在 Intel 上变慢是因为某种可以绕过的怪癖？比如，某个东西本来能用，但在未对齐时就变慢，或者是导致缓存抖动，又或者是某一类指令特别慢？我不确定这东西现在好不好找，不过记得 Intel 曾经有一个能按单条指令级别做剖析的剖析器（profiler）。我猜，如果 tcatm 手头没有带那种慢速处理器的系统可以做测试，那就没什么指望了。不过，要是它能在大多数 CPU 上正常工作，那就太好了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: impossible7 on August 06, 2010, 11:37:20 AM](https://bitcointalk.org/index.php?topic=648.msg7838#msg7838)**

> CRITICAL\_BLOCK is a macro that contains a for loop. The assertion failure indicates that break has been called inside the body of the loop. The only break statement in this block is in line 2762. In the original source file, there is no break statement in this critical block. I think you must remove lines 2759-2762. The is nothing like that in the original main.cpp.

Sorry about that.  CRITICAL\_BLOCK isn't perfect.  You have to be careful not to break or continue out of it.  There's an assert that catches and warns about break.  I can be criticized for using it, but the syntax would be so much more bloated and error prone without it.

Is there a chance the SSE2 code is slow on Intel because of some quirk that could be worked around?  For instance, if something works but is slow if it's not aligned, or thrashing the cache, or one type of instruction that's really slow?  I'm not sure how available it is, but I think Intel used to have a profiler for profiling on a per instruction level.  I guess if tcatm doesn't have a system with the slow processor to test with, there's not much hope.  But it would be really nice if this was working on most CPUs.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=648.msg8145#msg8145>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/330/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 4 hashes parallel on SSE2 CPUs for 0.3.6", BitcoinTalk, August 7, 2010. <https://bitcointalk.org/index.php?topic=648.msg8145#msg8145>
- **引用译文**：中本聪：《回复：为 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希》，BitcoinTalk 论坛，2010 年 8 月 7 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/330-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md>

---

[← 上一帖](329-escrow.md) · [返回帖文索引](README.md) · [下一帖 →](331-re-bitcoin-generation-broken-in-0-3-8.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
