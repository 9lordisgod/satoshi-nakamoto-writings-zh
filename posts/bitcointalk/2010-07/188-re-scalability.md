# 回复：可扩展性

> **原文标题**：Re: Scalability  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-14 21:10 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=286.msg2947#msg2947> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/188/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/85/#38> |
| 主题帖 | 可扩展性（topic 286）· [本项目中该主题帖的首帖](188-re-scalability.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=286.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/85/) |

---

## 译文

设计方案中勾勒了一种不需要完整区块链的轻量客户端（lightweight client）。在设计 PDF 里，它被称为简化支付验证（SPV）。轻量客户端可以收发交易，只是不能生成区块。它不需要信任某个节点来验证支付，仍然可以自己验证。

轻量客户端还没有实现，但计划是在需要它的时候再实现。目前大家都只是运行完整的网络节点。

我预计节点数永远不会超过 100K，可能还会更少。它会达到一种均衡状态，到那时再多加入节点就不值得了。其余的将是轻量客户端，数量可能达到数百万。

达到均衡规模时，许多节点会是服务器农场（server farm），农场里有一两个网络节点，通过局域网（LAN）给农场里其余的机器提供数据。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The design outlines a lightweight client that does not need the full block chain.  In the design PDF it's called Simplified Payment Verification.  The lightweight client can send and receive transactions, it just can't generate blocks.  It does not need to trust a node to verify payments, it can still verify them itself.

The lightweight client is not implemented yet, but the plan is to implement it when it's needed.  For now, everyone just runs a full network node.

I anticipate there will never be more than 100K nodes, probably less.  It will reach an equilibrium where it's not worth it for more nodes to join in.  The rest will be lightweight clients, which could be millions.

At equilibrium size, many nodes will be server farms with one or two network nodes that feed the rest of the farm over a LAN.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=286.msg2947#msg2947>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/188/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Scalability", BitcoinTalk, July 14, 2010. <https://bitcointalk.org/index.php?topic=286.msg2947#msg2947>
- **引用译文**：中本聪：《回复：可扩展性》，BitcoinTalk 论坛，2010 年 7 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/188-re-scalability.md>

---

[← 上一帖](187-re-hash-sec-throttling-for-democracy.md) · [返回帖文索引](README.md) · [下一帖 →](189-re-runaway-cpu-usage-for-64bit-bitcoin-linux.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
