# Bitcoin：P2P 货币的开源实现

> **原文标题**：Bitcoin open source implementation of P2P currency  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：P2P Foundation 论坛  
> **发表时间**：2009-02-11 22:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://p2pfoundation.ning.com/forum/topics/bitcoin-open-source> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/1/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/threads/1/#1> |
| 主题帖 | Bitcoin：P2P 货币的开源实现 · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/threads/1/) |

---

## 译文

我开发了一个新的开源 P2P 电子现金系统，名为 Bitcoin。它是完全去中心化的，没有中心服务器，也没有任何可信方，因为一切都基于密码学证明，而不是信任。不妨试一试，或者看看截图和设计论文：

Bitcoin v0.1 可在 [http://www.bitcoin.org](http://www.bitcoin.org) 下载

传统货币的根本问题在于，让它运转需要付出太多的信任。人们必须相信央行不会让货币贬值，可是法定货币的历史上充满了对这种信任的背弃。人们必须相信银行会保管好我们的钱、替我们电子化转账，可它们却在一波接一波的信贷泡沫中把钱放贷出去，留下的准备金只有寥寥一小部分。我们还得把自己的隐私托付给它们，相信它们不会放任身份窃贼掏空我们的账户。它们庞大的运营开销，让小额支付根本无从实现。

一代人之前，多用户分时计算机系统也曾面临类似的问题。在强加密出现之前，用户只能靠密码保护来保障自己文件的安全，把信息保密寄托在对系统管理员的信任上。隐私随时可能被管理员推翻——或者由他自行权衡隐私原则与其他顾虑后做出判断，或者奉上级之命。后来，强加密走向大众，信任不再被需要。数据可以被保护到其他人在物理上根本无法访问的程度，不管出于什么理由，不管借口多么动听，无论如何都不行。

是时候让货币也拥有同样的东西了。有了基于密码学证明、无需信任第三方中介的电子货币，资金就能安全，交易也能变得毫不费力。

这类系统的基本构件之一是数字签名。一枚数字币中包含其所有者的公钥。要转移这枚币，所有者将币连同下一任所有者的公钥一起签名。任何人都可以查验签名，验证所有权的链条。这种方式能很好地保护所有权，却留下一个大问题没有解决：双重支付（double-spending）。任何所有者都可以把已经花出去的币再次签名给另一个所有者，试图重新花一遍。通常的解决办法，是让一家拥有中央数据库的可信公司来检查双重支付，但这又回到了信任模型。公司处在中心位置，可以凌驾于用户之上，而维持公司运转所需的费用，也让小额支付变得不切实际。

Bitcoin 的解决办法，是用点对点网络来检查双重支付。简而言之，这个网络就像一台分布式时间戳服务器，给花掉一枚币的第一笔交易盖上时间戳。它利用了信息易于传播却难以压制的特性。至于具体如何运作，请看设计论文：[http://www.bitcoin.org/bitcoin.pdf](http://www.bitcoin.org/bitcoin.pdf)

最终得到的是一个没有单点故障的分布式系统。用户自己掌握着自己资金的密钥，彼此直接进行交易，由 P2P 网络帮助检查双重支付。

Satoshi Nakamoto

[http://www.bitcoin.org](http://www.bitcoin.org)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I've developed a new open source P2P e-cash system called Bitcoin. It's completely decentralized, with no central server or trusted parties, because everything is based on crypto proof instead of trust. Give it a try, or take a look at the screenshots and design paper:

Download Bitcoin v0.1 at [http://www.bitcoin.org](http://www.bitcoin.org)

The root problem with conventional currency is all the trust that's required to make it work. The central bank must be trusted not to debase the currency, but the history of fiat currencies is full of breaches of that trust. Banks must be trusted to hold our money and transfer it electronically, but they lend it out in waves of credit bubbles with barely a fraction in reserve. We have to trust them with our privacy, trust them not to let identity thieves drain our accounts. Their massive overhead costs make micropayments impossible.

A generation ago, multi-user time-sharing computer systems had a similar problem. Before strong encryption, users had to rely on password protection to secure their files, placing trust in the system administrator to keep their information private. Privacy could always be overridden by the admin based on his judgment call weighing the principle of privacy against other concerns, or at the behest of his superiors. Then strong encryption became available to the masses, and trust was no longer required. Data could be secured in a way that was physically impossible for others to access, no matter for what reason, no matter how good the excuse, no matter what.

It's time we had the same thing for money. With e-currency based on cryptographic proof, without the need to trust a third party middleman, money can be secure and transactions effortless.

One of the fundamental building blocks for such a system is digital signatures. A digital coin contains the public key of its owner. To transfer it, the owner signs the coin together with the public key of the next owner. Anyone can check the signatures to verify the chain of ownership. It works well to secure ownership, but leaves one big problem unsolved: double-spending. Any owner could try to re-spend an already spent coin by signing it again to another owner. The usual solution is for a trusted company with a central database to check for double-spending, but that just gets back to the trust model. In its central position, the company can override the users, and the fees needed to support the company make micropayments impractical.

Bitcoin's solution is to use a peer-to-peer network to check for double-spending. In a nutshell, the network works like a distributed timestamp server, stamping the first transaction to spend a coin. It takes advantage of the nature of information being easy to spread but hard to stifle. For details on how it works, see the design paper at [http://www.bitcoin.org/bitcoin.pdf](http://www.bitcoin.org/bitcoin.pdf)

The result is a distributed system with no single point of failure. Users hold the crypto keys to their own money and transact directly with each other, with the help of the P2P network to check for double-spending.

Satoshi Nakamoto

[http://www.bitcoin.org](http://www.bitcoin.org)

</details>

---

## 来源与引用

- **原始出处**：<http://p2pfoundation.ning.com/forum/topics/bitcoin-open-source>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/1/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin open source implementation of P2P currency", P2P Foundation, February 11, 2009. <http://p2pfoundation.ning.com/forum/topics/bitcoin-open-source>
- **引用译文**：中本聪：《Bitcoin：P2P 货币的开源实现》，P2P Foundation 论坛，2009 年 2 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/p2p-foundation/001-bitcoin-open-source-implementation-of-p2p.md>

---

（已是第一帖） · [返回帖文索引](README.md) · [下一帖 →](002-bitcoin-open-source-implementation-of-p2p.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
