# 回复：0.3.13 版本，请升级

> **原文标题**：Re: Version 0.3.13, please upgrade  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-03 20:54 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1327.msg15136#msg15136> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/477/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/230/#19> |
| 主题帖 | 0.3.13 版本，请升级（topic 1327）· [本项目中该主题帖的首帖](472-version-0-3-13-please-upgrade.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1327.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/230/) |

---

## 译文

**[引用 theymos 的发言（October 03, 2010, 08:09:51 PM）](https://bitcointalk.org/index.php?topic=1327.msg15118#msg15118)**

> ArtForz 已经在免交易费运行了，他掌握着全网 20-30% 的算力（CPU power）。不过，最初发出那些坏交易的人已经删掉了自己的钱包，网络也已经忘记了这些历史交易，所以建立在它们之上的任何交易都不会得到确认。

在你的节点拥有一条能回溯到区块链的交易路径之前，交易不会被接受，也不会显示为 0/未确认。

你钱包里的交易还捆绑着抵达区块链所需的全部未记录交易。如果你有一笔显示为 0/未确认的交易，那么它所依赖的所有先前未记录交易你也都有，而且当你重新广播自己的交易时，也会把那些交易一并重新广播。

如果免交易费的区块已经生成过、却没起到作用，那我就需要查查是哪里出了问题。这是一段用得不多的代码。这些交易本应被记录进所有持有依赖它们的交易的人的钱包里。

**[引用 theymos 的发言（October 03, 2010, 08:09:51 PM）](https://bitcointalk.org/index.php?topic=1327.msg15118#msg15118)**

> 最初发出那些坏交易的人删掉了自己的钱包

唉……为什么不把钱包挪到一边、留着旧副本以防万一，而要删掉呢？你永远不应该删除钱包。

**[引用 tcatm 的发言（October 03, 2010, 08:10:47 PM）](https://bitcointalk.org/index.php?topic=1327.msg15119#msg15119)**

> 已经在跑了。应该在 3 小时内能找到一个区块。

收集重新广播来的交易可能需要一段时间。如果你能接受入站连接、从而监听到更多节点，会有帮助。就算你在 3 小时内就找到了区块，也请让它连续运行至少几天。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: theymos on October 03, 2010, 08:09:51 PM](https://bitcointalk.org/index.php?topic=1327.msg15118#msg15118)**

> ArtForz is already running with no fees, and he has 20-30% of the network's CPU power. The person who originally sent the broken transactions deleted his wallet, though, and the network has forgotten these historical transactions, so any transactions based on this won't confirm.

Transactions aren't accepted or displayed as 0/unconfirmed until your node has a path of transactions back to the block chain.

Any transactions in your wallet also have bundled with them all unrecorded transactions required to reach the block chain.  If you have a transaction that is displayed as 0/unconfirmed, then you have all the previous unrecorded transactions it depends on and you will also rebroadcast those transactions when you rebroadcast yours.

If a no-fee block has already been generated and hasn't helped, then I need to look at what's wrong.  It's a part of code that doesn't get much use.  They should be recorded in the wallets of everyone who has a transaction depending on them.

**[Quote from: theymos on October 03, 2010, 08:09:51 PM](https://bitcointalk.org/index.php?topic=1327.msg15118#msg15118)**

> The person who originally sent the broken transactions deleted his wallet

Sigh... why delete a wallet instead of moving it aside and keeping the old copy just in case?  You should never delete a wallet.

**[Quote from: tcatm on October 03, 2010, 08:10:47 PM](https://bitcointalk.org/index.php?topic=1327.msg15119#msg15119)**

> It's running. Should find a block within 3 hours.

It may take a while to collect re-broadcast transactions.  It'll help if you can accept inbound connections so you'll be listening to more nodes.  Even if you find a block in 3 hours, keep it running continuously for a few days at least.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1327.msg15136#msg15136>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/477/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Version 0.3.13, please upgrade", BitcoinTalk, October 3, 2010. <https://bitcointalk.org/index.php?topic=1327.msg15136#msg15136>
- **引用译文**：中本聪：《回复：0.3.13 版本，请升级》，BitcoinTalk 论坛，2010 年 10 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/477-re-version-0-3-13-please-upgrade.md>

---

[← 上一帖](476-re-version-0-3-13-please-upgrade.md) · [返回帖文索引](README.md) · [下一帖 →](478-re-increase-block-size-limit.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
