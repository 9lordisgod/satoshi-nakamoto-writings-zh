# 回复：Bitcoin 客户端被 IRC 引导频道封禁（k-lined）

> **原文标题**：Re: Bitcoin clients getting k-lined from the IRC bootstrapping channel  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-25 21:15 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=215.msg1779#msg1779> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/147/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/75/#6> |
| 主题帖 | Bitcoin 客户端被 IRC 引导频道封禁（k-lined）（topic 215）· [本项目中该主题帖的首帖](147-re-bitcoin-clients-getting-k-lined-from-the-irc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=215.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/75/) |

---

## 译文

MadHatter，关于当时发生了什么，我们需要更多细节。

0.2 和 0.3 都有不靠 IRC 的备用连接方式，只是连起来的速度要慢一些。

0.2 只要以前连接过，就能在没有 IRC 的情况下找到其他节点，但全新安装时，没有 IRC 就无法第一次发现整个网络。

0.3 也能在没有 IRC 的情况下引导。必要时它完全可以脱离 IRC 运行，但保留 IRC 作为冗余会更好。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

We need more details about what happened MadHatter.

Both 0.2 and 0.3 have a backup way of getting connected without IRC, it's just slower to get connected.

0.2 can find other nodes without IRC if it's ever been connected before, but a new install can't discover the network for the first time without IRC.

0.3 can also seed without IRC.  It can operate entirely without IRC if it needs to, but it's better having IRC for redundancy.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=215.msg1779#msg1779>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/147/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin clients getting k-lined from the IRC bootstrapping channel", BitcoinTalk, June 25, 2010. <https://bitcointalk.org/index.php?topic=215.msg1779#msg1779>
- **引用译文**：中本聪：《回复：Bitcoin 客户端被 IRC 引导频道封禁（k-lined）》，BitcoinTalk 论坛，2010 年 6 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/147-re-bitcoin-clients-getting-k-lined-from-the-irc.md>

---

[← 上一帖](146-re-0-3-almost-ready.md) · [返回帖文索引](README.md) · [下一帖 →](148-re-on-irc-bootstrapping.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
