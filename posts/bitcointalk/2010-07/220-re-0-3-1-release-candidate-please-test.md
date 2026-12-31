# 回复：0.3.1 候选版本，请帮忙测试

> **原文标题**：Re: 0.3.1 release candidate, please test  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-16 17:26 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=383.msg3536#msg3536> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/220/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/#36> |
| 主题帖 | Bitcoin 0.3.1 发布（topic 383）· [本项目中该主题帖的首帖](193-bitcoin-0-3-1-released.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=383.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/) |

---

## 译文

有道理。如果你要让超过 8 个局域网节点连接到同一个网关节点（gateway node），那你最好把网关节点配置成能够接受入站连接。否则，当网关节点已经拥有 8 个或更多连接时，它就不会再尝试增加新的出站连接。当与你相连的外部节点来了又走时，它也不会建立新的出站连接来替补。只要你能接受入站连接就没问题，到时会有很多其他节点主动连接到你。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Good point.  If you're going to have more than 8 LAN nodes connect to one gateway node, then you'd better have the gateway node set up so it can receive incoming connections.  Otherwise, while the gateway node has 8 or more connections, it will not try to add any more outbound connections.  As the outside nodes you're connected to come and go, it doesn't make new outbound connections to replace them.  You'll be fine if you can accept incoming connections, then there will be plenty of others connecting to you.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=383.msg3536#msg3536>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/220/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3.1 release candidate, please test", BitcoinTalk, July 16, 2010. <https://bitcointalk.org/index.php?topic=383.msg3536#msg3536>
- **引用译文**：中本聪：《回复：0.3.1 候选版本，请帮忙测试》，BitcoinTalk 论坛，2010 年 7 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/220-re-0-3-1-release-candidate-please-test.md>

---

[← 上一帖](219-re-source-code-documentation.md) · [返回帖文索引](README.md) · [下一帖 →](221-re-proof-of-work-difficulty-increasing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
