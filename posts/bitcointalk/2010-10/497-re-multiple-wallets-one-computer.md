# 回复：一台电脑，多个钱包

> **原文标题**：Re: Multiple Wallets, one computer  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-24 19:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=665.msg18349#msg18349> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/497/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/158/#16> |
| 主题帖 | 一台电脑，多个钱包（topic 665）· [本项目中该主题帖的首帖](497-re-multiple-wallets-one-computer.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=665.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/158/) |

---

## 译文

我已经有了这类东西的开头。它和 Gavin 描述的基本一样。

再补充一些 RPC 接口：

move &lt;fromaccount> &lt;toaccount> &lt;amount>

从一个内部账户移动到另一个内部账户。我想空账户名（"“）会作为你的默认账户。如果你向某个用户出售了东西，可以这样执行：move ”theiraccount" "" 123.45。

"move" 是它的最佳名字吗？我避开 "transfer" 不用，因为它听起来太接近发送一笔交易了。

我在考虑新增一个函数 getaccountaddress，而不是重载 getnewaddress：

getaccountaddress &lt;account>

它会返回一个通过 getnewaddress &lt;account> 分配的地址。它会一直给出同一个地址，直到该地址收到钱，然后才会分配一个新地址。（它自动完成了我前段时间贴出的示例代码所做的事情）

有了这些命令，在简单场景下，你实现自己的网站时是否就可以不再需要自己的数据库了？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I have the beginning of something like this.  It's mostly like what Gavin described.

Some more rpc interface:

move &lt;fromaccount> &lt;toaccount> &lt;amount>

Move from one internal account to another.  I think blank account name ("") will be your default account.  If you sell something to a user, you could do move "theiraccount" "" 123.45.

Is "move" the best name for this?  I shied away from "transfer" because that sounds too close to sending a transaction.

I'm thinking a new function getaccountaddress instead of overloading getnewaddress:

getaccountaddress &lt;account>

Gives you an address allocated from getnewaddress &lt;account>.  It'll keep giving the same address until something is received on the address, then it allocates a new address.  (It automatically does what the sample code I posted some time ago did)

Would these commands make it possible in simple cases to implement your website without needing a database of your own?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=665.msg18349#msg18349>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/497/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Multiple Wallets, one computer", BitcoinTalk, October 24, 2010. <https://bitcointalk.org/index.php?topic=665.msg18349#msg18349>
- **引用译文**：中本聪：《回复：一台电脑，多个钱包》，BitcoinTalk 论坛，2010 年 10 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/497-re-multiple-wallets-one-computer.md>

---

[← 上一帖](496-re-suggestion-allow-short-messages-to-be-sent.md) · [返回帖文索引](README.md) · [下一帖 →](498-re-multiple-wallets-one-computer.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
