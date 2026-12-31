# 回复：功能请求：限制连接数

> **原文标题**：Re: Feature Request: Limiting Connections  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-02 19:21 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=223.msg1924#msg1924> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/161/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/78/#5> |
| 主题帖 | 功能请求：限制连接数（topic 223）· [本项目中该主题帖的首帖](161-re-feature-request-limiting-connections.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=223.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/78/) |

---

## 译文

感谢你就此提供的反馈。

我们能做的一件事，是把出站连接数从 15 降到 10，甚至可能降到 5。当初选 15 是很随意的。只要足以保证冗余和消息的快速指数级传播就够了。10 仍然绰绰有余。5 应该也没问题。10 作为规整的整数很好，用户一看就知道连接是刻意停在这个数上的。

实现 UPnP 会有帮助，这样就会有更多接受入站连接的节点。你的连接数取决于接受入站的节点与只出不进的节点之比，再乘以 15。我们需要鼓励更多人接受入站连接。

我会实现一个功能：入站连接达到一定数量之后就不再接受新的入站连接。

你运行的是哪个版本？

有人知道 BitTorrent 这类典型的 P2P 软件的连接数最多能到多少吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Thanks for the feedback on this.

One thing we could do is lower the outbound connections from 15 to 10 or maybe even 5.  The choice of 15 was arbitrary.  It just needs to be enough for redundancy and fast exponential propagation of messages.  10 would still be plenty.  5 should be fine.  10 is good as a nice round number so users can see that it stopped intentionally.

It would help to implement UPnP so there would be more inbound accepting nodes.  Your number of connections is the ratio of inbound accepting nodes to out-only times 15.  We need to encourage more people to accept inbound connections.

I will implement a feature to stop accepting inbound connections once you hit a certain number.

Which version are you running?

Anyone know how many connections typical P2P software like BitTorrent can get up to?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=223.msg1924#msg1924>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/161/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Feature Request: Limiting Connections", BitcoinTalk, July 2, 2010. <https://bitcointalk.org/index.php?topic=223.msg1924#msg1924>
- **引用译文**：中本聪：《回复：功能请求：限制连接数》，BitcoinTalk 论坛，2010 年 7 月 2 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/161-re-feature-request-limiting-connections.md>

---

（已是第一帖） · [返回帖文索引](README.md) · [下一帖 →](162-re-1-3-almost-ready.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
