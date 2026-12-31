# Bitcoin v0.1 发布

> **原文标题**：Bitcoin v0.1 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2009-01-08 19:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/16/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/2/#014994> |

---

## 译文

宣布 Bitcoin 首次发布：这是一种新的电子现金系统，使用点对点（peer-to-peer）网络来防止双重支付（double-spending）。它完全去中心化，没有服务器，也没有中央权威机构。

截图请见 bitcoin.org。

下载链接：

http://downloads.sourceforge.net/bitcoin/bitcoin-0.1.0.rar

目前只有 Windows 版。附带开源的 C++ 代码。

- 把文件解压到一个目录里

- 运行 BITCOIN.EXE

- 它会自动连接到其他节点

如果你能让一个接受传入连接的节点一直运行，那就实实在在地帮了网络一个大忙。防火墙需要开放 8333 端口，才能接收传入连接。

本软件仍处于 alpha 阶段，是实验性的。不能保证系统的状态在必要时不会需要在某个时刻重启，不过我已经竭尽所能，把可扩展性和版本机制都设计进去了。

获得比特币的途径有两种：让别人转一些给你，或者打开 Options->Generate Coins（生成比特币）运行一个节点来生成区块。我把工作量证明（proof-of-work）难度在起步阶段设得出奇地低，所以在最初的一小段时间里，一台典型的 PC 只用几个小时就能生成比特币。等竞争促使自动调整把难度推高之后，生成会变得难得多。生成的比特币必须等待 120 个区块成熟之后才能花费。

付款有两种方式。如果接收方在线，你可以输入对方的 IP 地址，程序会去连接，获取一个新的公钥，并把交易连同备注一起发过去。如果接收方不在线，也可以发送到对方的比特币地址，也就是对方提供给你的、其公钥的哈希。对方下次连接时会收到这笔交易，并拿到它所在的那个区块。这种方法的缺点是：不会随交易发送备注信息，而且同一个地址多次使用还会损失一点隐私；但如果双方无法同时在线，或者接收方无法接收传入连接，它就是一个有用的替代办法。

总流通量将是 21,000,000 枚比特币。这些币会在网络节点生成区块时分发到各节点手中，每 4 年数量减半。

前 4 年：10,500,000 枚

接下来 4 年：5,250,000 枚

接下来 4 年：2,625,000 枚

接下来 4 年：1,312,500 枚

以此类推……

等这些发完之后，如果需要，系统可以靠交易费（transaction fee）来支撑。这基于开放的市场竞争，而且很可能永远都会有节点愿意免费处理交易。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Announcing the first release of Bitcoin, a new electronic cash system that uses a peer-to-peer network to prevent double-spending. It's completely decentralized with no server or central authority.

See bitcoin.org for screenshots.

Download link:

http://downloads.sourceforge.net/bitcoin/bitcoin-0.1.0.rar

Windows only for now.  Open source C++ code is included.

- Unpack the files into a directory

- Run BITCOIN.EXE

- It automatically connects to other nodes

If you can keep a node running that accepts incoming connections, you'll really be helping the network a lot.  Port 8333 on your firewall needs to be open to receive incoming connections.

The software is still alpha and experimental.  There's no guarantee the system's state won't have to be restarted at some point if it becomes necessary, although I've done everything I can to build in extensibility and versioning.

You can get coins by getting someone to send you some, or turn on Options->Generate Coins to run a node and generate blocks.  I made the proof-of-work difficulty ridiculously easy to start with, so for a little while in the beginning a typical PC will be able to generate coins in just a few hours.  It'll get a lot harder when competition makes the automatic adjustment drive up the difficulty. Generated coins must wait 120 blocks to mature before they can be spent.

There are two ways to send money.  If the recipient is online, you can enter their IP address and it will connect, get a new public key and send the transaction with comments.  If the recipient is not online, it is possible to send to their Bitcoin address, which is a hash of their public key that they give you.  They'll receive the transaction the next time they connect and get the block it's in.  This method has the disadvantage that no comment information is sent, and a bit of privacy may be lost if the address is used multiple times, but it is a useful alternative if both users can't be online at the same time or the recipient can't receive incoming connections.

Total circulation will be 21,000,000 coins.  It'll be distributed to network nodes when they make blocks, with the amount cut in half every 4 years.

first 4 years: 10,500,000 coins

next 4 years: 5,250,000 coins

next 4 years: 2,625,000 coins

next 4 years: 1,312,500 coins

etc...

When that runs out, the system can support transaction fees if needed.  It's based on open market competition, and there will probably always be nodes willing to process transactions for free.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/16/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin v0.1 released", Cryptography Mailing List, January 8, 2009. <http://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html>
- **引用译文**：中本聪：《Bitcoin v0.1 发布》，密码学邮件列表（Cryptography Mailing List），2009 年 1 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/016-bitcoin-v0-1-released.md>

---

[← 上一封](015-bitcoin-p2p-e-cash-paper.md) · [返回邮件索引](README.md) · [下一封 →](017-bitcoin-v0-1-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
