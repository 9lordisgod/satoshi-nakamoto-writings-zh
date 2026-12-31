# 回复：BitDNS 与比特币的泛化

> **原文标题**：Re: BitDNS and Generalizing Bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-09 22:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1790.msg28715#msg28715> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/533/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/244/#229> |
| 主题帖 | BitDNS 与比特币的泛化（topic 1790）· [本项目中该主题帖的首帖](532-re-bitdns-and-generalizing-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1790.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/244/) |

---

## 译文

**[引用 nanotube 的发言（December 09, 2010, 09:20:40 PM）](https://bitcointalk.org/index.php?topic=1790.msg28700#msg28700)**

> 看起来矿工基本上得去干“额外的工作”。如果 bitdns 挖矿不能从这些额外的工作中获得回报（这当然会拖慢主要的 bitcoin 工作），那矿工把 bitdns（以及其他各种侧链）包含进来的动力是什么？

动力就在于：同一份工作，还能额外从那些侧链获得回报。

你在生成比特币的同时，为什么不能凭*同一份工作*顺带拿到免费域名呢？

如果你现在每周生成 50 BTC，那么以后你可以同时得到 50 BTC 和一些域名。

你手里只有一份工作。解开它，就等于同时解开了 Bitcoin 和 BitDNS 各自的一个区块。概念上，两者通过一棵 Merkle 树绑在一起。要提交给 Bitcoin，就把 BitDNS 分支掰下来；要提交给 BitDNS，就把 Bitcoin 分支掰下来。

实际操作上，为了把它改造成适配 Bitcoin 的形式，BitDNS 那一边大概要多出约 200 个字节，但这没什么大不了的。你一直在说的是每个区块 50 个域名，相比之下，为向后兼容而在每个区块里付出的那 200 字节简直不值一提。如果我们足够在意节省这几个字节，甚至可以安排在遥远未来的某个区块，让 Bitcoin 升级为顶层带 Merkle 树的现代化布局。

注意，各条链位于这棵新 Merkle 树的下方。也就是说，Bitcoin 和 BitDNS 各自的区块内部有它们自己的链环。这与常见的时间戳服务器布局正好相反：那种布局里链在顶层，下面才是 Merkle 树，因为它形成的是一条共同的主链。而这是两个不共享链的时间戳服务器。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: nanotube on December 09, 2010, 09:20:40 PM](https://bitcointalk.org/index.php?topic=1790.msg28700#msg28700)**

> seems that the miner would have to basically do "extra work". and if there's no reward from the bitdns mining from the extra work (which of course, slows down the main bitcoin work), what would be a miner's incentive to include bitdns (and whatever other side chains) ?

The incentive is to get the rewards from the extra side chains also for the same work.

While you are generating bitcoins, why not also get free domain names for the *same work*?

If you currently generate 50 BTC per week, now you could get 50 BTC and some domain names too.

You have one piece of work.  If you solve it, it will solve a block from both Bitcoin and BitDNS.  In concept, they're tied together by a Merkle Tree.  To hand it in to Bitcoin, you break off the BitDNS branch, and to hand it in to BitDNS, you break off the Bitcoin branch.

In practice, to retrofit it for Bitcoin, the BitDNS side would have to have maybe ~200 extra bytes, but that's not a big deal.  You've been talking about 50 domains per block, which would dwarf that little 200 bytes per block for backward compatibility.  We could potentially schedule a far in future block when Bitcoin would upgrade to a modernised arrangement with the Merkle Tree on top, if we care enough about saving a few bytes.

Note that the chains are below this new Merkle Tree.  That is, each of Bitcoin and BitDNS have their own chain links inside their blocks.  This is inverted from the common timestamp server arrangement, where the chain is on top and then the Merkle Tree, because that creates one common master chain.  This is two timestamp servers not sharing a chain.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1790.msg28715#msg28715>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/533/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: BitDNS and Generalizing Bitcoin", BitcoinTalk, December 9, 2010. <https://bitcointalk.org/index.php?topic=1790.msg28715#msg28715>
- **引用译文**：中本聪：《回复：BitDNS 与比特币的泛化》，BitcoinTalk 论坛，2010 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/533-re-bitdns-and-generalizing-bitcoin.md>

---

[← 上一帖](532-re-bitdns-and-generalizing-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](534-re-fees-in-bitdns-confusion.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
