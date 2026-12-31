# 回复：Windows 版 Bitcoin x86

> **原文标题**：Re: Bitcoin x86 for Windows  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-27 01:29 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=572.msg5978#msg5978> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/280/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/135/#11> |
| 主题帖 | Windows 版 Bitcoin x86（topic 572）· [本项目中该主题帖的首帖](280-re-bitcoin-x86-for-windows.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=572.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/135/) |

---

## 译文

**[引用 Olipro 的发言（July 26, 2010, 01:04:41 PM）](https://bitcointalk.org/index.php?topic=572.msg5851#msg5851)**

> Crypto++ 5.6.0: [http://www.cryptopp.com/](http://www.cryptopp.com/)
>
> 缓存 SHA256：[http://pastebin.com/rJAYZJ32](http://pastebin.com/rJAYZJ32)（虽然我很确定这东西在别的地方也公开发过，我是有人在 IRC 上把链接发给我的）

我已经把缓存 SHA256 状态这个思路加进了 SVN，rev 113。提速大约 70%。根据你在 x64 那个帖子里的发言，我把它归功于 tcatm。

Crypto++ 5.6.0 的 ASM SHA 代码我用 MinGW 能编译过，但一运行就崩溃。说明里写它是给 MASM（微软的汇编器）用的，而且他们给的示例命令行看起来是 Visual C++ 风格的。它是不是只能在 MSVC 和 Intel 编译器下工作？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Olipro on July 26, 2010, 01:04:41 PM](https://bitcointalk.org/index.php?topic=572.msg5851#msg5851)**

> Crypto++ 5.6.0: [http://www.cryptopp.com/](http://www.cryptopp.com/)
>
> Cached SHA256: [http://pastebin.com/rJAYZJ32](http://pastebin.com/rJAYZJ32) (although I'm pretty sure this is publically submitted elsewhere, I was linked to it on IRC)

I added the cached SHA256 state idea to the SVN, rev 113.  The speedup is about 70%.  I credited it to tcatm based on your post in the x64 thread.

I can compile the Crypto++ 5.6.0 ASM SHA code with MinGW but as soon as it runs it crashes.  It says its for MASM (Microsoft's assembler) and the sample command line they give looks like Visual C++.  Does it only work with the MSVC and Intel compilers?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=572.msg5978#msg5978>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/280/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin x86 for Windows", BitcoinTalk, July 27, 2010. <https://bitcointalk.org/index.php?topic=572.msg5978#msg5978>
- **引用译文**：中本聪：《回复：Windows 版 Bitcoin x86》，BitcoinTalk 论坛，2010 年 7 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/280-re-bitcoin-x86-for-windows.md>

---

[← 上一帖](279-re-bitcoin-x64-for-windows.md) · [返回帖文索引](README.md) · [下一帖 →](281-re-proof-of-work-difficulty-increasing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
