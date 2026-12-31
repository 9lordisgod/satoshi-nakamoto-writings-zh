# 回复：关于 IRC 引导

> **原文标题**：Re: On IRC bootstrapping  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-14 18:13 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=84.msg1579#msg1579> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/117/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/43/#14> |
| 主题帖 | 关于 IRC 引导（topic 84）· [本项目中该主题帖的首帖](../2010-03/092-re-on-irc-bootstrapping.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=84.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/43/) |

---

## 译文

Bitcoin 自带一个分布式地址目录，用的是 "addr" 消息。现在是时候把当前长期运行的静态节点列表写进代码里、作为引导种子了。我可以加上代码，让新节点不会优先一直连着种子节点，只是连上去取一份列表就走，这样不会给种子节点造成负担。

你觉得怎么样，我该不该接着把种子加进去？

它还是会先尝试 IRC。IRC 的优点是它列出的都是当前在线的节点，因为节点必须保持连接才能留在列表里；缺点是它是单一故障点。"addr" 机制没有单一故障点，但只能告诉你最近见到过哪些节点，所以连上会稍微慢一点，因为你尝试的一些节点可能已经下线了。两者结合，我们就能两全其美，整体健壮性也更强。

有没有人愿意志愿运行一台 IRC 服务器，以防 freenode 哪天嫌我们烦？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Bitcoin has its own distributed address directory using the "addr" message.  It's about time we coded in a list of the current long running static nodes to seed from.  I can add code so new nodes do not preferentially stay connected to the seed nodes, just connect and get the list, so it won't be a burden on them.

What do you think, should I go ahead with adding the seeds?

It'll still try IRC first.  The IRC has the advantage that it lists nodes that are currently online, since they have to stay connected to stay on the list, but the disadvantage that it's a single point of failure.  The "addr" system has no single point of failure, but can only tell you what nodes have recently been seen, so it takes a little longer to get connected since some of the nodes you try have gone offline.  The combination of the two gets us the best of both worlds and more total robustness.

Is there anyone who wants to volunteer to run an IRC server in case freenode gets tired of us?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=84.msg1579#msg1579>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/117/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: On IRC bootstrapping", BitcoinTalk, June 14, 2010. <https://bitcointalk.org/index.php?topic=84.msg1579#msg1579>
- **引用译文**：中本聪：《回复：关于 IRC 引导》，BitcoinTalk 论坛，2010 年 6 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/117-re-on-irc-bootstrapping.md>

---

[← 上一帖](116-re-website-translations.md) · [返回帖文索引](README.md) · [下一帖 →](118-re-hostnames-instead-of-ip-addresses.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
