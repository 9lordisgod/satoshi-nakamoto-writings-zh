# 回复：JSON-RPC 方法设想：列出晚于某个 txid 的交易

> **原文标题**：Re: JSON-RPC method idea: list transactions newer than a given txid  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-08 20:21 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2151.msg28228#msg28228> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/524/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/253/#5> |
| 主题帖 | JSON-RPC 方法设想：列出晚于某个 txid 的交易（topic 2151）· [本项目中该主题帖的首帖](524-re-json-rpc-method-idea-list-transactions-newer.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2151.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/253/) |

---

## 译文

这样使用 listtransactions 是不安全的。

我知道自己一直对 listtransactions 态度保留，还因此挨了批评。让我解释一下我为什么犹豫。

交易是动态的。过去的交易可能变为未确认，消失后又重新出现，可能失效并消失，也可能被另一笔双重支付所取代。它们的日期会变，顺序也会变。

程序员天生就想这样使用 listtransactions：把我上次询问之后的新交易喂给我，我自己记账，或者把它们保存成一份静态记录。在所有常规使用场景下这看起来都没问题，但只要你把这些金额用于任何用途，它就极易被利用：

1）一笔过去的交易失效并消失了，你怎么知道？

2）发生区块链重组（reorg）时，交易重新获得确认，很容易被重复计算。

3）一笔交易可能被一笔具有不同 txid 的双重支付所取代。你会把两笔花费都计入。

那种“以前的交易已经看过、之后只需要看新交易”的假设是不成立的。旧交易随时可能变化。

每当你打算根据收到的付款金额采取行动时，都必须回到 bitcoin 去查询当前余额总计（或者使用 move 或 sendfrom），并随时准备好面对余额下降的可能。

既然现在有了账户（Accounts）功能，用正确的方式做事已经更容易，我们也就更有条件提供 listtransactions 了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's not safe to use listtransactions this way.

I know I've been criticized for being reluctant about listtransactions.  Let me explain my reluctance.

Transactions are dynamic.  Past transactions can become unconfirmed, go away and come back, become invalid and disappear, or be replaced by a different double-spend.  Their date can change, their order can change.

Programmers are naturally inclined to want to use listtransactions like this: feed me the new transactions since I last asked, and I'll keep my own tally or static record of them.  This will seem to work in all regular use, but if you use the amounts for anything, it is highly exploitable:

1) How do you know if a past transaction becomes invalid and disappears?

2) When there's a block-chain reorg, it would be easy to double-count transactions when they get confirmed again.

3) A transaction can be replaced by a double-spend with a different txid.  You would count both spends.

The model where you assume you only need to see new transactions because you've already seen previous transactions is not true.  Old transactions can change at any time.

Any time you take an action based on payment amounts received, you always need to go back to bitcoin and ask for a current balance total (or use move or sendfrom), and be ready for the possibility that it can go down.

Now that we have the Accounts feature making it easier to do it the right way, we're better prepared to have listtransactions.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2151.msg28228#msg28228>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/524/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC method idea: list transactions newer than a given txid", BitcoinTalk, December 8, 2010. <https://bitcointalk.org/index.php?topic=2151.msg28228#msg28228>
- **引用译文**：中本聪：《回复：JSON-RPC 方法设想：列出晚于某个 txid 的交易》，BitcoinTalk 论坛，2010 年 12 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/524-re-json-rpc-method-idea-list-transactions-newer.md>

---

[← 上一帖](523-re-wikileaks-contact-info.md) · [返回帖文索引](README.md) · [下一帖 →](525-re-json-rpc-method-idea-list-transactions-newer.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
