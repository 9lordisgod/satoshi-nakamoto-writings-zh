# 需要一个使用 JSON-RPC 的账户系统示例

> **原文标题**：Sample account system using JSON-RPC needed  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-16 19:45 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=417.msg3579#msg3579> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/226/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/112/#1> |
| 主题帖 | 需要一个使用 JSON-RPC 的账户系统示例（topic 417）· [本项目中该主题帖的首帖](226-sample-account-system-using-json-rpc-needed.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=417.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/112/) |

---

## 译文

我们需要有人来写一段示例代码，最好是 Python 或 Java 的，展示用 JSON-RPC 接口搭建账户系统的推荐做法。大多数卖东西的网站都会需要这样的东西。一直追着这里 JSON-RPC 各讨论串看的人，应该对它该怎么运作有些想法。

用户登录自己的账户之后，你向他显示一个可以向其打款充值的比特币地址。显示之前，先检查这个地址是否已被用过；如果用过，就换一个新地址（getnewaddress &lt;username>）。数据库里只需要为每个账户保存最新的那个比特币地址。（我之前在某个讨论串里贴过一段这方面的示例代码，搜一下 getnewaddress 就能找到）

用 getreceivedbylabel &lt;username>，以用户名作为标签，就能得到账户的“credit”（入账）金额。你需要在数据库里自己记一个“debit”（出账）金额。账户的当前余额就是（credit - debit）。用户花钱时，你就把 debit 增加。

如果你要求 0 个以上的确认，最好同时显示当前余额（0 确认）和可用余额（1 个及以上确认），这样他们能立刻看到自己的付款已被收到。并不是所有网站都需要等确认，所以“当前余额 + 可用余额”的双显示应该是可选的。大多数卖数字商品的网站，接受 0 确认就没问题。

一个不错的示例应用可以是一个简单的银行网站，除了上面的功能之外，再加上向某个比特币地址付款的选项。示例代码应当尽可能简单，只带让它成为一个能跑起来的网站所必需的最少附加东西。

vekja.net 就是这类网站的一个例子。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

We need someone to write sample code, preferably Python or Java, showing the recommended way to use the JSON-RPC interface to create an account system.  Most sites that sell things will need something like this.  Someone who's kept up on the JSON-RPC threads here should have some idea how it should work.

When a user is logged in to their account, you show the bitcoin address they can send to to add funds.  Before showing it, you check if it's been used, if it has then you replace it with a new one (getnewaddress &lt;username>).  You only need to keep the latest bitcoin address for the account in your database.  (I posted a sample code fragment for this in an earlier thread somewhere, search on getnewaddress)

You use getreceivedbylabel &lt;username> with the username as the label to get the "credit" amount of the account.  You need to keep a "debit" amount in your database.  The current balance of the account is (credit - debit).  When the user spends money, you increase debit.

If you're requiring more than 0 confirmations, it's nice if you show the current balance (0 confirmations) and the available balance (1 or more confirmations), so they can immediately see that their payment is acknowledged.  Not all sites need to wait for confirmations, so the dual current & available should be optional.  Most sites selling digital goods are fine to accept 0 confirmations.

A nice sample app for this would be a simple bank site, which would have the above, plus the option to send a payment to a bitcoin address.  The sample code should be the simplest possible with the minimum extra stuff to make it a working site.

vekja.net is an example of a site like this.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=417.msg3579#msg3579>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/226/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Sample account system using JSON-RPC needed", BitcoinTalk, July 16, 2010. <https://bitcointalk.org/index.php?topic=417.msg3579#msg3579>
- **引用译文**：中本聪：《需要一个使用 JSON-RPC 的账户系统示例》，BitcoinTalk 论坛，2010 年 7 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/226-sample-account-system-using-json-rpc-needed.md>

---

[← 上一帖](225-re-proof-of-work-difficulty-increasing.md) · [返回帖文索引](README.md) · [下一帖 →](227-re-bitcoin-0-3-1-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
