# 回复：wxWidgets 2.9.0

> **原文标题**：Re: wxWidgets 2.9.0  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-27 21:22 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=65.msg571#msg571> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/86/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/39/#2> |
| 主题帖 | wxWidgets 2.9.0（topic 65）· [本项目中该主题帖的首帖](086-re-wxwidgets-2-9-0.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=65.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/39/) |

---

## 译文

**[引用 Cdecker 的发言（February 27, 2010, 05:09:59 PM）](https://bitcointalk.org/index.php?topic=65.msg569#msg569)**

> 翻看了 2.8.10 的源代码，看起来那个版本其实也能支持 *unicode*。

在 Windows 世界里，“unicode”指的是 UTF-16（wchar）。

2.8 有两种构建变体：ANSI 和 UTF-16（unicode）。Debian 包里提供的那个“unicode”版本就是 UTF-16 版。我认为论坛里描述的那些构建问题，正是出在 2.8 及其被简单标成“unicode”的 UTF-16 构建上。我们之前用的是 2.8 ANSI，就是指望不经过 UTF-16 的地狱、直接用上 UTF-8。我们没法用 UTF-16 编译。

2.9 只有一个版本：UTF-8。在 Windows 上，我们把代码页设为 UTF-8，因此在所有平台上我们的代码都是 UTF-8，wxWidgets 也以 UTF-8 与我们交互。在 Linux 上，我猜代码页应该已经是 UTF-8 了。统一到 2.9，就能避开 2.8 那种多构建版本的混乱，而且我们需要 2.9 来做 UTF-8 的国际化。

务必先读一下 build-unix.txt，并用其中给出的 configure 参数来配置 wxWidgets。

很好奇，提供 wxWidgets 2.9.0 为什么会那么难？如果你说的是对用户而言难，那正是我们采用静态链接的原因。

需要这么多庞大的依赖确实遗憾，但每一个都少不了。至少在 Debian/Ubuntu 上，除 wxWidgets 之外的依赖都有现成的软件包。他们最终会提供 2.9 的包。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Cdecker on February 27, 2010, 05:09:59 PM](https://bitcointalk.org/index.php?topic=65.msg569#msg569)**

> Looking through the source of 2.8.10 it appears that *unicode* is possible with that version too.

In the Windows world, "unicode" means UTF-16 (wchar).

2.8 has two build variations, ANSI and UTF-16 (unicode).  The UTF-16 version is the "unicode" version provided in the Debian package.  I believe 2.8 and its UTF-16 build labelled simply "unicode" has been the source of build problems described in the forum.  We were previously using 2.8 ANSI in anticipation of getting to UTF-8 without going through UTF-16 hell.  We cannot compile with UTF-16.

2.9 has only one version, UTF-8.  On Windows, we set the codepage to UTF-8, so on all platforms our code is UTF-8 and wxWidgets interfaces with us in UTF-8.  On Linux I assume the codepage is already UTF-8.  By standardizing on 2.9 we avoid the multi-build confusion of 2.8, and we need 2.9 for UTF-8 internationalization.

Make sure you read build-unix.txt and configure wxWidgets using the configure parameters given.

Curious, why is it incredibly hard to provide wxWidgets 2.9.0?  If you mean for users, that's why we static link it.

It's unfortunate that we require so many big dependencies, but we need them all.  At least on Debian/Ubuntu, all but wxWidgets are available as packages.  Eventually they'll provide a 2.9 package.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=65.msg571#msg571>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/86/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: wxWidgets 2.9.0", BitcoinTalk, February 27, 2010. <https://bitcointalk.org/index.php?topic=65.msg571#msg571>
- **引用译文**：中本聪：《回复：wxWidgets 2.9.0》，BitcoinTalk 论坛，2010 年 2 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/086-re-wxwidgets-2-9-0.md>

---

[← 上一帖](085-re-new-icon-logo.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
