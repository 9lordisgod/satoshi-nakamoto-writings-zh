# 回复：TOR 与 I2P

> **原文标题**：Re: TOR and I2P  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-04 00:30 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=22.msg223#msg223> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/42/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/14/#8> |
| 主题帖 | TOR 与 I2P（topic 22）· [本项目中该主题帖的首帖](../2010-01/031-re-tor-and-i2p.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=22.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/14/) |

---

## 译文

使用代理端口 9050 时，Bitcoin 只会尝试连接 IRC 一次，然后就放弃，因为它知道多半永远都会失败——IRC 服务器封禁了所有 TOR 出口节点。如果你用的是其他端口，它会以为这可能只是一个普通的旧式常规代理，就会以越来越长的间隔不断重试 IRC。你不应该使用 Polipo 或 Privoxy，它们是 http 过滤器和缓存，只要对内容做了任何改动，就会破坏 Bitcoin 的消息。Bitcoin 可能正试图通过重新连接来克服这个问题。你应该使用 9050 端口。

正如 riX 所说，"is giving Tor only an IP address. Apps that do DNS..."这类警告完全不用担心。Bitcoin 在代理模式下根本不用 DNS。

由于 Bitcoin 无法通过 Tor 连上 IRC，它不知道当前哪些节点在线，只好尝试所有最近见过的节点。它一方面尽量节省连接尝试的次数，另一方面人们也希望它启动时能快速连上、掉线后能快速重连。它采用的算法是：一个 IP 距上次成功连接的时间越久，对它的尝试频率就越低。比如对一个 24 小时前见过的节点，两次连接尝试之间会等上 5 个小时。一旦它至少有 2 个连接，就不再尝试一周以上的节点；有 5 个连接时，则不再尝试 24 小时以上的节点。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

When using proxy port 9050, it will only make one attempt to connect to IRC, then give up, since it knows it will probably always fail because IRC servers ban all the TOR exit nodes.  If you're using another port, it would assume it might be a regular old normal proxy and would keep retrying IRC at longer and longer intervals.  You should not use Polipo or Privoxy as those are http filters and caches that would corrupt Bitcoin's messages if they make any changes.  Bitcoin might be trying to overcome it by reconnecting.  You should use port 9050.

As riX says, the "is giving Tor only an IP address. Apps that do DNS..." warnings are nothing to worry about.  Bitcoin doesn't use DNS at all in proxy mode.

Since Bitcoin can't get through to IRC through Tor, it doesn't know which nodes are currently online, so it has to try all the recently seen nodes.  It tries to conserve connection attempts as much as possible, but also people want it to connect quickly when they start it up and reconnect quickly if disconnected.  It uses an algorithm where it tries an IP less and less frequently the longer ago it was successful connected.  For example, for a node it saw 24 hours ago, it would wait 5 hours between connection attempts.  Once it has at least 2 connections, it won't try anything over a week old, and 5 connections it won't try anything over 24 hours old.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=22.msg223#msg223>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/42/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: TOR and I2P", BitcoinTalk, February 4, 2010. <https://bitcointalk.org/index.php?topic=22.msg223#msg223>
- **引用译文**：中本聪：《回复：TOR 与 I2P》，BitcoinTalk 论坛，2010 年 2 月 4 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/042-re-tor-and-i2p.md>

---

[← 上一帖](041-re-questions-about-addresses.md) · [返回帖文索引](README.md) · [下一帖 →](043-proof-of-work-difficulty-increasing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
