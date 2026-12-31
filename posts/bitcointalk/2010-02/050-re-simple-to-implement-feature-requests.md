# 回复：几个容易实现的功能请求

> **原文标题**：Re: Simple to implement feature requests  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-08 16:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=46.msg284#msg284> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/50/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/25/#2> |
| 主题帖 | 几个容易实现的功能请求（topic 46）· [本项目中该主题帖的首帖](050-re-simple-to-implement-feature-requests.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=46.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/25/) |

---

## 译文

有这样的命令行选项：

bitcoin -addnode=1.2.3.4    告诉 bitcoin 一个可以连接的节点

bitcoin -connect=1.2.3.4    只连接到指定的节点

这些选项可以同时使用多个，例如

bitcoin -connect=(第一个要试的) -connect=(下一个要试的) ...

你可以在 -connect 里指定不可路由的 IP，比如 192.168.x.x。所以如果你有一组服务器集群，想让其中一台连接外部世界、其余的都连接这台服务器，就可以这么做。

特别是，如果你打算一直通过 TOR 连接，就需要 -addnode，因为 IRC 服务器封禁了所有 TOR 出口节点。要通过 TOR 连接，可以这样：

bitcoin -proxy=127.0.0.1:9050 -addnode=212.159.72.216

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

There are command line options:

bitcoin -addnode=1.2.3.4    to tell bitcoin about a node to connect to

bitcoin -connect=1.2.3.4    connect only to the specified node(s)

You can use more than one of these, for instance

bitcoin -connect=(first to try) -connect=(next to try) ...

You can specify non-routable IPs with -connect like 192.168.x.x, so if you had a server farm and you wanted one server to connect to the world and the rest to connect to the one server, you could do that.

In particular, -addnode is needed if you're always going to connect through TOR, since the IRC server blocks all the TOR exit nodes.  To connect through TOR, you could use:

bitcoin -proxy=127.0.0.1:9050 -addnode=212.159.72.216

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=46.msg284#msg284>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/50/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Simple to implement feature requests", BitcoinTalk, February 8, 2010. <https://bitcointalk.org/index.php?topic=46.msg284#msg284>
- **引用译文**：中本聪：《回复：几个容易实现的功能请求》，BitcoinTalk 论坛，2010 年 2 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/050-re-simple-to-implement-feature-requests.md>

---

[← 上一帖](049-bitcoin-client-and-website-translation.md) · [返回帖文索引](README.md) · [下一帖 →](051-re-deb-package.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
