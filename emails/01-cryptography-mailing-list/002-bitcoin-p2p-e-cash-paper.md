# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-03 01:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014815.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/2/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014815> |
| 回复对象 | James A. Donald，2008-11-02 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014814)） |

---

## 译文

> Satoshi Nakamoto 写道：
>
> > 我一直在设计一种新的电子现金系统，它是完全点对点的，不依赖任何可信第三方。
>>
> > 论文可从以下地址获取：
>>
> > http://www.bitcoin.org/bitcoin.pdf
>
> 我们非常非常需要这样一个系统，但按我对你的方案的理解，它似乎无法扩展到所需的规模。
>
> 可转让的工作量证明代币要想有价值，就必须具备货币价值。而要具备货币价值，就必须在一张非常大的网络中流转——比如一个类似 bittorrent 的文件交换网络。
>
> 要及时检测并拒绝双重支付（double-spending）事件，就必须掌握这笔交易中的币的大部分历史交易；若按最朴素的方式实现，这就要求每个对等节点都保存大部分历史交易，或至少是近期发生的大部分历史交易。如果有几亿人在做交易，那带宽开销会非常大——每个人都必须知道全部交易，或者其中相当大的一部分。

早在网络远远还没达到那个规模之前，用户就可以放心地使用简化支付验证（SPV，第 8 节）来检查双重支付，这只需要保存一条由区块头组成的链，大约每天 12KB。只有想创造新币的人才需要运行网络节点。起初，大多数用户都会运行网络节点；但当网络增长越过某个临界点之后，这件事就会越来越多地交给拥有专用硬件服务器集群的专家们去做。一个服务器集群只需要在网络上有一个节点，局域网中的其余机器都与这一个节点相连。

带宽可能没有你想的那么吓人。一笔典型的交易大约是 400 字节（ECC 相当紧凑）。每笔交易必须广播两次，就算每笔 1KB 吧。Visa 在 2008 财年处理了 370 亿笔交易，折合平均每天 1 亿笔。这么多交易将占用 100GB 带宽，相当于 12 张 DVD 或 2 部高清电影的容量，按当前价格计算大约是 18 美元的带宽。

就算网络真要长到那个规模，也得花上好几年，而到那时，在互联网上传 2 部高清电影大概已经不算什么大事了。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

> Satoshi Nakamoto wrote:
>
> > I've been working on a new electronic cash system that's fully peer-to-peer, with no trusted third party.
>>
> > The paper is available at:
>>
> > http://www.bitcoin.org/bitcoin.pdf
>
> We very, very much need such a system, but the way I understand your proposal, it does not seem to scale to the required size.
>
> For transferable proof of work tokens to have value, they must have monetary value.  To have monetary value, they must be transferred within a very large network - for example a file trading network akin to bittorrent.
>
> To detect and reject a double spending event in a timely manner, one must have most past transactions of the coins in the transaction, which, naively implemented, requires each peer to have most past transactions, or most past transactions that occurred recently. If hundreds of millions of people are doing transactions, that is a lot of bandwidth - each must know all, or a substantial part thereof.

Long before the network gets anywhere near as large as that, it would be safe for users to use Simplified Payment Verification (section 8) to check for double spending, which only requires having the chain of block headers, or about 12KB per day.  Only people trying to create new coins would need to run network nodes.  At first, most users would run network nodes, but as the network grows beyond a certain point, it would be left more and more to specialists with server farms of specialized hardware.  A server farm would only need to have one node on the network and the rest of the LAN connects with that one node.

The bandwidth might not be as prohibitive as you think.  A typical transaction would be about 400 bytes (ECC is nicely compact).  Each transaction has to be broadcast twice, so lets say 1KB per transaction.  Visa processed 37 billion transactions in FY2008, or an average of 100 million transactions per day.  That many transactions would take 100GB of bandwidth, or the size of 12 DVD or 2 HD quality movies, or about $18 worth of bandwidth at current prices.

If the network were to get that big, it would take several years, and by then, sending 2 HD movies over the Internet would probably not seem like a big deal.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014815.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/2/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 3, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014815.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/002-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](001-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](003-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
