# 回复：这奇怪的生成是怎么回事？

> **原文标题**：Re: What's with this odd generation?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-12 03:08 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=48.msg316#msg316> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/52/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/27/#4> |
| 主题帖 | 这奇怪的生成是怎么回事？（topic 48）· [本项目中该主题帖的首帖](052-re-what-s-with-this-odd-generation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=48.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/27/) |

---

## 译文

非常大的交易会有一笔小额交易费。生成包含这笔交易的区块的节点会得到这笔费用。

同一笔钱再次发送时，不会再次产生这笔费用。如果你钱包里只有生成的币，要把它们全部放进一笔巨大的交易里发送，就得把几百个 50 bc 的币打包到一起。在那之后，再发送这个合并后的整体就只是一行记录的事了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

There's a small transaction fee for very large transactions.  The node that generates the block that contains the transaction gets the fee.

If the same money gets sent again, it won't incur the fee again.  If all you have is generated coins in your wallet, if you send them all in one huge transaction, it has to bundle hundreds of 50 bc coins together.  After that it's just one line to send the combined unit.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=48.msg316#msg316>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/52/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: What's with this odd generation?", BitcoinTalk, February 12, 2010. <https://bitcointalk.org/index.php?topic=48.msg316#msg316>
- **引用译文**：中本聪：《回复：这奇怪的生成是怎么回事？》，BitcoinTalk 论坛，2010 年 2 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/052-re-what-s-with-this-odd-generation.md>

---

[← 上一帖](051-re-deb-package.md) · [返回帖文索引](README.md) · [下一帖 →](053-re-deb-package.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
