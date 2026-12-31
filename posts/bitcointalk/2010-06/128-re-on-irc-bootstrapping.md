# 回复：关于 IRC 引导

> **原文标题**：Re: On IRC bootstrapping  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-18 17:28 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=84.msg1619#msg1619> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/128/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/43/#18> |
| 主题帖 | 关于 IRC 引导（topic 84）· [本项目中该主题帖的首帖](../2010-03/092-re-on-irc-bootstrapping.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=84.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/43/) |

---

## 译文

SVN 版本现在会优先使用 IRC，如果失败，就退回到一份硬编码的种子节点（seed node）列表。现在种子节点已经足够多，到下一个版本发布时，其中许多应该仍会在线。它只会短暂地连接某个种子节点获取地址列表，然后便断开，所以你的连接数会有一阵子回落到零。这种时候，请耐心等待。只有第一次连接时才慢。

这意味着 TOR 用户不再需要 -addnode 了，它会自动连上。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The SVN version now uses IRC first and if that fails it falls back to a hardcoded list of seed nodes.  There are enough seed nodes now that many of them should still be up by the time of the next release.  It only briefly connects to a seed node to get the address list and then disconnects, so your connections drop back to zero for while.  At that point, be patient.  It's only slow to get connected the first time.

This means TOR users won't need to -addnode anymore, it'll get connected automatically.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=84.msg1619#msg1619>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/128/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: On IRC bootstrapping", BitcoinTalk, June 18, 2010. <https://bitcointalk.org/index.php?topic=84.msg1619#msg1619>
- **引用译文**：中本聪：《回复：关于 IRC 引导》，BitcoinTalk 论坛，2010 年 6 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/128-re-on-irc-bootstrapping.md>

---

[← 上一帖](127-re-transactions-and-scripts-dup-hash160.md) · [返回帖文索引](README.md) · [下一帖 →](129-re-get-5-free-bitcoins-from-freebitcoins-appspot.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
