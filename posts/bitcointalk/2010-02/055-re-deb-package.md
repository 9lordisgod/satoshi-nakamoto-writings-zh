# 回复：DEB 包？

> **原文标题**：Re: DEB Package?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-13 01:38 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=49.msg326#msg326> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/55/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/28/#5> |
| 主题帖 | DEB 包？（topic 49）· [本项目中该主题帖的首帖](051-re-deb-package.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=49.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/28/) |

---

## 译文

我也没能让 wxWidgets 2.8.9 在 64 位 Karmic 上编译通过。

我一直在 64 位 Karmic 上用 wxWidgets 2.9.0 编译最新的 SVN，它在 64 位下编译没有问题。请阅读 build-unix.txt，按给出的 ../configure 参数来配置 wxWidgets，这样就可以直接使用现成的 makefile.unix.wx2.9。（--enable-debug --disable-shared --enable-monolithic）

~~2.9.0 还有一个外观 bug 等我修：状态栏数字显示不知为什么挤在一起。~~  -- 已修复

主页上的下载链接指向 sourceforge 的 tar.gz 压缩包，里面是 32 位二进制文件和 0.2.0 的源代码，后者当时还无法在 64 位上构建。

SVN 第一次能够在 64 位上用 wx2.9.0 构建，是在 2010 年 1 月 28 日。

希望有一天他们会提供 wxWidgets 2.9.0 的 Debian 包。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I couldn't get wxWidgets 2.8.9 to compile on Karmic 64-bit either.

I have been compiling the latest SVN on Karmic 64-bit with wxWidgets 2.9.0, which compiles fine on 64-bit.  Read build-unix.txt and use the given ../configure parameters on wxWidgets so you can use the makefile.unix.wx2.9 as supplied.  (--enable-debug --disable-shared --enable-monolithic)

~~There's one cosmetic bug with 2.9.0 I still need to fix where the status number display is bunched up for some reason.~~  -- fixed

The download link on the homepage is to the sourceforge tar.gz archive which contains the 32-bit binary and the 0.2.0 sources, which were not yet buildable on 64-bit at the time.

The SVN was first buildable on 64-bit with wx2.9.0 on 28 January 2010.

Hopefully they'll have a wxWidgets 2.9.0 debian package someday.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=49.msg326#msg326>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/55/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: DEB Package?", BitcoinTalk, February 13, 2010. <https://bitcointalk.org/index.php?topic=49.msg326#msg326>
- **引用译文**：中本聪：《回复：DEB 包？》，BitcoinTalk 论坛，2010 年 2 月 13 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/055-re-deb-package.md>

---

[← 上一帖](054-re-repost-request-make-this-anonymous.md) · [返回帖文索引](README.md) · [下一帖 →](056-re-what-s-with-this-odd-generation.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
