# 回复：Hash() 函数不安全

> **原文标题**：Re: Hash() function not secure  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-16 16:13 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=360.msg3520#msg3520> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/216/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/102/#28> |
| 主题帖 | Hash() 函数不安全（topic 360）· [本项目中该主题帖的首帖](216-re-hash-function-not-secure.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=360.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/102/) |

---

## 译文

SHA256 与从 128 位到 160 位的那一步不是一回事。

打个比方，它更像从 32 位到 64 位地址空间（address space）的那一步。16 位计算机的地址空间我们很快就用光了，32 位计算机在 4GB 处地址空间也用光了，但这并不意味着 64 位也会很快用光。

在我们的有生之年，SHA256 不会被摩尔定律（Moore's law）式的算力提升攻破。如果它真会被攻破，那也将是靠某种突破性的破解方法。一种能把 SHA256 如此彻底地击溃、使其落入计算可行范围的攻击，很有可能也会把 SHA512 一起干掉。

如果我们看到 SHA256 的弱点在逐渐显现，可以在某个区块高度之后过渡到一个新的哈希函数。每个人都必须在那个区块高度之前升级自己的软件。新软件会为所有旧区块保存一个新的哈希，确保它们不会被另一个具有相同旧哈希的区块替换掉。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SHA256 is not like the step from 128 bit to 160 bit.

To use an analogy, it's more like the step from 32-bit to 64-bit address space.  We quickly ran out of address space with 16-bit computers, we ran out of address space with 32-bit computers at 4GB, that doesn't mean we're going to run out again with 64-bit anytime soon.

SHA256 is not going to be broken by Moore's law computational improvements in our lifetimes.  If it's going to get broken, it'll be by some breakthrough cracking method.  An attack that could so thoroughly vanquish SHA256 to bring it within computationally tractable range has a good chance of clobbering SHA512 too.

If we see a weakness in SHA256 coming gradually, we can transition to a new hash function after a certain block number.  Everyone would have to upgrade their software by that block number.  The new software would keep a new hash of all the old blocks to make sure they're not replaced with another block with the same old hash.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=360.msg3520#msg3520>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/216/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Hash() function not secure", BitcoinTalk, July 16, 2010. <https://bitcointalk.org/index.php?topic=360.msg3520#msg3520>
- **引用译文**：中本聪：《回复：Hash() 函数不安全》，BitcoinTalk 论坛，2010 年 7 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/216-re-hash-function-not-secure.md>

---

[← 上一帖](215-re-source-code-documentation.md) · [返回帖文索引](README.md) · [下一帖 →](217-re-request-expected-bitcoins-per-day-display.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
