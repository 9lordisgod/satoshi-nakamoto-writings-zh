# 回复：匿名性

> **原文标题**：Re: Anonymity  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-08 19:12 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=241.msg2071#msg2071> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/172/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/82/#15> |
| 主题帖 | 匿名性（topic 241）· [本项目中该主题帖的首帖](172-re-anonymity.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=241.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/82/) |

---

## 译文

很难想象互联网会被分割得密不透风。那必须是一个国家蓄意地、彻底地把自己与世界其他部分隔绝开来才行。

任何能同时接触到两边的节点都会自动把区块链传过来，比如有人用拨号调制解调器或卫星电话绕过封锁。只需要一个节点就能做到。任何想继续做生意的人都会有这个动力。

如果网络被分割之后又重新合并，较短分叉（fork）中那些不在较长分叉里的交易会被重新放回交易池（transaction pool），有资格进入以后的区块。它们的确认数会重新从零算起。

如果有人利用网络分割来双重支付（double-spend），使得同一笔钱在两边各有一次不同的花费，那么较短分叉中的那笔双重支付会落败，变成 0/未确认状态，并一直保持下去。

想利用网络分割来双重支付并不容易。如果两边根本无法通信，你要怎么把花费分别放到两边去？如果有办法通信，那很可能别人也在用同样的办法把区块链传过来。

你通常能知道自己是不是处在较小的一侧。比如，如果你的国家把自己与外界隔绝开来，那么世界其他部分就是较大的一侧。如果你处在较小的一侧，就应该假定没有任何东西得到确认。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's hard to imagine the Internet getting segmented airtight.  It would have to be a country deliberately and totally cutting itself off from the rest of the world.

Any node with access to both sides would automatically flow the block chain over, such as someone getting around the blockade with a dial-up modem or sat-phone.  It would only take one node to do it.  Anyone who wants to keep doing business would be motivated.

If the network is segmented and then recombines, any transactions in the shorter fork that were not also in the longer fork are released into the transaction pool again and are eligible to get into future blocks.  Their number of confirmations would start over.

If anyone took advantage of the segmentation to double-spend, such that there are different spends of the same money on each side, then the double-spends in the shorter fork lose out and go to 0/unconfirmed and stay that way.

It wouldn't be easy to take advantage of the segmentation to double-spend.  If it's impossible to communicate from one side to the other, how are you going to put a spend on each side?  If there is a way, then probably someone else is also using it to flow the block chain over.

You would usually know whether you're in the smaller segment.  For example, if your country cuts itself off from the rest of the world, the rest of the world is the larger segment.  If you're in the smaller segment, you should assume nothing is confirmed.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=241.msg2071#msg2071>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/172/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Anonymity", BitcoinTalk, July 8, 2010. <https://bitcointalk.org/index.php?topic=241.msg2071#msg2071>
- **引用译文**：中本聪：《回复：匿名性》，BitcoinTalk 论坛，2010 年 7 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/172-re-anonymity.md>

---

[← 上一帖](171-re-bitcoin-0-3-win64-broken-access-to-appdata-if.md) · [返回帖文索引](README.md) · [下一帖 →](173-re-bitcoin-0-3-win64-broken-access-to-appdata-if.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
