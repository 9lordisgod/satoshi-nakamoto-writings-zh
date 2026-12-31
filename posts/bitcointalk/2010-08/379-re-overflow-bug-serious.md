# 回复：溢出 bug，严重

> **原文标题**：Re: overflow bug SERIOUS  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 01:00 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=823.msg9623#msg9623> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/379/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/#49> |
| 主题帖 | 溢出 bug，严重（topic 823）· [本项目中该主题帖的首帖](368-re-overflow-bug-serious.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=823.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/) |

---

## 译文

**[引用 Ground Loop 的发言（August 16, 2010, 12:29:55 AM）](https://bitcointalk.org/index.php?topic=823.msg9609#msg9609)**

> 问一下后续影响：我在坏块出现之后、基于坏块链提交过一笔**交易**。
>
> 那笔交易现在是什么状态？
>
> 据我看，我（已更新）的发送端客户端钱包显示的是已扣款的金额。
>
> 它会被重新并入修复后的链吗？接收方还能把它花掉吗？

对，它会被重新并入修复后的链。交易不会消失，双方仍然都看得到它，但确认数会跳回 0，重新开始累加。

只有在坏链上、区块 74638 之后生成过区块的情况下，从中得到的 50 BTC 才会消失。坏链上的那些区块反正都还没成熟。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Ground Loop on August 16, 2010, 12:29:55 AM](https://bitcointalk.org/index.php?topic=823.msg9609#msg9609)**

> Question about fallout:  I had a **transaction** that I submitted after the bad block, using the bad block chain.
>
> What is the status of that transaction?
>
> From what I can tell, my (updated) sending client wallet shows the deducted amount.
>
> Will it get reincorporated into the fixed chain, and will the recipient be able to spend it?

Right, it will get reincorporated into the fixed chain.  The transaction won't disappear, it'll still be visible on both sides, but the confirmation count will jump back to 0 and start counting up again.

It's only if you generated a block in the bad chain after block 74638 that the 50 BTC from that will disappear.  Any blocks in the bad chain wouldn't have matured yet.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=823.msg9623#msg9623>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/379/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: overflow bug SERIOUS", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=823.msg9623#msg9623>
- **引用译文**：中本聪：《回复：溢出 bug，严重》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/379-re-overflow-bug-serious.md>

---

[← 上一帖](378-re-0-3-10-1-question-on-where-block-should-be.md) · [返回帖文索引](README.md) · [下一帖 →](380-re-overflow-bug-serious.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
