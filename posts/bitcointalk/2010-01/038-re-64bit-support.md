# 回复：64 位支持

> **原文标题**：Re: 64bit support  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-01-29 00:42 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=18.msg174#msg174> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/38/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/12/#5> |
| 主题帖 | 64 位支持（topic 18）· [本项目中该主题帖的首帖](029-re-64bit-support.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=18.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/12/) |

---

## 译文

我提交了一个针对 64 位编译的修复，以及一些支持 wxWidgets 2.9.0 的修改。

serialize.h 里有一个与 min(sizeof()) 有关的编译错误，我已经为 64 位修好了。其余我遇到的 64 位编译错误都出在 wxWidgets 2.8.9 里，于是我着手支持 wxWidgets 2.9.0。

wxWidgets 2.9.0 是 UTF-8 的。我们一直在用 wxWidgets 2.8.9 的 ANSI 版本，就是在为 wxWidgets 的 UTF-8 支持做准备。

我已经在 64 位的 Ubuntu 9.10 Karmic 上编译并运行过。

我觉得剩下唯一的 bug 是状态栏数字挤在一起的那个。我不确定原因，只能怀疑是 UTF-8 搞的，但完全想不出怎么会这样。还没去查。

build-unix.txt 已更新，SVN 上还有两个 makefile：

makefile.unix.wx2.8

makefile.unix.wx2.9

遗憾的是，我们使用的两个版本的 wxWidgets 仍然都没有 Debian 包。软件源里只有 wchar（"unicode"）版的 wxWidgets 2.8，这很糟糕，因为 wchar 版的 wxString 没法转换成 std::string。我们要么用 ANSI 版的 wxWidgets 2.8，要么用 wxWidgets 2.9。所以你还是得自己去获取并编译它。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I committed a fix for 64-bit compile and some fixes to support wxWidgets 2.9.0.

There was one compile error in serialize.h with min(sizeof()) that I fixed for 64-bit.  The rest of the 64-bit compile errors I was getting were in wxWidgets 2.8.9, so I started working on supporting wxWidgets 2.9.0.

wxWidgets 2.9.0 is UTF-8.  We've been using the ANSI version of wxWidgets 2.8.9 in anticipation of wxWidgets UTF-8 support.

I compiled and ran on 64-bit Ubuntu 9.10 Karmic.

I think the only bug left is where the status number is mashed up.  I'm not sure why, I have to suspect it's a UTF-8 thing, but no idea how that could happen.  Haven't looked into it.

build-unix.txt is updated and two makefiles on SVN:

makefile.unix.wx2.8

makefile.unix.wx2.9

Unfortunately there's still no debian package for either version of wxWidgets we use.  They only have the wchar ("unicode") version of wxWidgets 2.8, which is a disaster because wchar wxString doesn't convert to std::string.  We use either ANSI wxWidgets 2.8, or wxWidgets 2.9.  So you still have to get it and build it yourself.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=18.msg174#msg174>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/38/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 64bit support", BitcoinTalk, January 29, 2010. <https://bitcointalk.org/index.php?topic=18.msg174#msg174>
- **引用译文**：中本聪：《回复：64 位支持》，BitcoinTalk 论坛，2010 年 1 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-01/038-re-64bit-support.md>

---

[← 上一帖](037-re-a-newb-s-test-anyone-want-to-buy-a-picture.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
