# 回复：DEB 包？

> **原文标题**：Re: DEB Package?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-12 15:57 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=49.msg322#msg322> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/53/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/28/#3> |
| 主题帖 | DEB 包？（topic 49）· [本项目中该主题帖的首帖](051-re-deb-package.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=49.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/28/) |

---

## 译文

**[引用 soultcer 的发言（February 12, 2010, 02:31:50 PM）](https://bitcointalk.org/index.php?topic=49.msg321#msg321)**

> 如果你需要，我可以给你提供一个预编译的二进制文件。

我是不是漏掉了什么？bitcoin.org 上的 32 位 linux 预编译二进制文件有什么问题吗？

发行包里的 bitcoin 二进制文件对 wxWidgets 库是静态链接的，而它的动态链接依赖（openssl 和 GTK）Ubuntu 本身就有，所以它不需要做成 .deb 去拉取依赖就能运行。

由于我们要为了 UTF-8 而升级到 wxWidgets 2.9.0，而它目前还没有 DEB 包，所以还得继续对它静态链接。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: soultcer on February 12, 2010, 02:31:50 PM](https://bitcointalk.org/index.php?topic=49.msg321#msg321)**

> If you want, I can provide you with a precompiled binary.

Am I missing something?  Is there something wrong with the 32-bit linux precompiled binary on bitcoin.org?

The bitcoin binary in the distribution static links the wxWidgets library, and its shared links (openssl and GTK) are included in Ubuntu, so it can run without needing to be a .deb to pull down dependencies.

Since we're upgrading to wxWidgets 2.9.0 for UTF-8, which doesn't have a DEB package yet, we'll continue to need to static link it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=49.msg322#msg322>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/53/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: DEB Package?", BitcoinTalk, February 12, 2010. <https://bitcointalk.org/index.php?topic=49.msg322#msg322>
- **引用译文**：中本聪：《回复：DEB 包？》，BitcoinTalk 论坛，2010 年 2 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/053-re-deb-package.md>

---

[← 上一帖](052-re-what-s-with-this-odd-generation.md) · [返回帖文索引](README.md) · [下一帖 →](054-re-repost-request-make-this-anonymous.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
