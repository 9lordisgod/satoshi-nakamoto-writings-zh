# [bitcoin-list] Bitcoin v0.1.2 现已可用

> **原文标题**：[bitcoin-list] Bitcoin v0.1.2 now available  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：bitcoin-list 邮件列表  
> **发表时间**：2009-01-11 22:32 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://sourceforge.net/p/bitcoin/mailman/message/21303153/> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/20/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/5/#21303153> |

---

## 译文

Bitcoin v0.1.2 现已可供下载。

下载链接请见：http://www.bitcoin.org

我迄今发现的所有问题，都出在自动寻找并连接其他节点的那段代码里，因为直到现在我才得以在真实环境中测试它。在真实的互联网上，连接被搞砸的花样要多得多。

已修复的 bug：

- 修复了各种让新节点难以发现其他可连接节点的问题。

- 如果你处在防火墙后面，之前只能接收一个连接，第二个连接会不停地断开又重连。

这些问题正在把网络搞得有点乱，而且会随着用户增多而恶化，所以请务必升级。

Satoshi Nakamoto

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Bitcoin v0.1.2 is now available for download.

See http://www.bitcoin.org for the download link.

All the problems I've been finding are in the code that automatically finds and connects to other nodes, since I wasn't able to test it in the wild until now.  There are many more ways for connections to get screwed up on the real Internet.

Bugs fixed:

- Fixed various problems that were making it hard for new nodes to see other nodes to connect to.

- If you're behind a firewall, it could only receive one connection, and the second connection would constantly disconnect and reconnect.

These problems are kind of screwing up the network and will get worse as more users arrive, so please make sure to upgrade.

Satoshi Nakamoto

</details>

---

## 来源与引用

- **原始出处**：<https://sourceforge.net/p/bitcoin/mailman/message/21303153/>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/20/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[bitcoin-list] Bitcoin v0.1.2 now available", bitcoin-list, January 11, 2009. <https://sourceforge.net/p/bitcoin/mailman/message/21303153/>
- **引用译文**：中本聪：《[bitcoin-list] Bitcoin v0.1.2 现已可用》，bitcoin-list 邮件列表，2009 年 1 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/02-bitcoin-list/020-bitcoin-v0-1-2-now-available.md>

---

[← 上一封](019-welcome.md) · [返回邮件索引](README.md) · [下一封 →](021-bitcoin-v0-1-alpha-release-notes.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
