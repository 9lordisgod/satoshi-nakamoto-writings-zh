# 回复：自动检测 128 位 4 路 SSE2

> **原文标题**：Re: Auto-detect for 128-bit 4-way SSE2  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-10 18:11 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1007.msg12372#msg12372> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/448/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/215/#8> |
| 主题帖 | 自动检测 128 位 4 路 SSE2（topic 1007）· [本项目中该主题帖的首帖](444-auto-detect-for-128-bit-4-way-sse2.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1007.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/215/) |

---

## 译文

**[引用 teknohog 的发言（September 09, 2010, 07:32:05 PM）](https://bitcointalk.org/index.php?topic=1007.msg12336#msg12336)**

> 由于 CallCPUID 这个函数里包含 x86 汇编代码，在其他架构上会破坏构建。我把 main.cpp 的第 2770 行改成了
>
> #if defined(_\_GNUC\__) && defined(CRYPTOPP\_X86\_ASM\_AVAILABLE)
>
> 这样它至少在 ARM 架构上能重新编译通过。

这个改动已加入 SVN rev 152。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: teknohog on September 09, 2010, 07:32:05 PM](https://bitcointalk.org/index.php?topic=1007.msg12336#msg12336)**

> Since the function CallCPUID function contains x86 assembler, it breaks the build on other architectures. I've changed line 2770 in main.cpp to
>
> #if defined(_\_GNUC\__) && defined(CRYPTOPP\_X86\_ASM\_AVAILABLE)
>
> to make it compile again, at least on ARM.

Added in SVN rev 152

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1007.msg12372#msg12372>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/448/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Auto-detect for 128-bit 4-way SSE2", BitcoinTalk, September 10, 2010. <https://bitcointalk.org/index.php?topic=1007.msg12372#msg12372>
- **引用译文**：中本聪：《回复：自动检测 128 位 4 路 SSE2》，BitcoinTalk 论坛，2010 年 9 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/448-re-auto-detect-for-128-bit-4-way-sse2.md>

---

[← 上一帖](447-re-won-t-let-me-send-coins-because-it-requires-a.md) · [返回帖文索引](README.md) · [下一帖 →](449-re-running-on-a-port-other-than-8333.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
