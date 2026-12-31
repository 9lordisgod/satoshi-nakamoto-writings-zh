# 回复：JSON-RPC 方法设想：列出晚于某个 txid 的交易

> **原文标题**：Re: JSON-RPC method idea: list transactions newer than a given txid  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-09 00:12 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2151.msg28313#msg28313> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/527/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/253/#12> |
| 主题帖 | JSON-RPC 方法设想：列出晚于某个 txid 的交易（topic 2151）· [本项目中该主题帖的首帖](524-re-json-rpc-method-idea-list-transactions-newer.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2151.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/253/) |

---

## 译文

我说的不是给定 minconf 级别下的正常风险，我说的是 listtransactions 以这种方式使用时带来的额外陷阱。

**[引用 satoshi 的发言（December 08, 2010, 10:36:45 PM）](https://bitcointalk.org/index.php?topic=2151.msg28292#msg28292)**

> 2）发生区块链重组（reorg）时，交易重新获得确认，很容易被重复计算。

OP 举的例子 listtransactions &lt;account> [count=10] [txid] 似乎在暗示——程序员也很容易想当然地认为——只要把上一次调用 listtransactions 得到的最后一个 txid 传进去，同一笔交易就绝不会看到第二次，但实际情况并非如此。如果你不自己维护一个持久的 map 或字典来记录哪些 txid 已经接收过，就很容易把付款重复计算。

一个函数看起来完全是为某种显而易见的用法量身定做的，而那种用法却是个并不明显的陷阱——这说不过去。

**[引用 jgarzik 的发言（December 08, 2010, 11:07:22 PM）](https://bitcointalk.org/index.php?topic=2151.msg28301#msg28301)**

> **[引用 satoshi 的发言（December 08, 2010, 10:36:45 PM）](https://bitcointalk.org/index.php?topic=2151.msg28292#msg28292)**
>
> > 3）一笔交易可能被一笔具有不同 txid 的双重支付所取代。你会把两笔花费都计入。
>
> listtransactions 在这个问题上没有增加任何新的东西，listreceivedbyaddress 本来就有同样的弱点。

假设两笔花费都是付给同一个地址。无论何时，getreceivedbyaddress 都只会把其中一笔计入，绝不会两笔都算。

而用 listtransactions，两笔都算进去是很容易发生的。你看到第一笔，计入；你看到第二笔，又计入。总数就被算了两次。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I'm not talking about the normal risk for a given minconf level, I'm talking about additional pitfalls from listtransactions when used this way.

**[Quote from: satoshi on December 08, 2010, 10:36:45 PM](https://bitcointalk.org/index.php?topic=2151.msg28292#msg28292)**

> 2) When there's a block-chain reorg, it would be easy to double-count transactions when they get confirmed again.

The OP's example of listtransactions &lt;account> [count=10] [txid] seems to imply and it would be very easy for programmers to assume that if they pass in the last txid of the previous call to listtransactions, they will never see the same transaction more than once, which is not the case.  It would be very easy to double-count payments if you don't maintain your own persistent map or dictionary to track which txid's you've already accepted.

It doesn't seem right to have a function that seems tailor made to be used a certain obvious way, and that way is a non-obvious trap.

**[Quote from: jgarzik on December 08, 2010, 11:07:22 PM](https://bitcointalk.org/index.php?topic=2151.msg28301#msg28301)**

> **[Quote from: satoshi on December 08, 2010, 10:36:45 PM](https://bitcointalk.org/index.php?topic=2151.msg28292#msg28292)**
>
> > 3) A transaction can be replaced by a double-spend with a different txid.  You would count both spends.
>
> listtransactions does not add anything to this problem, beyond that which is already vulnerable through listreceivedbyaddress.

Suppose both spends are to the same address.  getreceivedbyaddress would always count only one or the other spend at any given time, never both.

Using listtransactions, it would be very easy to count both.  You see the first spend, you count it.  You see the second spend, you count it.  Total is double counted.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2151.msg28313#msg28313>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/527/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC method idea: list transactions newer than a given txid", BitcoinTalk, December 9, 2010. <https://bitcointalk.org/index.php?topic=2151.msg28313#msg28313>
- **引用译文**：中本聪：《回复：JSON-RPC 方法设想：列出晚于某个 txid 的交易》，BitcoinTalk 论坛，2010 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/527-re-json-rpc-method-idea-list-transactions-newer.md>

---

[← 上一帖](526-version-0-3-18.md) · [返回帖文索引](README.md) · [下一帖 →](528-re-version-0-3-18.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
