# 回复：关于 Bitcoin 的几个问题

> **原文标题**：Re: Questions about Bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-12-10 20:49 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=13.msg46#msg46> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/17/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/9/#2> |
| 主题帖 | 关于 Bitcoin 的几个问题（topic 13）· [本项目中该主题帖的首帖](017-re-questions-about-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=13.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/9/) |

---

## 译文

1-3：

要达到那种程度的匿名性，你需要通过 TOR 来连接，0.2 版就可以做到，离发布只有几个星期了。到时候我会贴出 TOR 的使用说明。

4：

0.1.5 版：备份整个 %appdata%\Bitcoin 目录。

0.2 版：只需备份 wallet.dat。

5：

办不到。整个设计就是为了不让那种做法得逞。

6：

那些币永远无法找回，总流通量也随之变少。由于实际流通量减少了，剩余所有的币都会略微更值钱。这正好与政府印钞时现有货币价值下跌的情形相反。

7：

目前是 29,296 个区块。流通量等于区块数乘以 50，所以当前流通量是 1,464,800 比特币。

如果你只有 24k 个区块，那一定是初始区块下载还没完成。退出 bitcoin 再重新启动。0.2 版的初始区块下载更好、更快。

8：

目前通常是几百个。现在很容易，但随着网络的壮大会越来越难。

9：

好问题，是 TCP。网站需要更新一下，写明是 TCP 端口 8333。

端口转发是为了让其他节点能连上你，它有助于你保持连接，因为你能够与更多的节点相连。通过 IP 地址接收付款也需要它。

10：

不行，其他节点不会接受那种东西。

开源意味着任何人都可以独立审查代码。如果是闭源的，谁也无法验证它的安全性。我认为对这种性质的程序来说，开源是必不可少的。

11：

慢的机器产出的币就少。产出与 CPU 速度成正比。

12：

还会有更多。

13：

它使用一个名为 Berkeley DB 的事务型数据库。系统崩溃时不会丢数据。交易一收到就立即写入数据库。

14：

目前你只需拿区块总数乘以 50。Bitcoin 网络到现在已经运行了将近一年。设计与编码始于 2007 年。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

1-3:

For that level of anonymity you need to connect through TOR, which will be possible with version 0.2, which is only a few weeks away.  I'll post TOR instructions at that time.

4:

Version 0.1.5: backup the whole %appdata%\Bitcoin directory.

Version 0.2: you can backup just wallet.dat.

5:

Nope.  The whole design is all about preventing that from working.

6:

Those coins can never be recovered, and the total circulation is less.  Since the effective circulation is reduced, all the remaining coins are worth slightly more.  It's the opposite of when a government prints money and the value of existing money goes down.

7:

It's currently 29,296 blocks.  The circulation is the number of blocks times 50, so the current circulation is 1,464,800 bc.

If you only have 24k blocks, it must not have finished the initial block download.  Exit bitcoin and start it again.  Version 0.2 is better/faster at the initial block download.

8:

Typically a few hundred right now.  It's easy now but it'll get harder as the network grows.

9:

Good question, it's TCP.  The website needs to be updated to say TCP port 8333.

The port forwarding is so other nodes can connect to you, so it helps you stay connected because you are able to be connected with more nodes.  You also need it to receive payments by IP address.

10:

No, the other nodes won't accept that.

Being open source means anyone can independently review the code.  If it was closed source, nobody could verify the security.  I think it's essential for a program of this nature to be open source.

11:

Slower machines produce fewer coins.  It's proportional to CPU speed.

12:

There are more coming.

13:

It uses a transactional database called Berkeley DB.  It will not lose data in a system crash.  Transactions are written to the database immediately when they're received.

14:

For now, you can just multiply the total blocks by 50.  The Bitcoin network has been running for almost a year now.  The design and coding started in 2007.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=13.msg46#msg46>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/17/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Questions about Bitcoin", BitcoinTalk, December 10, 2009. <https://bitcointalk.org/index.php?topic=13.msg46#msg46>
- **引用译文**：中本聪：《回复：关于 Bitcoin 的几个问题》，BitcoinTalk 论坛，2009 年 12 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-12/017-re-questions-about-bitcoin.md>

---

[← 上一帖](016-re-a-few-suggestions.md) · [返回帖文索引](README.md) · [下一帖 →](018-re-questions-about-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
