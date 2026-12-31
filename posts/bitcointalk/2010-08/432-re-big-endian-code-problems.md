# 回复：大端代码问题

> **原文标题**：Re: Big endian code problems  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-29 22:14 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=816.msg11610#msg11610> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/432/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/183/#8> |
| 主题帖 | 大端代码问题（topic 816）· [本项目中该主题帖的首帖](432-re-big-endian-code-problems.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=816.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/183/) |

---

## 译文

代码从头到尾都假定小端（little-endian）字节序，而且当初写的时候就打算永远不移植到大端（big-endian）。每一个通过网络发送的整数都得做字节交换，此外代码里还有几十处其他地方要改。为了这个让源代码平白臃肿一大截，不值得。

反正大端本身也正在被淘汰。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The code assumes little-endian throughout and was written with the intention of never being ported to big-endian.  Every integer that is sent over the network would have to be byte swapped, in addition to many dozens of other places in code.  It would not be worth the extra sourcecode bloat.

Big-endian is on its way out anyway.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=816.msg11610#msg11610>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/432/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Big endian code problems", BitcoinTalk, August 29, 2010. <https://bitcointalk.org/index.php?topic=816.msg11610#msg11610>
- **引用译文**：中本聪：《回复：大端代码问题》，BitcoinTalk 论坛，2010 年 8 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/432-re-big-endian-code-problems.md>

---

[← 上一帖](431-re-version-0-3-11-with-upgrade-alerts.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
