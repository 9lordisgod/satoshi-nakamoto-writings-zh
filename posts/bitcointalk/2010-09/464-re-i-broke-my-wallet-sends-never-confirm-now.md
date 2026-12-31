# 回复：我把钱包搞坏了，现在发出去的交易永远不被确认

> **原文标题**：Re: I broke my wallet, sends never confirm now.  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-30 16:38 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1306.msg14714#msg14714> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/464/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/227/#21> |
| 主题帖 | 我把钱包搞坏了，现在发出去的交易永远不被确认（topic 1306）· [本项目中该主题帖的首帖](464-re-i-broke-my-wallet-sends-never-confirm-now.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1306.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/227/) |

---

## 译文

正如你发现的，根本问题在于：交易在得到至少 1 个确认之前，我们本不该把它计入余额或花掉它。0/未确认的交易是不折不扣的二等公民。它们至多是“收到了点什么”的提示，把这类交易算进余额或拿去花费都为时过早。

我做了修改，让这类交易用较淡的字体显示，入账金额放在方括号里，如 [+1.23]，并且该金额不计入你的余额、不可用于花费。这对你发出的交易不适用——那些交易你隐含地信任，因为是你自己写的。

我没有用 (+1.23)，因为在记账里圆括号表示负数。我希望方括号足够不同，能让人清楚它的含义。

JSON-RPC 接口如果需要，仍然可以通过指定 0 个确认来查看 0/未确认的交易。

我已把这些修改上传到 SVN rev 158。很快我会发布一个 0.3.13 RC。

如果你的钱包里有这类交易，在升级到 0.3.13 之前请不要发出任何付款，0.3.13 很快就会到来。

如果你已经发出过这类交易，或者你就是它们的创建者，那么请使用 theymos 的补丁，或者按下面这样修改代码，然后用它把你干净的交易发送到一个新钱包，把事情收拾干净。

把：

if (pcoin->GetDepthInMainChain() &lt; 1 && pcoin->GetDebit() &lt;= 0)

continue;

改为：

if (pcoin->GetDepthInMainChain() &lt; 1)

continue;

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

As you figured out, the root problem is we shouldn't be counting or spending transactions until they have at least 1 confirmation.  0/unconfirmed transactions are very much second class citizens.  At most, they are advice that something has been received, but counting them as balance or spending them is premature.

I made changes so they show up in lighter print, with the credit amount in square brackets like [+1.23], and the amount not counted towards your balance and not available for spending.  This doesn't apply to transactions you sent, which you implicitly trust, since you wrote them.

I didn't make it (+1.23) because parenthesis in accounting means negative.  I hope square brackets is different enough to be clear what is meant.

The JSON-RPC interface can still see 0/unconfirmed if it wants by specifying 0 confirmations.

I uploaded the changes to SVN rev 158.  I will post a 0.3.13 RC shortly.

If you have any of these transactions in your wallet, do not send any payments until you've upgraded to 0.3.13, which will be coming soon.

If you've already sent any of these transactions, or you're the creator of them, then use theymos' patch or make the following change and use it to send your clean transactions to a new wallet to clean things up.

change:

if (pcoin->GetDepthInMainChain() &lt; 1 && pcoin->GetDebit() &lt;= 0)

continue;

to:

if (pcoin->GetDepthInMainChain() &lt; 1)

continue;

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1306.msg14714#msg14714>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/464/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: I broke my wallet, sends never confirm now.", BitcoinTalk, September 30, 2010. <https://bitcointalk.org/index.php?topic=1306.msg14714#msg14714>
- **引用译文**：中本聪：《回复：我把钱包搞坏了，现在发出去的交易永远不被确认》，BitcoinTalk 论坛，2010 年 9 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/464-re-i-broke-my-wallet-sends-never-confirm-now.md>

---

[← 上一帖](463-re-how-to-make-a-distributed-bitcoin-escrow.md) · [返回帖文索引](README.md) · [下一帖 →](465-re-i-broke-my-wallet-sends-never-confirm-now.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
