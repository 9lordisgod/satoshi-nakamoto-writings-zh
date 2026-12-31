# 回复：BitDNS 手续费的困惑

> **原文标题**：Re: Fees in BitDNS confusion  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-09 23:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2181.msg28729#msg28729> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/534/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/255/#7> |
| 主题帖 | BitDNS 手续费的困惑（topic 2181）· [本项目中该主题帖的首帖](534-re-fees-in-bitdns-confusion.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2181.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/255/) |

---

## 译文

不是 locktime。

有一个留给遥远未来的可能设计：

你可以刻意写出一笔双重支付（double-spend）。写入时使用相同的输入和输出，但这次附带一笔手续费。当你的双重支付进入区块，原先那笔支出就失效了。收款方其实察觉不到什么，因为新交易生效的那一刻，旧交易同时失效，新交易直接取而代之。

说起来容易，实现起来难。要让客户端正确地写出这笔双重支付、在钱包里管理这两个版本直到其中一个被选定、并处理好所有边界情况，需要相当多的工作。现有代码里的每一条假设都是：你不会试图去写双重支付。

Bitcoin Miner 这一侧也需要做一些改动，让交易池有可能接受一笔双重支付，但条件必须严格：输入和输出一致，且交易费更高。目前，交易池从不接受双重支付，所以每个节点都在投入工作量，把自己最先看到的那笔交易放进区块，以此为之作证。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Not locktime.

There's a possible design for far in the future:

You intentionally write a double-spend.  You write it with the same inputs and outputs, but this time with a fee.  When your double-spend gets into a block, the first spend becomes invalid.  The payee does not really notice, because at the moment the new transaction becomes valid, the old one becomes invalid, and the new transaction simply takes its place.

It's easier said than implemented.  There would be a fair amount of work to make a client that correctly writes the double-spend, manages the two versions in the wallet until one is chosen, handles all the corner cases.  Every assumption in the existing code is that you're not trying to write double-spends.

There would need to be some changes on the Bitcoin Miner side also, to make the possibility to accept a double-spend into the transaction pool, but only strictly if the inputs and outputs match and the transaction fee is higher.  Currently, double-spends are never accepted into the transaction pool, so every node bears witness to which transaction it saw first by working to put it into a block.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2181.msg28729#msg28729>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/534/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Fees in BitDNS confusion", BitcoinTalk, December 9, 2010. <https://bitcointalk.org/index.php?topic=2181.msg28729#msg28729>
- **引用译文**：中本聪：《回复：BitDNS 手续费的困惑》，BitcoinTalk 论坛，2010 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/534-re-fees-in-bitdns-confusion.md>

---

[← 上一帖](533-re-bitdns-and-generalizing-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](535-re-bitdns-and-generalizing-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
