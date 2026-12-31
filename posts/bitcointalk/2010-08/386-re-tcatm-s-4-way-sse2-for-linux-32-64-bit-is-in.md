# 回复：tcatm 的 Linux 32/64 位 4 路 SSE2 已进入 0.3.10

> **原文标题**：Re: tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 04:36 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=820.msg9676#msg9676> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/386/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/#28> |
| 主题帖 | tcatm 的 4 路 SSE2（Linux 32/64 位）已进入 0.3.10（topic 820）· [本项目中该主题帖的首帖](363-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in-0-3.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=820.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/) |

---

## 译文

**[引用 jgarzik 的发言（August 16, 2010, 03:35:28 AM）](https://bitcointalk.org/index.php?topic=820.msg9665#msg9665)**

> `代码：`
> ```
> cpu family	: 6
> model		: 26
> model name	: Genuine Intel(R) CPU             000  @ 3.20GHz
> stepping	: 4
> ```

cpu family 6 model 26 stepping 4 这个处理器型号对应的是 Intel Core i7。

只用 -4way 就能提速 23%，-4way 再加上超线程总共能提速 63%。

开超线程要比不开的时候快 33%。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: jgarzik on August 16, 2010, 03:35:28 AM](https://bitcointalk.org/index.php?topic=820.msg9665#msg9665)**

> `Code:`
> ```
> cpu family	: 6
> model		: 26
> model name	: Genuine Intel(R) CPU             000  @ 3.20GHz
> stepping	: 4
> ```

cpu family 6 model 26 stepping 4 is an Intel Core i7.

That's a 23% speedup with -4way, 63% total speedup with -4way + hyperthreading.

33% faster with hyperthreading than without it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=820.msg9676#msg9676>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/386/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=820.msg9676#msg9676>
- **引用译文**：中本聪：《回复：tcatm 的 Linux 32/64 位 4 路 SSE2 已进入 0.3.10》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/386-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in.md>

---

[← 上一帖](385-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-0-3-9.md) · [返回帖文索引](README.md) · [下一帖 →](387-re-overflow-bug-serious.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
