# 回复：溢出 bug，严重

> **原文标题**：Re: overflow bug SERIOUS  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 22:54 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=823.msg9841#msg9841> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/395/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/#68> |
| 主题帖 | 溢出 bug，严重（topic 823）· [本项目中该主题帖的首帖](368-re-overflow-bug-serious.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=823.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/) |

---

## 译文

未升级的节点多数时候拥有的是正确的链，但它们仍在试图把那笔溢出交易塞进每一个区块，所以会不断尝试分叉并生成无效区块。一台旧版本节点如果重启，它的交易池会被清空，于是它可能会在一段时间里生成有效区块，直到那笔交易再次被广播过来。0.3.9 及更低版本的节点仍然必须升级。

SVN 现在已经有了我们需要的代码，可以自动重组（reorg）区块链，而不必手动删除 blk*.dat 文件。我昨天就知道自己没法把那段代码写得又快又仔细，所以先选了快速的手动方案。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Un-upgraded nodes have the correct chain most of the time, but they are still trying to include the overflow transaction in every block, so they're continually trying to fork and generate invalid blocks.  If an old version node is restarted, its transaction pool is emptied, so it may generate valid blocks for a while until the transaction gets broadcast again.  0.3.9 and lower nodes still must upgrade.

The SVN now has the code we needed to automatically reorg the block chain without having to delete the blk*.dat files manually.  I knew I couldn't write that code fast and carefully enough yesterday, so I went with the quick manual option.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=823.msg9841#msg9841>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/395/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: overflow bug SERIOUS", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=823.msg9841#msg9841>
- **引用译文**：中本聪：《回复：溢出 bug，严重》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/395-re-overflow-bug-serious.md>

---

[← 上一帖](394-re-checkpointing-the-block-chain.md) · [返回帖文索引](README.md) · [下一帖 →](396-re-checkpointing-the-block-chain.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
