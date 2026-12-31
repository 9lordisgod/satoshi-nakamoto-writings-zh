# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-15 18:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014860.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/14/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014860> |
| 回复对象 | Ray Dillinger，2008-11-15 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014859)） |

---

## 译文

Ray Dillinger 写道：

> 一种做法是：让接收币的人生成一个非对称密钥对，然后把其中一半随交易一起公布。以后要花掉这枚币，他/她必须证明自己持有该非对称密钥对的另一半，办法很可能是用它给新卖家提供的密钥签名。

对，这就是 ECC 数字签名。每笔交易都用一个新的密钥对。

它算不上那种以化名标识个人身份的假名（pseudonymous），但至少有一点假名的意味：一枚币的下一次动作，可以被识别为出自这枚币的持有者。

> 嗯……我不知道这样我是否放心。你是说，系统不会去识别并排除不合作的节点？我怀疑这会惹出麻烦，还可能招来 DoS 攻击。

系统不依赖对任何人的识别。正如你所说，那是徒劳的，用马甲（sock puppet）就能轻易绕过。

能证明一个人真实存在的凭据，是他提供算力的能力。

> 等……等到什么？谁又能知道一笔交易何时才算变得不可撤销？“几个”区块是三个？三十个？一百个？这取决于节点数量吗？它与节点数是对数关系还是线性关系？

第 11 节计算了遭受攻击时的最坏情况。通常 5 到 10 个区块就够了。如果你卖的东西不值得别人为此发动网络规模的攻击来窃取，实践中你可以把等待缩得更短。

> 但是在没有身份的情况下，如果花费事后被判无效，而他们已经拿到了用双重支付换来的东西（网站访问权、下载，随便什么），那对他们没有任何坏处。商家只能拿着“无效”的币自认倒霉，除非他们等过那段神奇的“几个区块”（可他们又怎么知道是几个？）之后才把付款方视为已经付过钱。
>
> 如果消费者花掉币之后要等一个小时才能清算完毕、才能享用自己花钱买到的东西，他们是不会接受这种做法的。如果商家发现币因客户双重支付而无效、却没有任何办法向客户追款（拒付，chargeback），他们也不会接受。

这是一个属于第 2 版的问题，我相信对大多数应用来说都能解决得相当令人满意。

这场比赛比的是谁先把交易扩散到网络上。想想六度空间——它是指数式扩散的。大约只要 2 分钟，一笔交易就能扩散得足够广，让起步较晚的竞争者几乎没机会抢到多少节点，先发的那笔就已横扫整个网络。在这 2 分钟里，商家的节点可以监视有没有双重支付的交易出现。双重支付者没办法在不让商家收到的情况下把自己的备用交易发遍全世界，所以他只能等一等再动手。

如果真实交易到达了 90% 的节点，而双重支付的交易只到达 10%，那么双重支付者只有 10% 的机会赖掉付款，而有 90% 的机会钱照样被花掉。对几乎任何类型的商品来说，这对骗子都不划算。

像网站访问权或下载这类基于信息的商品是无法销赃的（non-fencible）。没人能靠偷网站访问权或下载内容来谋生。要偷那种东西，他们大可以去文件共享网络。对大多数即时访问的产品来说，偷窃的动机不会很大。

如果商家真的遇到了盗窃问题，可以让客户等 2 分钟，或者等一封电子邮件发来点什么，很多商家本来就是这么做的。如果真想做到最优，而且是一份大下载，一旦交易反馈为双重支付，可以中途取消下载。如果是网站访问权，通常让客户先访问 5 分钟、若交易被拒再切断访问，并不是什么大不了的事。反正很多这类网站本来就有免费试用。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Ray Dillinger wrote:

> One way to do this would be to have the person recieving the coin generate an asymmetric key pair, and then have half of it published with the transaction. In order to spend the coin later, s/he must demonstrate posession of the other half of the asymmetric key pair, probably by using it to sign the key provided by the new seller.

Right, it's ECC digital signatures.  A new key pair is used for every transaction.

It's not pseudonymous in the sense of nyms identifying people, but it is at least a little pseudonymous in that the next action on a coin can be identified as being from the owner of that coin.

> Mmmm. I don't know if I'm comfortable with that. You're saying there's no effort to identify and exclude nodes that don't cooperate? I suspect this will lead to trouble and possible DOS attacks.

There is no reliance on identifying anyone.  As you've said, it's futile and can be trivially defeated with sock puppets.

The credential that establishes someone as real is the ability to supply CPU power.

> Until.... until what? How does anybody know when a transaction has become irrevocable? Is "a few" blocks three? Thirty? A hundred? Does it depend on the number of nodes? Is it logarithmic or linear in number of nodes?

Section 11 calculates the worst case under attack.  Typically, 5 or 10 blocks is enough for that.  If you're selling something that doesn't merit a network-scale attack to steal it, in practice you could cut it closer.

> But in the absence of identity, there's no downside to them if spends become invalid, if they've already received the goods they double-spent for (access to website, download, whatever). The merchants are left holding the bag with "invalid" coins, unless they wait that magical "few blocks" (and how can they know how many?) before treating the spender as having paid.
>
> The consumers won't do this if they spend their coin and it takes an hour to clear before they can do what they spent their coin on. The merchants won't do it if there's no way to charge back a customer when they find the that their coin is invalid because the customer has doublespent.

This is a version 2 problem that I believe can be solved fairly satisfactorily for most applications.

The race is to spread your transaction on the network first.  Think 6 degrees of freedom -- it spreads exponentially.  It would only take something like 2 minutes for a transaction to spread widely enough that a competitor starting late would have little chance of grabbing very many nodes before the first one is overtaking the whole network. During those 2 minutes, the merchant's nodes can be watching for a double-spent transaction.  The double-spender would not be able to blast his alternate transaction out to the world without the merchant getting it, so he has to wait before starting.

If the real transaction reaches 90% and the double-spent tx reaches 10%, the double-spender only gets a 10% chance of not paying, and 90% chance his money gets spent.  For almost any type of goods, that's not going to be worth it for the scammer.

Information based goods like access to website or downloads are non-fencible.  Nobody is going to be able to make a living off stealing access to websites or downloads.  They can go to the file sharing networks to steal that.  Most instant-access products aren't going to have a huge incentive to steal.

If a merchant actually has a problem with theft, they can make the customer wait 2 minutes, or wait for something in e-mail, which many already do.  If they really want to optimize, and it's a large download, they could cancel the download in the middle if the transaction comes back double-spent.  If it's website access, typically it wouldn't be a big deal to let the customer have access for 5 minutes and then cut off access if it's rejected.  Many such sites have a free trial anyway.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014860.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/14/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 15, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014860.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/014-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](013-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](015-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
