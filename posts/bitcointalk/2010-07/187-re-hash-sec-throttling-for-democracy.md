# 回复：为了民主而限制哈希率

> **原文标题**：Re: Hash/sec Throttling for Democracy  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-14 20:25 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=325.msg2935#msg2935> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/187/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/96/#18> |
| 主题帖 | 为了民主而限制哈希率（topic 325）· [本项目中该主题帖的首帖](187-re-hash-sec-throttling-for-democracy.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=325.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/96/) |

---

## 译文

**[引用 knightmb 的发言（July 14, 2010, 07:17:43 PM）](https://bitcointalk.org/index.php?topic=325.msg2917#msg2917)**

> 那么，如果你的计算机在求解 68000 号区块上只完成了 1%

这是一个常见的混淆点。根本不存在“朝着解出区块前进了 1%”这回事。求解区块这件事没有进度可言。就算你已经算了 24 个小时，你解出它的概率也与开始时、与任何时刻都完全相同。

这就像同时抛 37 枚硬币、想让它们全部正面朝上。每尝试一次，你成功的概率都一样。

随机数生成器（RNG）用的是 OpenSSL 的安全随机数生成器。在 Windows 上，它的种子取自计算机启动以来全部硬件性能计数器的完整集合；在 Linux 上则是 dev/random。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: knightmb on July 14, 2010, 07:17:43 PM](https://bitcointalk.org/index.php?topic=325.msg2917#msg2917)**

> So if your computer was only 1% towards solving block 68000

This is a common point of confusion.  There's no such thing as being 1% towards solving a block.  You don't make progress towards solving it.  After working on it for 24 hours, your chances of solving it are equal to what your chances were at the start or at any moment.

It's like trying to flip 37 coins at once and have them all come up heads.  Each time you try, your chances of success are the same.

The RNG is the OpenSSL secure random number generator.  On Windows it's seeded with the complete set of all hardware performance counters since your computer started, on Linux it's dev/random.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=325.msg2935#msg2935>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/187/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Hash/sec Throttling for Democracy", BitcoinTalk, July 14, 2010. <https://bitcointalk.org/index.php?topic=325.msg2935#msg2935>
- **引用译文**：中本聪：《回复：为了民主而限制哈希率》，BitcoinTalk 论坛，2010 年 7 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/187-re-hash-sec-throttling-for-democracy.md>

---

[← 上一帖](186-re-warning-this-block-was-not-received-by-any.md) · [返回帖文索引](README.md) · [下一帖 →](188-re-scalability.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
