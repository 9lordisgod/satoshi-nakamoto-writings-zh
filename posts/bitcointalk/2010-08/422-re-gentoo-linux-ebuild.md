# 回复：Gentoo Linux Ebuild

> **原文标题**：Re: Gentoo Linux Ebuild  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-27 00:49 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=930.msg11342#msg11342> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/422/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/205/#2> |
| 主题帖 | Gentoo Linux Ebuild（topic 930）· [本项目中该主题帖的首帖](422-re-gentoo-linux-ebuild.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=930.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/205/) |

---

## 译文

试试 -datadir=

上次我用 $(shell /usr/bin/wx-config) 的时候，马上就有人大声抱怨它有构建问题。当时没时间去调查。

$(shell /usr/bin/wx-config) 的一个问题在于，碰巧装在系统里的任何版本（wx 2.8）、任何配置（非 UTF-8）的 wxWidgets 它都会抓来用。-lwx\_gtk2ud-2.9 只会匹配正确的配置。如果 wxWidgets 是用错误的配置构建的，它就会失败。

**引用**

> 如果我没记错，在 freenode 的 #wxwidgets 频道聊天时，那里的开发者都很纳闷为什么要用那个。

他们有没有说为什么纳闷？

**引用**

> 这是因为在我的系统上，路径是 /usr/include/wx-2.9/wx/wx.h

为什么会在那里？是操作系统自带的，还是你自己构建的？如果是你构建的，我倒想不通它怎么会把自己放到一个不一样的地方。

wxWidgets 2.9 终于开始有 debian 包可用了吗？

也许我们应该这样做：

INCLUDEPATHS= \

-I"/usr/local/include/wx-2.9" \

-I"/usr/local/lib/wx/include/gtk2-unicode-debug-static-2.9" \

-I"/usr/include/wx-2.9" \

-I"/usr/lib/wx/include/gtk2-unicode-debug-static-2.9"

再说一遍，这些路径有助于确保只用 2.9，遇到 2.8 就会失败。

wxWidgets 2.8 有 ANSI 和 UTF-16 两种，对我们来说都是错的。它很诱人，因为软件包里唾手可得；在我们开始把 2.9 硬编码进 makefile 之前，很多人都因为它而备受挫折。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Try -datadir=

Last time I tried $(shell /usr/bin/wx-config), there was immediate hollering about build problems with it.  There wasn't time to investigate at the time.

One problem with $(shell /usr/bin/wx-config) is it will pick up any version (wx 2.8 ) and any configuration (non-UTF-8 ) of wxWidgets that happens to be there.  -lwx\_gtk2ud-2.9 only matches the right configuration.  It fails if wxWidgets was built with the wrong configuration.

**Quote**

> Iirc, chatting in #wxwidgets on freenode, the devs there were baffled why that was used.

Did they say why they were baffled?

**Quote**

> This is because on my system the path is /usr/include/wx-2.9/wx/wx.h

Why is it there?  Was it included by the OS, or did you have to build it?  If you built it, I wonder why it would put itself in a different place.

Has wxWidgets 2.9 finally started to become available as a debian package?

Maybe we should do this:

INCLUDEPATHS= \

-I"/usr/local/include/wx-2.9" \

-I"/usr/local/lib/wx/include/gtk2-unicode-debug-static-2.9" \

-I"/usr/include/wx-2.9" \

-I"/usr/lib/wx/include/gtk2-unicode-debug-static-2.9"

Again, those paths help make sure it's only 2.9 and will fail with 2.8.

wxWidgets 2.8 comes in ANSI and UTF-16, both wrong for us.  It's tempting because it's so easily available as a package; a lot of people were frustrated by it until we started hardcoding 2.9 into the makefile.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=930.msg11342#msg11342>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/422/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Gentoo Linux Ebuild", BitcoinTalk, August 27, 2010. <https://bitcointalk.org/index.php?topic=930.msg11342#msg11342>
- **引用译文**：中本聪：《回复：Gentoo Linux Ebuild》，BitcoinTalk 论坛，2010 年 8 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/422-re-gentoo-linux-ebuild.md>

---

[← 上一帖](421-re-auto-backing-up-of-wallet-dat.md) · [返回帖文索引](README.md) · [下一帖 →](423-re-auto-backing-up-of-wallet-dat.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
