# 加载时检查区块链

> **原文标题**：Checking the block chain on load  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 20:07 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=841.msg9813#msg9813> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/393/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/191/#1> |
| 主题帖 | 加载时检查区块链（topic 841）· [本项目中该主题帖的首帖](393-checking-the-block-chain-on-load.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=841.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/191/) |

---

## 译文

SVN rev 139 会在加载之后对区块链做一次基本检查。

有了它，我们本来就不需要删除 blk*.dat，它会自动重组（reorg）回分叉点。当时没时间把这块做细致。

它可能比我们想要的慢，因为它必须加载全部区块。如果太慢，可以让它只回溯到某个区块号为止。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SVN rev 139 does a basic check of the block chain after loading.

With this we wouldn't have needed to delete blk*.dat, it would have automatically done a reorg back to the fork.  There wasn't time to do a careful implementation of this at the time.

It might take longer than we want, since it has to load all the blocks.  If it's too slow, we could have it only go back to a certain block number.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=841.msg9813#msg9813>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/393/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Checking the block chain on load", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=841.msg9813#msg9813>
- **引用译文**：中本聪：《加载时检查区块链》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/393-checking-the-block-chain-on-load.md>

---

[← 上一帖](392-re-automatic-block-validation.md) · [返回帖文索引](README.md) · [下一帖 →](394-re-checkpointing-the-block-chain.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
