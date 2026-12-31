# 回复：JSON-RPC 方法设想：列出晚于某个 txid 的交易

> **原文标题**：Re: JSON-RPC method idea: list transactions newer than a given txid  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-09 18:08 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2151.msg28640#msg28640> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/530/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/253/#17> |
| 主题帖 | JSON-RPC 方法设想：列出晚于某个 txid 的交易（topic 2151）· [本项目中该主题帖的首帖](524-re-json-rpc-method-idea-list-transactions-newer.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2151.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/253/) |

---

## 译文

**[引用 jgarzik 的发言（December 09, 2010, 12:58:05 AM）](https://bitcointalk.org/index.php?topic=2151.msg28330#msg28330)**

> 关于“晚于 &lt;txid> 的交易”，我同意你和 satoshi 的意见。我的 listtransactions（现在叫 xlisttransactions）补丁就刻意不带这个功能，也从来没有带过。

只要这个接口的定位是向用户展示最近 N 条交易历史这类用途，那就没问题——何况现在有了账户（Accounts）功能，用正确的方式做支付检测已经更容易了。

Gavin，能不能给 listtransactions 加一个选项，列出所有账户的交易？

我不确定这个接口可以长什么样，也许是：

listtransactions &lt;JSON null type> [count]

不过从命令行很难做到这一点。

我至今想不出一个好的接口方案，问题就在这里。也许可以设一个 "*" 特例，就像 "“ 那样。但那样一来，所有人都必须确保没有用户能创建名为 ”*" 的账户。

**[引用 jgarzik 的发言（December 09, 2010, 04:13:50 PM）](https://bitcointalk.org/index.php?topic=2151.msg28572#msg28572)**

> 当然，而且这一点用交易来追踪足够容易。

我不明白这件事用交易来追踪怎么就“容易”了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: jgarzik on December 09, 2010, 12:58:05 AM](https://bitcointalk.org/index.php?topic=2151.msg28330#msg28330)**

> I agree with you and satoshi about "txs after &lt;txid>".  My listtransactions (now xlisttransactions) patch pointedly does not have that feature, and never has.

As long as the interface is designed for things like showing the user the last N transactions history, it's fine, now that we have the Accounts feature making it easier to do payment detection the right way.

Gavin, could listtransactions have an option to list transactions for all accounts?

I'm not sure what the interface could be, maybe:

listtransactions &lt;JSON null type> [count]

It would be hard to do that from the command line though.

I can't think of a good solution for the interface, that's the problem.  Maybe "*" special case like "" is.  Everyone would have to make sure no user can create account name "*".

**[Quote from: jgarzik on December 09, 2010, 04:13:50 PM](https://bitcointalk.org/index.php?topic=2151.msg28572#msg28572)**

> Sure, and that's easy enough to track with transactions.

I don't get how that's "easy" to track with transactions.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2151.msg28640#msg28640>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/530/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC method idea: list transactions newer than a given txid", BitcoinTalk, December 9, 2010. <https://bitcointalk.org/index.php?topic=2151.msg28640#msg28640>
- **引用译文**：中本聪：《回复：JSON-RPC 方法设想：列出晚于某个 txid 的交易》，BitcoinTalk 论坛，2010 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/530-re-json-rpc-method-idea-list-transactions-newer.md>

---

[← 上一帖](529-re-version-0-3-18.md) · [返回帖文索引](README.md) · [下一帖 →](531-re-automated-nightly-builds.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
