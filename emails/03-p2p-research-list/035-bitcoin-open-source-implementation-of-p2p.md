# [p2p-research] Bitcoin：P2P 货币的开源实现

> **原文标题**：[p2p-research] Bitcoin open source implementation of P2P currency  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：P2P 研究邮件列表（P2P Research List）  
> **发表时间**：2009-02-11 22:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001347.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/35/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/threads/17/#001347> |

---

## 译文

我开发了一种新的开源 P2P 电子现金系统，名为 Bitcoin。它是完全去中心化的，没有中央服务器，也没有可信方，因为一切都基于密码学证明（crypto proof）而不是信任。欢迎试用，或者看看截图和设计论文（design paper）：

到 http://www.bitcoin.org 下载 Bitcoin v0.1

传统货币的根本问题，是让它运转起来所需的全部信任。人们必须相信央行不会让货币贬值，但法定货币的历史上充满了对这种信任的背弃。人们必须相信银行会保管我们的钱并电子化地转移，但它们却在一波波信贷泡沫中把钱放贷出去，准备金只有薄薄的一层。我们还得把隐私托付给它们，相信它们不会放任身份窃贼掏空我们的账户。它们庞大的开销成本让小额支付（micropayment）变得不可能。

一代人之前，多用户分时计算机系统也遇到过类似的问题。在强加密出现之前，用户只能依靠密码保护来保障自己文件的安全，把信息的私密性托付给系统管理员。隐私总是可以被管理员凌驾其上：他可以凭自己的判断，在隐私原则与其他顾虑之间权衡取舍，也可能只是奉上级之命。后来，强加密对大众开放了，信任就不再需要了。数据可以这样来保护：无论出于什么理由、无论借口多么动听、无论怎样，其他人在物理上都不可能访问。

是时候让钱也拥有同样的东西了。有了基于密码学证明的电子货币，不再需要信任第三方中介，资金就能安全，交易也能轻松完成。

这类系统的一个基本构件是数字签名。一枚数字币包含其所有者的公钥。要转移这枚币，所有者把币和下一个所有者的公钥一起签名。任何人都可以检查这些签名，验证所有权链条。它很好地保障了所有权，但留下一个大问题没有解决：双重支付（double-spending）。任何所有者都可以试着把已经花出去的币再次签名给另一个所有者，进行重复花费。通常的解决办法是让一家拥有中央数据库的可信公司来检查双重支付，但这又回到了信任模型。凭借中心地位，这家公司可以凌驾于用户之上，而支撑这家公司所需的费用也让小额支付变得不切实际。

Bitcoin 的解决办法是用点对点网络来检查双重支付。简而言之，这个网络就像一台分布式时间戳服务器（distributed timestamp server），给花费某枚币的第一笔交易盖上时间戳。它利用了信息“易于传播、难以压制”的天性。关于其工作原理的细节，请参见 http://www.bitcoin.org/bitcoin.pdf 上的设计论文。

最终得到的是一个没有单点故障的分布式系统。用户掌握着自己资金的密码学密钥，彼此直接交易，由 P2P 网络帮助检查双重支付。

Satoshi Nakamoto

http://www.bitcoin.org

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I've developed a new open source P2P e-cash system called Bitcoin.  It's completely decentralized, with no central server or trusted parties, because everything is based on crypto proof instead of trust.  Give it a try, or take a look at the screenshots and design paper:

Download Bitcoin v0.1 at http://www.bitcoin.org

The root problem with conventional currency is all the trust that's required to make it work.  The central bank must be trusted not to debase the currency, but the history of fiat currencies is full of breaches of that trust.  Banks must be trusted to hold our money and transfer it electronically, but they lend it out in waves of credit bubbles with barely a fraction in reserve.  We have to trust them with our privacy, trust them not to let identity thieves drain our accounts. Their massive overhead costs make micropayments impossible.

A generation ago, multi-user time-sharing computer systems had a similar problem.  Before strong encryption, users had to rely on password protection to secure their files, placing trust in the system administrator to keep their information private.  Privacy could always be overridden by the admin based on his judgment call weighing the principle of privacy against other concerns, or at the behest of his superiors.  Then strong encryption became available to the masses, and trust was no longer required.  Data could be secured in a way that was physically impossible for others to access, no matter for what reason, no matter how good the excuse, no matter what.

It's time we had the same thing for money.  With e-currency based on cryptographic proof, without the need to trust a third party middleman, money can be secure and transactions effortless.

One of the fundamental building blocks for such a system is digital signatures.  A digital coin contains the public key of its owner.  To transfer it, the owner signs the coin together with the public key of the next owner.  Anyone can check the signatures to verify the chain of ownership.  It works well to secure ownership, but leaves one big problem unsolved: double-spending.  Any owner could try to re-spend an already spent coin by signing it again to another owner.  The usual solution is for a trusted company with a central database to check for double-spending, but that just gets back to the trust model.  In its central position, the company can override the users, and the fees needed to support the company make micropayments impractical.

Bitcoin's solution is to use a peer-to-peer network to check for double-spending.  In a nutshell, the network works like a distributed timestamp server, stamping the first transaction to spend a coin.  It takes advantage of the nature of information being easy to spread but hard to stifle.  For details on how it works, see the design paper at http://www.bitcoin.org/bitcoin.pdf

The result is a distributed system with no single point of failure. Users hold the crypto keys to their own money and transact directly with each other, with the help of the P2P network to check for double-spending.

Satoshi Nakamoto

http://www.bitcoin.org

</details>

---

## 来源与引用

- **原始出处**：<https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001347.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/p2p-research/35/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[p2p-research] Bitcoin open source implementation of P2P currency", P2P Research List, February 11, 2009. <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001347.html>
- **引用译文**：中本聪：《[p2p-research] Bitcoin：P2P 货币的开源实现》，P2P 研究邮件列表（P2P Research List），2009 年 2 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/03-p2p-research-list/035-bitcoin-open-source-implementation-of-p2p.md>

---

（已是第一封） · [返回邮件索引](README.md) · [下一封 →](036-bitcoin-open-source-implementation-of-p2p.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
