# 回复：Tor 连接不可靠，很多种子节点离线

> **原文标题**：Re: Tor connections not working reliably, many seednodes offline  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-06 17:36 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1375.msg15682#msg15682> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/488/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/234/#4> |
| 主题帖 | Tor 连接不可靠，很多种子节点离线（topic 1375）· [本项目中该主题帖的首帖](488-re-tor-connections-not-working-reliably-many.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1375.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/234/) |

---

## 译文

也许你只是运气不好，碰上了一个没有反向解析的出口节点。

从 IRC 服务器的响应看，它并不像是因此把你断开的。那之后本应接着出现 IRC SENDING: NICK，但没有出现，于是就超时了。

我看出了问题。IRC 代码会寻找各种短语，用来判断服务器什么时候准备好接收你的 NICK，但它并没有在找那一个特定的短语。我会把它修好。

我不确定是否真的需要等服务器查完主机名再发送 nick。

第一次用 TOR 连接、不得不靠种子节点的时候，你花了多久才连上？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Maybe you were just unlucky to have an exit node without reverse lookup.

The IRC server's response doesn't look like it was disconnecting you for that.  It's supposed to go IRC SENDING: NICK after that, and it doesn't so it gets timed out.

I see the problem.  The IRC code is looking for various phrases to see when the server is ready to receive your NICK, but it's not looking for that particular phrase.  I'll fix it.

I don't know if it's really required to wait for the server to finish looking up hostname before sending nick.

How long did it take to get connected with TOR the first time, having to use the seed nodes?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1375.msg15682#msg15682>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/488/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Tor connections not working reliably, many seednodes offline", BitcoinTalk, October 6, 2010. <https://bitcointalk.org/index.php?topic=1375.msg15682#msg15682>
- **引用译文**：中本聪：《回复：Tor 连接不可靠，很多种子节点离线》，BitcoinTalk 论坛，2010 年 10 月 6 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/488-re-tor-connections-not-working-reliably-many.md>

---

[← 上一帖](487-re-i-broke-my-wallet-sends-never-confirm-now.md) · [返回帖文索引](README.md) · [下一帖 →](489-re-the-niche-list.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
