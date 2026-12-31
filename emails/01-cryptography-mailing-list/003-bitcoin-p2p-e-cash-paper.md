# 比特币 P2P 电子现金论文

> **原文标题**：Bitcoin P2P e-cash paper  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2008-11-03 16:23 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2008-November/014818.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/3/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014818> |
| 回复对象 | John Levine，2008-11-03 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014817)） |
| 引用来源 | John Levine，2008-11-03 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/1/#014817)） |

---

## 译文

> > 只要诚实节点掌握着全网最多的算力，就能生成最长的链，并赶在所有攻击者前面。
>
> 但事实并非如此。坏人动辄掌握着由 100,000 台甚至更多机器组成的僵尸网络（zombie farm）。我认识的那些维护发垃圾邮件僵尸机器黑名单的人告诉我，他们经常一天就看到一百万台新僵尸机器。
>
> 这也是 hashcash 在今天的互联网上行不通的同一个原因——好人的计算火力远远比不上坏人。

谢谢你提出这一点。

我当初那句话其实说得不够强。真正的条件是：所有好人加起来的 CPU 算力，要超过任何一个单独的攻击者。

还会有很多规模不足以压过整个网络的较小僵尸网络，它们照样能靠生成比特币赚到钱。这些较小的僵尸网络就属于“诚实节点”。（我需要找一个比“诚实”更好的词。）较小的僵尸网络越是转而去生成比特币，压过整个网络的门槛就越高，从而让更大的僵尸网络也显得太小、压不过整个网络，那它们同样不如也去生成比特币。按照“长尾”理论，小型、中型以及只是相对较大的僵尸网络加在一起，数量应该远远超过最大的那个僵尸网络。

即使坏人真的压过了整个网络，他也并不能立刻发财。他能做到的，无非是把自己花出去的钱再拿回来，就像让一张支票跳票那样。要想利用这一点，他得先从商家那里买东西，等对方发货，然后压过整个网络，试图把付出去的钱再拿回来。我不认为他靠玩这种盗刷信用卡的把戏能赚到比生成比特币更多的钱。拥有那么大的僵尸网络，他生成的比特币会比其他所有人加起来还要多。

Bitcoin 网络说不定反而能减少垃圾邮件——因为它会把僵尸网络都吸引去生成比特币。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

> > As long as honest nodes control the most CPU power on the network, they can generate the longest chain and outpace any attackers.
>
> But they don't.  Bad guys routinely control zombie farms of 100,000 machines or more.  People I know who run a blacklist of spam sending zombies tell me they often see a million new zombies a day.
>
> This is the same reason that hashcash can't work on today's Internet -- the good guys have vastly less computational firepower than the bad guys.

Thanks for bringing up that point.

I didn't really make that statement as strong as I could have.  The requirement is that the good guys collectively have more CPU power than any single attacker.

There would be many smaller zombie farms that are not big enough to overpower the network, and they could still make money by generating bitcoins.  The smaller farms are then the "honest nodes".  (I need a better term than "honest")  The more smaller farms resort to generating bitcoins, the higher the bar gets to overpower the network, making larger farms also too small to overpower it so that they may as well generate bitcoins too.  According to the "long tail" theory, the small, medium and merely large farms put together should add up to a lot more than the biggest zombie farm.

Even if a bad guy does overpower the network, it's not like he's instantly rich.  All he can accomplish is to take back money he himself spent, like bouncing a check.  To exploit it, he would have to buy something from a merchant, wait till it ships, then overpower the network and try to take his money back.  I don't think he could make as much money trying to pull a carding scheme like that as he could by generating bitcoins.  With a zombie farm that big, he could generate more bitcoins than everyone else combined.

The Bitcoin network might actually reduce spam by diverting zombie farms to generating bitcoins instead.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2008-November/014818.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/3/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin P2P e-cash paper", Cryptography Mailing List, November 3, 2008. <http://www.metzdowd.com/pipermail/cryptography/2008-November/014818.html>
- **引用译文**：中本聪：《比特币 P2P 电子现金论文》，密码学邮件列表（Cryptography Mailing List），2008 年 11 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/003-bitcoin-p2p-e-cash-paper.md>

---

[← 上一封](002-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](004-bitcoin-p2p-e-cash-paper.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
