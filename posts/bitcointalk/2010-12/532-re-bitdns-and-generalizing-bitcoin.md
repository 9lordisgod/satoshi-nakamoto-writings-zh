# 回复：BitDNS 与比特币的泛化

> **原文标题**：Re: BitDNS and Generalizing Bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-09 21:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1790.msg28696#msg28696> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/532/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/244/#222> |
| 主题帖 | BitDNS 与比特币的泛化（topic 1790）· [本项目中该主题帖的首帖](532-re-bitdns-and-generalizing-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1790.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/244/) |

---

## 译文

我认为 BitDNS 可以是一个完全独立的网络、一条完全独立的区块链，同时又与 Bitcoin 共享算力（CPU power）。唯一的重叠之处，是让矿工能够同时为两个网络搜索工作量证明（proof-of-work）。

两个网络之间不需要任何协调。矿工并行地同时订阅两个网络。他们扫描 SHA，一旦命中，就有可能一举解开两边。如果其中一个网络难度较低，得到的解也可能只对其中一个网络有效。

我觉得可以由一个外部矿工程序对两个程序分别调用 getwork，再把工作合并起来。比如先调用 Bitcoin，从它那里拿到工作，再交给 BitDNS 的 getwork，合成一份合并后的工作。

这样网络不再彼此割裂，而是共享并增强彼此的总算力。这解决了一个问题：如果存在多个网络，一旦可用的算力联合起来对付其中一个，它们就会互相构成威胁。相反，世界上所有网络共享合并后的算力，总体强度因此提高。小网络也更容易起步，可以直接借助现成的矿工群体。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I think it would be possible for BitDNS to be a completely separate network and separate block chain, yet share CPU power with Bitcoin.  The only overlap is to make it so miners can search for proof-of-work for both networks simultaneously.

The networks wouldn't need any coordination.  Miners would subscribe to both networks in parallel.  They would scan SHA such that if they get a hit, they potentially solve both at once.  A solution may be for just one of the networks if one network has a lower difficulty.

I think an external miner could call getwork on both programs and combine the work.  Maybe call Bitcoin, get work from it, hand it to BitDNS getwork to combine into a combined work.

Instead of fragmentation, networks share and augment each other's total CPU power.  This would solve the problem that if there are multiple networks, they are a danger to each other if the available CPU power gangs up on one.  Instead, all networks in the world would share combined CPU power, increasing the total strength.  It would make it easier for small networks to get started by tapping into a ready base of miners.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1790.msg28696#msg28696>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/532/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: BitDNS and Generalizing Bitcoin", BitcoinTalk, December 9, 2010. <https://bitcointalk.org/index.php?topic=1790.msg28696#msg28696>
- **引用译文**：中本聪：《回复：BitDNS 与比特币的泛化》，BitcoinTalk 论坛，2010 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/532-re-bitdns-and-generalizing-bitcoin.md>

---

[← 上一帖](531-re-automated-nightly-builds.md) · [返回帖文索引](README.md) · [下一帖 →](533-re-bitdns-and-generalizing-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
