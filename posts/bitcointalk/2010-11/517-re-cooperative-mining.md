# 回复：合作挖矿

> **原文标题**：Re: Cooperative mining  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-28 16:03 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1976.msg25119#msg25119> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/517/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/250/#35> |
| 主题帖 | 合作挖矿（topic 1976）· [本项目中该主题帖的首帖](517-re-cooperative-mining.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1976.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/250/) |

---

## 译文

ribuck 的描述完全准确。

矿池运营者可以修改他们的 getwork，让它多接受一个参数：你的份额（share）要发送到哪个地址。

对矿池运营者来说，简单的做法是等下一个区块被找到，然后按下面的比例分配：

用户近似命中数/所有人近似命中总数

这样起步更简单也更安全。它还有一个好处：同一个用户的多次命中可以合并成一笔交易。你的命中通常有很多会来自同一些人。

即时满足的做法，是每出现一个近似命中就立即支付一笔固定金额，由运营者承担随机性带来的风险——在找到区块之前，近似命中可能多一些也可能少一些。

无论哪种做法，提交了最终解开区块那一击的用户都应该先从总盘中拿走一笔额外奖励，比如 10 BTC。

新用户其实根本不需要 Bitcoin 软件。他们可以下载一个矿工程序，在 mtgox 或 mybitcoin 上创建账户，把充值地址填进矿工程序，再把它指向任何人的矿池服务器。矿工程序说找到了东西之后，过一会儿账户里就会冒出几个币。

写矿工程序的人最好确保绝不出现近似命中的误报。用户要靠这一点来检查矿池运营者有没有作弊。如果矿工程序错误地报告找到了东西，用户到账户里一看什么都没有，就会对矿池运营者发火。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

ribuck's description is spot on.

Pool operators can modify their getwork to take one additional parameter, the address to send your share to.

The easy way for the pool operator would be to wait until the next block is found and divy it up proportionally as:

user's near-hits/total near-hits from everyone

That would be easier and safer to start up.  It also has the advantage that multiple hits from the same user can be combined into one transaction.  A lot of your hits will usually be from the same people.

The instant gratification way would be to pay a fixed amount for each near-hit immediately, and the operator takes the risk from randomness of having more or less near-hits before a block is found.

Either way, the user who submits the hit that solves the block should get an extra amount off the top, like 10 BTC.

New users wouldn't really even need the Bitcoin software.  They could download a miner, create an account on mtgox or mybitcoin, enter their deposit address into the miner and point it at anyone's pool server.  When the miner says it found something, a while later a few coins show up in their account.

Miner writers better make sure they never false-positive near-hits.  Users will depend on that to check if the pool operator is cheating them.  If the miner wrongly says it found something, users will look in their account, not find anything, and get mad at the pool operator.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1976.msg25119#msg25119>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/517/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Cooperative mining", BitcoinTalk, November 28, 2010. <https://bitcointalk.org/index.php?topic=1976.msg25119#msg25119>
- **引用译文**：中本聪：《回复：合作挖矿》，BitcoinTalk 论坛，2010 年 11 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/517-re-cooperative-mining.md>

---

[← 上一帖](516-re-new-demonstration-cpu-miner-available.md) · [返回帖文索引](README.md) · [下一帖 →](518-re-rfc-ship-block-chain-1-74000-with-release.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
