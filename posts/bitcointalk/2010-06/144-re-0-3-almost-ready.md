# 回复：0.3 即将就绪

> **原文标题**：Re: 0.3 almost ready  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-24 17:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=199.msg1748#msg1748> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/144/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/#21> |
| 主题帖 | 0.3 即将就绪——请帮忙测试 Mac 版本！（topic 199）· [本项目中该主题帖的首帖](134-0-3-almost-ready-please-test-the-mac-version.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=199.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/) |

---

## 译文

这是供测试用的 Linux 版 RC1：

（链接已移除，见下文）

它同时包含 32 位和 64 位两种二进制文件。

最近的改动：

build-unix.txt：

- 增加了构建 wxBase 的说明，编译 `bitcoind` 需要用到它。

- libboost-dev 这个包现在不再安装任何东西了，你需要改用 libboost-all-dev。

- 更新了版本号。

makefile.unix：

- libboost 库在 1.40 版从文件名里去掉了 "-mt"。如果你用的是 Boost 1.38 或更低版本（比如 Ubuntu Karmic 上），就需要把它改回 boost\_system-mt 和 boost\_filesystem-mt。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Here's RC1 for linux for testing:

(link removed, see below)

It contains both 32-bit and 64-bit binaries.

Recent changes:

build-unix.txt:

- Added instructions for building wxBase, which is needed to compile bitcoind.

- The package libboost-dev doesn't install anything anymore, you need to get libboost-all-dev.

- Updated version numbers.

makefile.unix:

- The libboost libraries have removed the "-mt" from their filenames in 1.40.  If you're compiling with Boost 1.38 or lower, like on Ubuntu Karmic, you would need to change it back to boost\_system-mt and boost\_filesystem-mt.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=199.msg1748#msg1748>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/144/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3 almost ready", BitcoinTalk, June 24, 2010. <https://bitcointalk.org/index.php?topic=199.msg1748#msg1748>
- **引用译文**：中本聪：《回复：0.3 即将就绪》，BitcoinTalk 论坛，2010 年 6 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/144-re-0-3-almost-ready.md>

---

[← 上一帖](143-re-0-3-almost-ready.md) · [返回帖文索引](README.md) · [下一帖 →](145-re-0-3-almost-ready.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
