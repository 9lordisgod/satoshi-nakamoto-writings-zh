# 回复：收集交易的激励是什么？

> **原文标题**：Re: What is the incentive to collect transactions?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-15 23:41 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=165.msg1595#msg1595> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/122/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/62/#7> |
| 主题帖 | 收集交易的激励是什么？（topic 165）· [本项目中该主题帖的首帖](122-re-what-is-the-incentive-to-collect-transactions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=165.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/62/) |

---

## 译文

**[引用 theymos 的发言（June 05, 2010, 04:26:09 PM）](https://bitcointalk.org/index.php?topic=165.msg1373#msg1373)**

> 把交易加进你正在做的区块，会拖慢你的生成速度

这个前提不成立。往你正在做的区块里多加交易，并不会拖慢你的生成速度。generate 在扫描哈希时，只对区块头做哈希，而区块头的大小是固定的。区块头里包含一个交易的哈希（即 Merkle 根），而且只是偶尔更新。

必要时我可以写代码，让节点倾向于不采用没有包含足够多它们已知交易的区块。这种不受待见的区块几乎总是进不了主链，但万一真的进来了，还是会被接受。我看多半不会有这个必要，因为对节点来说，不收录全部交易并没有什么实际好处。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: theymos on June 05, 2010, 04:26:09 PM](https://bitcointalk.org/index.php?topic=165.msg1373#msg1373)**

> Adding transactions to the block you're working on will slow down your generation rate

The premise is false.  Adding more transactions to the block you're working on does NOT slow down your generation rate.  When generate is scanning hashes, it only hashes the header of the block, which is constant size.  The header contains a hash of the transactions (the Merkle root) and is only updated occasionally.

If necessary I can write code to make nodes prefer not to use a block if it doesn't contain enough of the transactions they know about.  A discouraged block would almost always fail to be included in the main chain, but would be accepted if it did get in.  I doubt this will be necessary, since there's no real advantage for nodes not to include all transactions.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=165.msg1595#msg1595>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/122/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: What is the incentive to collect transactions?", BitcoinTalk, June 15, 2010. <https://bitcointalk.org/index.php?topic=165.msg1595#msg1595>
- **引用译文**：中本聪：《回复：收集交易的激励是什么？》，BitcoinTalk 论坛，2010 年 6 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/122-re-what-is-the-incentive-to-collect-transactions.md>

---

[← 上一帖](121-re-can-t-build-r80-from-svn.md) · [返回帖文索引](README.md) · [下一帖 →](123-re-uri-scheme-for-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
