# 回复：Bitcoin 的 Windows x86 版

> **原文标题**：Re: Bitcoin x86 for Windows  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-27 18:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=572.msg6069#msg6069> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/282/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/135/#15> |
| 主题帖 | Windows 版 Bitcoin x86（topic 572）· [本项目中该主题帖的首帖](280-re-bitcoin-x86-for-windows.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=572.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/135/) |

---

## 译文

**[引用 BlackEye 的发言（July 25, 2010, 10:12:23 PM）](https://bitcointalk.org/index.php?topic=453.msg5774#msg5774)**

> 我成功地把 Crypto++ 5.6.0 里的 SHA256 功能整合进了 Bitcoin。这是迄今为止最快的 SHA256，用的是 SSE2 汇编代码。由于 Bitcoin 传给区块哈希函数的数据没有对齐，我不得不把 MOVDQA 指令换成 MOVDQU。
>
> 我认为，现阶段用 Crypto++ 5.6.0 的 SHA256 功能就是正确的前进方向。

我把 Crypto++ 5.6.0 库的一个子集加进了 SVN。精简之后只剩 SHA 和 11 个通用依赖文件。里面除了 SHA 之外不应该再有任何其他密码学代码。

我把数据字段对齐之后就正常工作了。这份汇编版 SHA-256 大约快了 48%。合在一起，总速度大约是 0.3.3 版的 2.5 倍。

我猜它用的是 SSE2。它会根据编译器环境，在编译时自动设置构建配置。

看起来它在运行时似乎有一些 SSE2 检测，但很难说 SSE2 不可用时它是否真的会据此回退。我希望发行版构建带上 SSE2。SSE2 从第一代 Pentium 4 起就有了。Pentium 3 或更老的机器慢成那样，在上面生成币根本就是白白浪费电。

这是 SVN rev 114。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: BlackEye on July 25, 2010, 10:12:23 PM](https://bitcointalk.org/index.php?topic=453.msg5774#msg5774)**

> I was able to integrate the SHA256 functionality from Crypto++ 5.6.0 into Bitcoin.  This is the fastest SHA256 yet using the SSE2 assembly code.  Since Bitcoin was sending unaligned data to the block hash function, I had to change the MOVDQA instruction to MOVDQU.
>
> I think using the SHA256 functionality from Crypto++ 5.6.0 is the way forward right now.

I added a subset of the Crypto++ 5.6.0 library to the SVN.  I stripped it down to just SHA and 11 general dependency files.  There shouldn't be any other crypto in there other than SHA.

I aligned the data fields and it worked.  The ASM SHA-256 is about 48% faster.  The combined speedup is about 2.5x faster than version 0.3.3.

I guess it's using SSE2.  It automatically sets its build configuration at compile time based on the compiler environment.

It looks like it has some SSE2 detection at runtime, but it's hard to tell if it actually uses it to fall back if it's not available.  I want the release builds to have SSE2.  SSE2 has been around since the first Pentium 4.  A Pentium 3 or older would be so slow, you'd be wasting your electricity trying to generate on it anyway.

This is SVN rev 114.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=572.msg6069#msg6069>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/282/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin x86 for Windows", BitcoinTalk, July 27, 2010. <https://bitcointalk.org/index.php?topic=572.msg6069#msg6069>
- **引用译文**：中本聪：《回复：Bitcoin 的 Windows x86 版》，BitcoinTalk 论坛，2010 年 7 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/282-re-bitcoin-x86-for-windows.md>

---

[← 上一帖](281-re-proof-of-work-difficulty-increasing.md) · [返回帖文索引](README.md) · [下一帖 →](283-re-bitcoin-x86-for-windows.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
