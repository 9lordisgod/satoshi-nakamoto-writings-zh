# 回复：加载时检查区块链

> **原文标题**：Re: Checking the block chain on load  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-18 18:28 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=841.msg10082#msg10082> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/399/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/191/#3> |
| 主题帖 | 加载时检查区块链（topic 841）· [本项目中该主题帖的首帖](393-checking-the-block-chain-on-load.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=841.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/191/) |

---

## 译文

在下一个 SVN 修订版里，我会让它只回溯到区块 74000 处的最后一个检查点为止。今后如果需要修正问题，我们随时可以让它至少回溯到问题发生的位置。另外，我正在加验证区块索引的代码，也就是说，工作量证明（proof-of-work）链会被检查。

不过，这个系统对你的 blk*.dat 文件并非完全设防。如果你用的是别人 blk 文件的副本，你就是在信任那个人。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

In the next SVN rev, I'll make it only go back to the last checkpoint at block 74000.  If we need to correct a problem in the future, we can always make sure it goes back at least as far back as the problem.  Also, I'm adding code to verify the block index, which means the proof-of-work chain is checked.

Still, the system won't be entirely secure against your blk*.dat files.  You are trusting someone if you use a copy of their blk files.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=841.msg10082#msg10082>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/399/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Checking the block chain on load", BitcoinTalk, August 18, 2010. <https://bitcointalk.org/index.php?topic=841.msg10082#msg10082>
- **引用译文**：中本聪：《回复：加载时检查区块链》，BitcoinTalk 论坛，2010 年 8 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/399-re-checking-the-block-chain-on-load.md>

---

[← 上一帖](398-re-difficulty-more-nodes-active-or-faster-nodes.md) · [返回帖文索引](README.md) · [下一帖 →](400-re-convert-bitcoin-to-gtk-yes-no-wx-is-better.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
