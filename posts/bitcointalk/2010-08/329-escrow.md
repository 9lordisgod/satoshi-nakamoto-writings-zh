# 托管（Escrow）

> **原文标题**：Escrow  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-07 20:13 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=750.msg8140#msg8140> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/329/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/169/#1> |
| 主题帖 | 托管（Escrow）（topic 750）· [本项目中该主题帖的首帖](329-escrow.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=750.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/169/) |

---

## 译文

下面是一个概要，说明软件中有可能实现的那种托管交易。这还没有实现，我近期多半也没时间实现它，只是让大家知道什么是有可能的。

基本的托管：买方把一笔付款提交进托管。卖方收到一笔资金处于托管状态的交易，但在买方解锁之前他无法花费。此后买方可以随时释放这笔付款——也可能永远不释放。这不允许买方把钱拿回去，但确实给了他一个选项：出于怨恨而永远不释放，从而把钱白白烧掉。卖方则可以选择把钱释放回给买方。

虽然这个系统不能保证交易双方免受损失，但它让作弊无利可图。

如果卖方不发货，他就拿不到钱。买方的钱还是会打水漂，但至少卖方没有任何金钱上的动机去坑他。

买方无法靠不付款获利。他拿不回托管资金。他也不会因为资金不足而付不了款。卖方可以看到，资金已经提交绑定到他的密钥上，不可能被发送给其他任何人。

当然，经济学家会说，一个欺诈的卖方可以开始讨价还价，比如“把钱释放了，我退你一半”，但到了那一步，信任已所剩无几、怨恨又如此之深，谈判多半不会发生。一个骗子既然已经为了把钱偷到手而食言，又究竟为什么会信守承诺退你一半呢？我认为对于金额不大的情况，几乎所有人都会仅凭原则就拒绝。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Here's an outline of the kind of escrow transaction that's possible in software.  This is not implemented and I probably won't have time to implement it soon, but just to let you know what's possible.

The basic escrow: The buyer commits a payment to escrow. The seller receives a transaction with the money in escrow, but he can't spend it until the buyer unlocks it. The buyer can release the payment at any time after that, which could be never. This does not allow the buyer to take the money back, but it does give him the option to burn the money out of spite by never releasing it. The seller has the option to release the money back to the buyer.

While this system does not guarantee the parties against loss, it takes the profit out of cheating.

If the seller doesn't send the goods, he doesn't get paid. The buyer would still be out the money, but at least the seller has no monetary motivation to stiff him.

The buyer can't benefit by failing to pay. He can't get the escrow money back. He can't fail to pay due to lack of funds. The seller can see that the funds are committed to his key and can't be sent to anyone else.

Now, an economist would say that a fraudulent seller could start negotiating, such as "release the money and I'll give you half of it back", but at that point, there would be so little trust and so much spite that negotiation is unlikely. Why on earth would the fraudster keep his word and send you half if he's already breaking his word to steal it? I think for modest amounts, almost everyone would refuse on principle alone.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=750.msg8140#msg8140>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/329/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Escrow", BitcoinTalk, August 7, 2010. <https://bitcointalk.org/index.php?topic=750.msg8140#msg8140>
- **引用译文**：中本聪：《托管（Escrow）》，BitcoinTalk 论坛，2010 年 8 月 7 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/329-escrow.md>

---

[← 上一帖](328-re-a-proposal-for-a-semi-automated-escrow.md) · [返回帖文索引](README.md) · [下一帖 →](330-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
