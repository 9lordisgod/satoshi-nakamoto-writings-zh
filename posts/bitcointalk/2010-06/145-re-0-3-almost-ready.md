# 回复：0.3 即将就绪

> **原文标题**：Re: 0.3 almost ready  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-25 02:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=199.msg1760#msg1760> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/145/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/#25> |
| 主题帖 | 0.3 即将就绪——请帮忙测试 Mac 版本！（topic 199）· [本项目中该主题帖的首帖](134-0-3-almost-ready-please-test-the-mac-version.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=199.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/) |

---

## 译文

我不知道。也许有更多 Linux 经验的人知道怎么安装它需要的那个库。

我是在 Ubuntu 10.04 上构建的。希望这不算失策。也许本该构建在更旧的版本上，以获得更好的向后兼容性。在 Linux 上这是不是个问题：如果在最新的版本上构建，在较旧的版本上运行就会遇到麻烦？有没有什么办法能让我在 10.04 上把 GCC 降级到旧版本？

64 位版本不应该比 32 位版本更快，但如果有人能把两个 Linux 版本放在一起做个对比、验证一下，那就太好了。SHA-256 是 32 位算法，BitcoinMiner 里完全没有用到任何 64 位的东西。

Windows 不用费心做 64 位版本。32 位程序在所有版本的 Windows 上都能运行。不像 Linux 那样，64 位系统就非要 64 位程序不可。

我还挺好奇它在 Linux 上是不是会比 Windows 上稍快一点。

你觉得我应该把目录做成这样吗：

/bin32/

/bin64/

而不是

/bin/32/

/bin/64/

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I don't know.  Maybe someone with more Linux experience knows how to install the library it needs.

I built it on Ubuntu 10.04.  I hope that wasn't a mistake.  Maybe it should have been built on an older version for more backward compatibility.  Is this a problem on Linux, that if you build on the latest version, then it has trouble working on older versions?  Is there any way I can downgrade to an older version of GCC on 10.04?

The 64-bit version shouldn't be any faster than the 32-bit version, but it would be great if someone could do a side-by-side comparison of the two linux versions and check.  SHA-256 is a 32-bit algorithm and nothing in BitcoinMiner uses 64-bit at all.

We don't need to bother with a 64-bit version for Windows.  32-bit programs work on all versions of Windows.  It's not like Linux where the 64-bit OS wants 64-bit programs.

I'm also curious if it's a little faster on linux than windows.

Do you think I should make the directories:

/bin32/

/bin64/

instead of

/bin/32/

/bin/64/

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=199.msg1760#msg1760>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/145/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3 almost ready", BitcoinTalk, June 25, 2010. <https://bitcointalk.org/index.php?topic=199.msg1760#msg1760>
- **引用译文**：中本聪：《回复：0.3 即将就绪》，BitcoinTalk 论坛，2010 年 6 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/145-re-0-3-almost-ready.md>

---

[← 上一帖](144-re-0-3-almost-ready.md) · [返回帖文索引](README.md) · [下一帖 →](146-re-0-3-almost-ready.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
