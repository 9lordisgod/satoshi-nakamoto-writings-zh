# 回复：为区块链设置检查点

> **原文标题**：Re: checkpointing the block chain  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 20:20 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=834.msg9816#msg9816> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/394/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/189/#8> |
| 主题帖 | 为区块链设置检查点（topic 834）· [本项目中该主题帖的首帖](394-re-checkpointing-the-block-chain.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=834.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/189/) |

---

## 译文

除了比较工作量证明（proof-of-work）的多少，软件没有办法自动判断一条链是否比另一条更好。在这个设计里，无论要往回退多远，它都必须切换到更长的链。

唯一的例外是我加的手动检查点。如果没有它们，它可以一路重组回到第一个区块。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

There is no way for the software to automatically know if one chain is better than another except by the greatest proof-of-work.  In the design it was necessary for it to switch to a longer chain no matter how far back it has to go.

The only exception to that is the manual checkpoints I've added.  If it weren't for those, it would be able to reorg all the way back to the first block.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=834.msg9816#msg9816>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/394/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: checkpointing the block chain", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=834.msg9816#msg9816>
- **引用译文**：中本聪：《回复：为区块链设置检查点》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/394-re-checkpointing-the-block-chain.md>

---

[← 上一帖](393-checking-the-block-chain-on-load.md) · [返回帖文索引](README.md) · [下一帖 →](395-re-overflow-bug-serious.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
