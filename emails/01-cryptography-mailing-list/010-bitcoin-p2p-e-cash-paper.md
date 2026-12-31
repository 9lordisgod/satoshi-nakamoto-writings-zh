# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-10 22:18 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014843.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/10/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014843> |
| 回复对象 | James A. Donald，2008-11-09 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014841)） |

---

## 译文

James A. Donald 写道：

> 那么，在那场竞赛中落败的那枚币怎么样了？
>
> ……如果跑第二的那个人很可能会输掉他的币，那有点残酷。

当同一笔交易存在多个双重支付（double-spending）的版本时，有且只有一个会成为有效的。

收款方必须等上大约一个小时，才能相信这笔款是有效的。到那时，网络会把任何可能发生的双重支付竞赛分出胜负。

收到那笔最终失效的双重支付的人，从一开始就没觉得自己已经拿到了这笔钱。他的软件会把这笔交易从“未确认”显示成“无效”。如有必要，可以让 UI 把交易隐藏起来，直到它们在区块链中达到足够的深度。

> 此外，你对事件的描述隐含着对时序和比特币生成的限制——与一个新币的消息泛洪整个网络所需的时间相比，整个网络生成新币的速度是慢的

如果我没说清楚，抱歉。区块之间的目标时间大概会是 10 分钟。

每个区块都包含自己的创建时间。如果时间偏差超过 36 小时，其他节点就不会在它之上工作。如果最近 6*24*30 个区块的时间跨度少于 15 天，就说明区块生成得太快，工作量证明（proof-of-work）难度会翻倍。所有人都用同样的链数据做同样的计算，所以他们会在链上同一个环节得到同样的结果。

> 我们希望付款方能确信自己的交易是有效的，所需等待的只是一笔花费泛洪到网络的时间，而不是分支竞赛分出胜负的时间。

即时不可抵赖并不是一个特性，但即便如此，它仍比现有系统快得多。纸质支票可能在长达一两周之后才被退票。信用卡交易在长达 60 到 180 天之后仍可能被提出争议。而 Bitcoin 交易在一两个小时之内就能变得足够不可逆。

> 如果一个节点无视所有它不关心的花费，它并不会蒙受任何不利后果。

按照我最近提出的基于交易费（transaction fee）的激励系统，节点就会有激励把自己收到的所有付费交易都包含进来。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

James A. Donald wrote:

> So what happened to the coin that lost the race?
>
> ... it is a bit harsh if the guy who came second is likely to lose his coin.

When there are multiple double-spent versions of the same transaction, one and only one will become valid.

The receiver of a payment must wait an hour or so before believing that it's valid.  The network will resolve any possible double-spend races by then.

The guy who received the double-spend that became invalid never thought he had it in the first place.  His software would have shown the transaction go from "unconfirmed" to "invalid".  If necessary, the UI can be made to hide transactions until they're sufficiently deep in the block chain.

> Further, your description of events implies restrictions on timing and coin generation - that the entire network generates coins slowly compared to the time required for news of a new coin to flood the network

Sorry if I didn't make that clear.  The target time between blocks will probably be 10 minutes.

Every block includes its creation time.  If the time is off by more than 36 hours, other nodes won't work on it.  If the timespan over the last 6*24*30 blocks is less than 15 days, blocks are being generated too fast and the proof-of-work difficulty doubles.  Everyone does the same calculation with the same chain data, so they all get the same result at the same link in the chain.

> We want spenders to have certainty that their transaction is valid at the time it takes a spend to flood the network, not at the time it takes for branch races to be resolved.

Instantant non-repudiability is not a feature, but it's still much faster than existing systems.  Paper cheques can bounce up to a week or two later.  Credit card transactions can be contested up to 60 to 180 days later.  Bitcoin transactions can be sufficiently irreversible in an hour or two.

> If one node is ignoring all spends that it does not care about, it suffers no adverse consequences.

With the transaction fee based incentive system I recently posted, nodes would have an incentive to include all the paying transactions they receive.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014843.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/10/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 10, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014843.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/010-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](009-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](011-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
