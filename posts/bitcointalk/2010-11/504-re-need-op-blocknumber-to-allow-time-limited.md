# 回复：需要 OP_BLOCKNUMBER 来支持带“时间”限制的交易

> **原文标题**：Re: Need OP_BLOCKNUMBER to allow "time" limited transactions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-15 18:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1786.msg22119#msg22119> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/504/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/243/#6> |
| 主题帖 | 需要 OP_BLOCKNUMBER 来支持带“时间”限制的交易（topic 1786）· [本项目中该主题帖的首帖](504-re-need-op-blocknumber-to-allow-time-limited.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1786.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/243/) |

---

## 译文

我们无法安全地实现 OP\_BLOCKNUMBER。如果在网络分段之后发生区块链重组，交易需要能够进入更靠后的区块。OP\_BLOCKNUMBER 交易和所有依赖它的交易都会失效。这对这些币后来的持有者不公平，而他们并没有参与那笔限时交易。

nTimeLock 的方向正好相反。它是一笔处于开放状态的交易，在截止期限之前可以不断用新版本替换。它在锁定之前无法被记录。截止期限到来时版本最高的那笔会被记录下来。举例来说，可以用它写一笔托管（escrow）交易：只要在截止期限之前没有被撤销，它就会自动永久锁定并得到执行。这个特性还没有启用或使用，但支持代码已经就位，以后可以把它实现出来。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

We can't safely do OP\_BLOCKNUMBER.  In the event of a block chain reorg after a segmentation, transactions need to be able to get into the chain in a later block.  The OP\_BLOCKNUMBER transaction and all its dependants would become invalid.  This wouldn't be fair to later owners of the coins who weren't involved in the time limited transaction.

nTimeLock does the reverse.  It's an open transaction that can be replaced with new versions until the deadline.  It can't be recorded until it locks.  The highest version when the deadline hits gets recorded.  It could be used, for example, to write an escrow transaction that will automatically permanently lock and go through unless it is revoked before the deadline.  The feature isn't enabled or used yet, but the support is there so it could be implemented later.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1786.msg22119#msg22119>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/504/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Need OP_BLOCKNUMBER to allow "time" limited transactions", BitcoinTalk, November 15, 2010. <https://bitcointalk.org/index.php?topic=1786.msg22119#msg22119>
- **引用译文**：中本聪：《回复：需要 OP_BLOCKNUMBER 来支持带“时间”限制的交易》，BitcoinTalk 论坛，2010 年 11 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/504-re-need-op-blocknumber-to-allow-time-limited.md>

---

[← 上一帖](503-re-some-testing-that-i-did-on-the-testnetwork-my.md) · [返回帖文索引](README.md) · [下一帖 →](505-re-transaction-spam-flood-attack-currently-under.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
