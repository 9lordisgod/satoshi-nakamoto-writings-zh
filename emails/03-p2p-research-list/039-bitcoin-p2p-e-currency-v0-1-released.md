# [p2p-research] Bitcoin P2P 电子货币 v0.1 发布

> **原文标题**：[p2p-research] Bitcoin P2P e-currency v0.1 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：P2P 研究邮件列表（P2P Research List）  
> **发表时间**：2009-02-13 18:52 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001371.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/39/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/threads/18/#001371> |

---

## 译文

宣布 Bitcoin 发布：一种新的开源点对点电子现金系统，完全去中心化，没有中央服务器，也没有可信方。用户掌握着自己资金的密码学密钥，彼此直接交易，由 P2P 网络帮助检查双重支付（double-spending）。

支持 Windows NT/2000/XP/Vista。附带开源的 C++ 代码。

下载：http://www.bitcoin.org

- 把文件解压到一个目录

- 运行 BITCOIN.EXE

- 它会自动连接到其他节点

如果你能让一个接受入站连接的节点持续运行，那真的是在帮网络的大忙。你防火墙上的 8333 端口需要保持开放，才能接收入站连接。

你可以让别人给你发一些币，也可以打开 Options->Generate Coins（生成比特币），让节点运行并生成区块。我把工作量证明难度（proof-of-work difficulty）在起步阶段设得容易得离谱，所以在开头的一小段时间里，一台典型的 PC 只用几个小时就能生成比特币。等竞争促使自动调整把难度推高之后，生成就会难得多。生成的比特币必须等待 120 个区块成熟之后才能花费。

发送钱有两种方式。如果接收方在线，你可以输入对方的 IP 地址，程序会去连接对方、获取一个新的公钥，并把交易连同附言一起发送过去。如果接收方不在线，可以发送到对方的比特币地址，也就是对方提供给你的、其公钥的哈希。对方下次连接并取到这笔交易所在的区块时就会收到它。这种方法的缺点是：不会发送附言信息；而且如果同一个地址被多次使用，可能会损失一点隐私。但当双方无法同时在线，或者接收方无法接收入站连接时，它是一个有用的替代方案。

总流通量将是 21,000,000 枚。这些币会在网络节点生成区块时分配给它们，每 4 年数量减半。

头 4 年：10,500,000 枚

接下来的 4 年：5,250,000 枚

再接下来的 4 年：2,625,000 枚

再接下来的 4 年：1,312,500 枚

依此类推……

等这些发完之后，如有需要，系统可以支持交易费（transaction fee）。这基于公开的市场竞争，而且很可能永远都会有节点愿意免费处理交易。

Satoshi Nakamoto

http://www.bitcoin.org

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Announcing the release of Bitcoin, a new open source peer-to-peer electronic cash system that's completely decentralized, with no central server or trusted parties.  Users hold the crypto keys to their own money and transact directly with each other, with the help of the P2P network to check for double-spending.

Windows NT/2000/XP/Vista.  Open source C++ code is included.

Download: http://www.bitcoin.org

- Unpack the files into a directory

- Run BITCOIN.EXE

- It automatically connects to other nodes

If you can keep a node running that accepts incoming connections, you'll really be helping the network a lot.  Port 8333 on your firewall needs to be open to receive incoming connections.

You can get coins by getting someone to send you some, or turn on Options->Generate Coins to run a node and generate blocks.  I made the proof-of-work difficulty ridiculously easy to start with, so for a little while in the beginning a typical PC will be able to generate coins in just a few hours.  It'll get a lot harder when competition makes the automatic adjustment drive up the difficulty.  Generated coins must wait 120 blocks to mature before they can be spent.

There are two ways to send money.  If the recipient is online, you can enter their IP address and it will connect, get a new public key and send the transaction with comments.  If the recipient is not online, it is possible to send to their Bitcoin address, which is a hash of their public key that they give you.  They'll receive the transaction the next time they connect and get the block it's in.  This method has the disadvantage that no comment information is sent, and a bit of privacy may be lost if the address is used multiple times, but it is a useful alternative if both users can't be online at the same time or the recipient can't receive incoming connections.

Total circulation will be 21,000,000 coins.  It'll be distributed to network nodes when they make blocks, with the amount cut in half every 4 years.

first 4 years: 10,500,000 coins

next 4 years: 5,250,000 coins

next 4 years: 2,625,000 coins

next 4 years: 1,312,500 coins

etc...

When that runs out, the system can support transaction fees if needed. It's based on open market competition, and there will probably always be nodes willing to process transactions for free.

Satoshi Nakamoto

http://www.bitcoin.org

</details>

---

## 来源与引用

- **原始出处**：<https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001371.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/p2p-research/39/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[p2p-research] Bitcoin P2P e-currency v0.1 released", P2P Research List, February 13, 2009. <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001371.html>
- **引用译文**：中本聪：《[p2p-research] Bitcoin P2P 电子货币 v0.1 发布》，P2P 研究邮件列表（P2P Research List），2009 年 2 月 13 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/03-p2p-research-list/039-bitcoin-p2p-e-currency-v0-1-released.md>

---

[← 上一封](038-bitcoin-open-source-implementation-of-p2p.md) · [返回邮件索引](README.md) · （已是最后一封）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
