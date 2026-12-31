# 回复：溢出 bug，严重

> **原文标题**：Re: overflow bug SERIOUS  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 01:12 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=823.msg9628#msg9628> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/381/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/#53> |
| 主题帖 | 溢出 bug，严重（topic 823）· [本项目中该主题帖的首帖](368-re-overflow-bug-serious.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=823.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/) |

---

## 译文

**[引用 trebronics 的发言（August 16, 2010, 01:02:35 AM）](https://bitcointalk.org/index.php?topic=823.msg9625#msg9625)**

> 大多数运行客户端的人并不会来看这个帖子。那么……问几个愚蠢的问题：
>
> 1) 这会继续如何影响那些带着坏区块链的 3.8.1（灾难前）版本客户端？
>
> 2) 对那些升级到了 3.8.10 但没有删除区块链文件的客户端又有什么影响？

1) 一旦超过 50% 的节点算力完成升级、好链超过了坏链，0.3.10 节点就会让任何坏交易都难以获得任何确认。

2) 如果你没有删除 blk*.dat 文件，你就没有为那 50% 出力，而且在好链超过坏链之前，你仍会看到那些坏交易。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: trebronics on August 16, 2010, 01:02:35 AM](https://bitcointalk.org/index.php?topic=823.msg9625#msg9625)**

> Most people running clients are not reading this message thread.  So...  Silly questions:
>
> 1) How will this continue to affect version 3.8.1 (pre-catastrophe) clients with bad block chain?
>
> 2) How will this affect clients that upgrade to 3.8.10 but don't remove their block chain files?

1) Once more than 50% of the node power is upgraded and the good chain overtakes the bad, the 0.3.10 nodes will make it hard for any bad transactions to get any confirmations.

2) If you didn't remove your blk*.dat files, you're not helping to contribute to that 50%, and you'll still show bad transactions until the good chain overtakes the bad chain.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=823.msg9628#msg9628>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/381/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: overflow bug SERIOUS", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=823.msg9628#msg9628>
- **引用译文**：中本聪：《回复：溢出 bug，严重》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/381-re-overflow-bug-serious.md>

---

[← 上一帖](380-re-overflow-bug-serious.md) · [返回帖文索引](README.md) · [下一帖 →](382-re-overflow-bug-serious.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
