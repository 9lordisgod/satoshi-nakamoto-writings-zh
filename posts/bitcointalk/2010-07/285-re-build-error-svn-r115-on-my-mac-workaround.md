# 回复：SVN r115 在我的 Mac 上编译报错：变通办法

> **原文标题**：Re: Build error SVN r115 on my Mac: workaround  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-28 21:23 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=604.msg6273#msg6273> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/285/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/141/#2> |
| 主题帖 | SVN r115 在我的 Mac 上编译报错：变通办法（topic 604）· [本项目中该主题帖的首帖](285-re-build-error-svn-r115-on-my-mac-workaround.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=604.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/141/) |

---

## 译文

难道我在 OSX 构建里弄坏的就只有这一处？！只改了那一处之后，它就真的能用了？

makefile.vc 那边我也不得不做同样的处理。编译是过了，但 SHA-256 工作不正常；每次返回的都是同一个错误的哈希。

我们现在先把它禁用，等有人弄清楚怎么修好它，到时再重新启用。即便如此，靠 midstate 优化，它仍然快了 1.7 倍。

Crypto++ 的汇编版 SHA-256 在 Linux 和 Windows（MinGW）上的 GCC 下都能正常工作。

我已经把这个 makefile.osx 的改动上传到了 SVN。（要是现在能编译了，跟我说一声）

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Was that the only thing I broke in the OSX build?!  Does it actually work after just that one change?

I had to do that for makefile.vc also.  It compiled, but SHA-256 didn't work correctly; it returned the same incorrect hash each time.

We'll disable it now, and if anyone figures out how to fix it, we can re-enable it then.  It's still 1.7x faster from the midstate optimisation.

The Crypto++ ASM SHA-256 works with GCC on Linux and Windows (MinGW).

I uploaded this makefile.osx change to SVN.  (let me know if that compiles now)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=604.msg6273#msg6273>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/285/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Build error SVN r115 on my Mac: workaround", BitcoinTalk, July 28, 2010. <https://bitcointalk.org/index.php?topic=604.msg6273#msg6273>
- **引用译文**：中本聪：《回复：SVN r115 在我的 Mac 上编译报错：变通办法》，BitcoinTalk 论坛，2010 年 7 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/285-re-build-error-svn-r115-on-my-mac-workaround.md>

---

[← 上一帖](284-re-having-problems-specifing-datadir.md) · [返回帖文索引](README.md) · [下一帖 →](286-re-difficulty.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
