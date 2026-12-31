# 回复：DEB 包？

> **原文标题**：Re: DEB Package?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-12 02:33 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=49.msg315#msg315> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/51/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/28/#2> |
| 主题帖 | DEB 包？（topic 49）· [本项目中该主题帖的首帖](051-re-deb-package.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=49.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/28/) |

---

## 译文

你只是想运行程序，还是真的需要编译它？有一个 32 位的 linux 二进制版本，只要"sudo apt-get ia32-libs"就能在 64 位 ubuntu 上运行。

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.2.0-linux.tar.gz/download](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.2.0-linux.tar.gz/download)

我最近更新了 SVN，以便能在 64 位 Karmic 上用 wxWidgets 2.9.0 构建。这是在 0.2.0 发布之后做的。0.2.0 发布时还无法在 64 位上构建。

遗憾的是，我们能用的两个版本的 wxWidgets 目前都没有 -dev 的 deb 包。Karmic 源里只有 UTF-16 版本。我们需要 ANSI 版（libwxgtk2.8-ansi-dev）或 UTF-8 版（wxWidgets 2.9.0）。我们正在向 2.9.0 迁移。

我知道你说过不想用虚拟机，但实在没有办法的话，据我上次确认，Windows 版在 Wine 下运行良好。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Are you just trying to run the program or do you really need to compile it?  There's a 32-bit linux binary that can be run on 64-bit ubuntu if you "sudo apt-get ia32-libs".

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.2.0-linux.tar.gz/download](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.2.0-linux.tar.gz/download)

I recently updated the SVN for building on 64-bit Karmic with wxWidgets 2.9.0.  This was after the 0.2.0 release.  The 0.2.0 release did not build on 64-bit yet.

Unfortunately there currently isn't a -dev deb package of either of the versions of wxWidgets that we can use.  On Karmic they only have the UTF-16 version.  We need either the ANSI (libwxgtk2.8-ansi-dev) version or the UTF-8 (wxWidgets 2.9.0) version.  We're moving towards 2.9.0.

I know you said you didn't want VM, but as a last resort, last I checked the Windows version runs fine in Wine.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=49.msg315#msg315>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/51/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: DEB Package?", BitcoinTalk, February 12, 2010. <https://bitcointalk.org/index.php?topic=49.msg315#msg315>
- **引用译文**：中本聪：《回复：DEB 包？》，BitcoinTalk 论坛，2010 年 2 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/051-re-deb-package.md>

---

[← 上一帖](050-re-simple-to-implement-feature-requests.md) · [返回帖文索引](README.md) · [下一帖 →](052-re-what-s-with-this-odd-generation.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
