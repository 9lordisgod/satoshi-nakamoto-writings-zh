# 回复：64 位支持

> **原文标题**：Re: 64bit support  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-01-14 20:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=18.msg97#msg97> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/29/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/12/#2> |
| 主题帖 | 64 位支持（topic 18）· [本项目中该主题帖的首帖](029-re-64bit-support.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=18.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/12/) |

---

## 译文

我还没试过编译 64 位的。64 位不会让它变得更快，因为它只在少数几处用到 64 位数字，而 SHA-256 是一个 32 位算法，但对运行 64 位操作系统的人来说可能会更方便。如果有机会，我会试试 -m64，看看问题出在哪里。

在 64 位 Linux 上安装 ia32-libs 之后，就可以运行 32 位版本。（sudo apt-get install ia32-libs）如果我们做一个 Debian 包的话，它就能自动把这个作为依赖拉进来。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I haven't tried compiling 64-bit yet. 64-bit wouldn't make it any faster, since it uses 64-bit numbers in only a few places and SHA-256 is a 32-bit algorithm, but it may be convenient for those running a 64-bit OS. If I get a chance I'll try -m64 and see what the problem is.

You can run the 32-bit version on 64-bit Linux by installing ia32-libs.  (sudo apt-get install ia32-libs)  If we made a Debian package, it could automatically pull that in as a dependency.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=18.msg97#msg97>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/29/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 64bit support", BitcoinTalk, January 14, 2010. <https://bitcointalk.org/index.php?topic=18.msg97#msg97>
- **引用译文**：中本聪：《回复：64 位支持》，BitcoinTalk 论坛，2010 年 1 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-01/029-re-64bit-support.md>

---

[← 上一帖](028-re-is-my-second-transaction-working-correctly.md) · [返回帖文索引](README.md) · [下一帖 →](030-re-number-of-connections.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
