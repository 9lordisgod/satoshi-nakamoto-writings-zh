# 回复：交易与脚本：DUP HASH160 ... EQUALVERIFY CHECKSIG

> **原文标题**：Re: Transactions and Scripts: DUP HASH160 ... EQUALVERIFY CHECKSIG  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-17 18:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=195.msg1611#msg1611> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/126/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/69/#2> |
| 主题帖 | 交易与脚本：DUP HASH160 ... EQUALVERIFY CHECKSIG（topic 195）· [本项目中该主题帖的首帖](126-re-transactions-and-scripts-dup-hash160.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=195.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/69/) |

---

## 译文

Bitcoin 的本质决定了：0.1 版一旦发布，核心设计在它此后的整个生命周期里就固定不变了。正因为如此，我想把它设计成能支持我所能想到的每一种可能的交易类型。问题在于，每一种类型都需要专门的支持代码和数据字段，不管它用不用得上，而且一次只能覆盖一种特例。那样一来，特例将会爆炸式增长。解决方案就是脚本（script），它把问题泛化了：交易双方可以把交易描述成一个谓词（predicate），由节点网络来求值。节点只需要理解到“评估发送方设定的条件是否得到满足”这个程度就够了。

脚本其实就是一个谓词。它只是一条求值为真或假的等式。Predicate 这个词又长又生僻，所以我把它叫做脚本。

付款的接收方会对脚本做模板匹配。目前，接收方只接受两种模板：直接支付和比特币地址。未来的版本可以为更多交易类型添加模板，运行该版本或更高版本的节点就能接收这类交易。网络中所有版本的节点都能验证任何新交易并把它们处理进区块，即使它们可能并不知道怎么解读这些交易。

这个设计支持种类极其繁多的可能交易类型，都是我多年前就设计好的：托管（escrow）交易、保证金合约、第三方仲裁、多方签名，等等。如果 Bitcoin 大规模流行开来，这些都是我们将来会想探索的方向，但它们都必须在一开始就设计进去，以确保日后有可能实现。

我不相信再做第二个兼容的 Bitcoin 实现会是个好主意。这个设计的太多环节依赖于所有节点步调一致地得出完全相同的结果，第二个实现会成为网络的威胁。MIT 许可证与所有其他许可证及商业用途都兼容，所以从许可证的角度来看，也没有重写的必要。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The nature of Bitcoin is such that once version 0.1 was released, the core design was set in stone for the rest of its lifetime.  Because of that, I wanted to design it to support every possible transaction type I could think of.  The problem was, each thing required special support code and data fields whether it was used or not, and only covered one special case at a time.  It would have been an explosion of special cases.  The solution was script, which generalizes the problem so transacting parties can describe their transaction as a predicate that the node network evaluates.  The nodes only need to understand the transaction to the extent of evaluating whether the sender's conditions are met.

The script is actually a predicate.  It's just an equation that evaluates to true or false.  Predicate is a long and unfamiliar word so I called it script.

The receiver of a payment does a template match on the script.  Currently, receivers only accept two templates: direct payment and bitcoin address.  Future versions can add templates for more transaction types and nodes running that version or higher will be able to receive them.  All versions of nodes in the network can verify and process any new transactions into blocks, even though they may not know how to read them.

The design supports a tremendous variety of possible transaction types that I designed years ago.  Escrow transactions, bonded contracts, third party arbitration, multi-party signature, etc.  If Bitcoin catches on in a big way, these are things we'll want to explore in the future, but they all had to be designed at the beginning to make sure they would be possible later.

I don't believe a second, compatible implementation of Bitcoin will ever be a good idea.  So much of the design depends on all nodes getting exactly identical results in lockstep that a second implementation would be a menace to the network.  The MIT license is compatible with all other licenses and commercial uses, so there is no need to rewrite it from a licensing standpoint.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=195.msg1611#msg1611>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/126/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Transactions and Scripts: DUP HASH160 ... EQUALVERIFY CHECKSIG", BitcoinTalk, June 17, 2010. <https://bitcointalk.org/index.php?topic=195.msg1611#msg1611>
- **引用译文**：中本聪：《回复：交易与脚本：DUP HASH160 ... EQUALVERIFY CHECKSIG》，BitcoinTalk 论坛，2010 年 6 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/126-re-transactions-and-scripts-dup-hash160.md>

---

[← 上一帖](125-re-new-binary-release.md) · [返回帖文索引](README.md) · [下一帖 →](127-re-transactions-and-scripts-dup-hash160.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
