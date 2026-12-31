# 回复：BitDNS 与比特币的泛化

> **原文标题**：Re: BitDNS and Generalizing Bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-10 17:29 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1790.msg28917#msg28917> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/535/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/244/#246> |
| 主题帖 | BitDNS 与比特币的泛化（topic 1790）· [本项目中该主题帖的首帖](532-re-bitdns-and-generalizing-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1790.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/244/) |

---

## 译文

把世界上每一种基于工作量证明（proof-of-work）的 quorum 系统都堆进同一个数据集，是没法扩展的。

Bitcoin 和 BitDNS 可以分开使用。用户不应该为了使用其中一个，就得把两者的全部内容都下载下来。BitDNS 的用户恐怕也不想把今后好几个互不相关的网络决定堆进来的东西全都下载一遍。

各个网络需要有各自独立的命运。BitDNS 用户对添加任何大型数据功能可能完全宽容，因为所需的域名注册机构相对很少；而 Bitcoin 用户在限制链的大小上却可能变得越来越专制，好让大量用户和小型设备都能轻松使用。

对能否用比特币安全购买域名的担心，不过是个转移视线的话题。比特币很容易就能换成其他不可抵赖的商品。

如果你还在为此担心，从密码学上讲，是可以做到无风险交易的。双方会在两边各自构造好交易，使得当双方都在交易上签名之后，第二个签名者的签名会触发两笔交易同时释放。第二个签名者不可能只释放其中一笔而不释放另一笔。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Piling every proof-of-work quorum system in the world into one dataset doesn't scale.

Bitcoin and BitDNS can be used separately.  Users shouldn't have to download all of both to use one or the other.  BitDNS users may not want to download everything the next several unrelated networks decide to pile in either.

The networks need to have separate fates.  BitDNS users might be completely liberal about adding any large data features since relatively few domain registrars are needed, while Bitcoin users might get increasingly tyrannical about limiting the size of the chain so it's easy for lots of users and small devices.

Fears about securely buying domains with Bitcoins are a red herring.  It's easy to trade Bitcoins for other non-repudiable commodities.

If you're still worried about it, it's cryptographically possible to make a risk free trade.  The two parties would set up transactions on both sides such that when they both sign the transactions, the second signer's signature triggers the release of both.  The second signer can't release one without releasing the other.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1790.msg28917#msg28917>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/535/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: BitDNS and Generalizing Bitcoin", BitcoinTalk, December 10, 2010. <https://bitcointalk.org/index.php?topic=1790.msg28917#msg28917>
- **引用译文**：中本聪：《回复：BitDNS 与比特币的泛化》，BitcoinTalk 论坛，2010 年 12 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/535-re-bitdns-and-generalizing-bitcoin.md>

---

[← 上一帖](534-re-fees-in-bitdns-confusion.md) · [返回帖文索引](README.md) · [下一帖 →](536-accounts-example-code.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
