# 回复：0.3.6 在 SSE2 CPU 上并行计算 4 个哈希

> **原文标题**：Re: 4 hashes parallel on SSE2 CPUs for 0.3.6  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-02 19:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=648.msg7084#msg7084> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/307/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/#33> |
| 主题帖 | 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希（topic 648）· [本项目中该主题帖的首帖](../2010-07/302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=648.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/) |

---

## 译文

它在 AMD 上能快 2 倍，在 Intel 上却只有一半速度吗？

**[引用 tcatm 的发言（July 31, 2010, 10:12:38 AM）](https://bitcointalk.org/index.php?topic=648.msg6797#msg6797)**

> 顺便问一下，既然 _\_attribute\__ ((aligned (16))) 就能让编译器在编译期做对齐，你为什么还要用 alignup&lt;16> 这个函数？

试过那个，但它对栈上的东西不起作用。我做过一些测试。

它甚至不会报错，就是不对齐。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Is it 2x fast on AMD and 1/2 fast on Intel?

**[Quote from: tcatm on July 31, 2010, 10:12:38 AM](https://bitcointalk.org/index.php?topic=648.msg6797#msg6797)**

> Btw. Why are you using this alignup&lt;16> function when _\_attribute\__ ((aligned (16))) will tell the compiler to align at compiletime?

Tried that, but it doesn't work for things on the stack.  I ran some tests.

It doesn't even cause an error, it just doesn't align it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=648.msg7084#msg7084>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/307/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 4 hashes parallel on SSE2 CPUs for 0.3.6", BitcoinTalk, August 2, 2010. <https://bitcointalk.org/index.php?topic=648.msg7084#msg7084>
- **引用译文**：中本聪：《回复：0.3.6 在 SSE2 CPU 上并行计算 4 个哈希》，BitcoinTalk 论坛，2010 年 8 月 2 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/307-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md>

---

[← 上一帖](306-re-mac-client-problems-outlined.md) · [返回帖文索引](README.md) · [下一帖 →](308-re-protocol-buffers-for-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
