# 回复：Windows 版 Bitcoin x64

> **原文标题**：Re: Bitcoin x64 for Windows  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-26 18:41 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=501.msg5920#msg5920> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/279/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/125/#111> |
| 主题帖 | Windows 版 Bitcoin x64（topic 501）· [本项目中该主题帖的首帖](279-re-bitcoin-x64-for-windows.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=501.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/125/) |

---

## 译文

**[引用 Olipro 的发言（July 26, 2010, 06:39:17 AM）](https://bitcointalk.org/index.php?topic=501.msg5815#msg5815)**

> SHA 上下文缓存这部分要归功于 tcatm——性能表现非常出色。另外，Intel 编译器在这里真正大显身手，它的并行化能力比 Visual Studio 带来了大幅的性能提升。
>
> 性能：4 核 4700khash/s，我觉得这本身就说明问题了。
>
> VS 和 Intel 两种构建我都附上了，但真的没什么可比性，Intel 构建完爆 VS。

这还是基于 Crypto++ 改的吗？我们把这个弄进主源代码里吧。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Olipro on July 26, 2010, 06:39:17 AM](https://bitcointalk.org/index.php?topic=501.msg5815#msg5815)**

> Credit to tcatm for the caching part of the SHA context - this offers absolutely brilliant performance. Additionally, the Intel compiler really comes into its own here as its parallelisation abilities give a massive performance boost over Visual Studio.
>
> Performance: 4700khash/s on 4 cores, I think that speaks for itself.
>
> I've included both the VS and Intel build, but there's really no comparison, the Intel build craps all over VS.

Is that still starting from Crypto++?  Lets get this into the main sourcecode.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=501.msg5920#msg5920>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/279/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin x64 for Windows", BitcoinTalk, July 26, 2010. <https://bitcointalk.org/index.php?topic=501.msg5920#msg5920>
- **引用译文**：中本聪：《回复：Windows 版 Bitcoin x64》，BitcoinTalk 论坛，2010 年 7 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/279-re-bitcoin-x64-for-windows.md>

---

[← 上一帖](278-bitcoind-without-wxwidgets.md) · [返回帖文索引](README.md) · [下一帖 →](280-re-bitcoin-x86-for-windows.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
