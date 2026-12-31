# 回复：连接数

> **原文标题**：Re: Number of connections  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-21 03:43 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=58.msg413#msg413> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/63/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/32/#2> |
| 主题帖 | 连接数（topic 58）· [本项目中该主题帖的首帖](063-re-number-of-connections.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=58.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/32/) |

---

## 译文

节点一旦有了 15 个连接，就不再尝试主动发起连接。如果你能接受入站连接，那么其他节点连过来，你的连接数可以远超这个数；否则你的上限就是 15。

我不知道设置 15 个连接有什么特别的理由。也许应该是 10。

既然只能向外连接的节点现在多半一直处于或接近 15 个连接，你应该会逐渐稳定到一个均衡状态。45 这个数字意味着每 1 个能接受入站连接的节点对应 3 个只出不进的节点。

今后连接数将不再是衡量网络规模的好指标。应该有人定期用 IRC 连上 chat.freenode.net 的 bitcoin 频道，数一数用户数量。这样就能得到网络节点的总数（TOR 节点除外）。

区块生成又跑在计划进度之前了。大约 5 天后的下一次调整，难度又将迎来一次大幅上调。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Nodes stop trying to initiate connections once they have 15.  If you can accept incoming connections, then you can get well above that from nodes connecting to you, otherwise you max out at 15.

I don't know if there's any reason to have 15 connections.  Maybe it should be 10.

Since nodes that can only connect out are probably at or near 15 most of the time now, you should level off to an equilibrium.  45 suggests a ratio of 3 out-only nodes to every 1 in-accepting node.

The number of connections won't be a good gauge of the size of the network any more.  Someone should periodically IRC to the bitcoin channel on chat.freenode.net and count the number of users.  That gives you the total count of network nodes (except TOR nodes).

Block generation is again running ahead of pace.  We're in for another big step up in difficulty at the next adjustment in about 5 days.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=58.msg413#msg413>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/63/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Number of connections", BitcoinTalk, February 21, 2010. <https://bitcointalk.org/index.php?topic=58.msg413#msg413>
- **引用译文**：中本聪：《回复：连接数》，BitcoinTalk 论坛，2010 年 2 月 21 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/063-re-number-of-connections.md>

---

[← 上一帖](062-re-bitcoin-client-and-website-translation.md) · [返回帖文索引](README.md) · [下一帖 →](064-post-your-static-ip.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
