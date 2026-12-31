# 回复：不算建议

> **原文标题**：Re: Not a suggestion  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-12 02:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=770.msg8836#msg8836> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/347/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/#13> |
| 主题帖 | 不算建议（topic 770）· [本项目中该主题帖的首帖](339-re-not-a-suggestion.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=770.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/) |

---

## 译文

**[引用 Red 的发言（August 12, 2010, 01:10:19 AM）](https://bitcointalk.org/index.php?topic=770.msg8824#msg8824)**

> **[引用 satoshi 的发言（August 11, 2010, 09:07:59 PM）](https://bitcointalk.org/index.php?topic=770.msg8798#msg8798)**
>
> > 我认为客户端必须保存追溯到最初生成的币的全部历史。客户端必须保存全部历史这一点削弱了隐私方面的好处。
>
> 我起初也是这么想的。但后来我说服了自己，事情不是这样。

你这里说的又回到现有的 Bitcoin 系统了吗？

我说的是我前面描述的那个假想系统：如果网络不知道交易的金额和流转脉络（lineage），它就无法验证这些交易并为它们作保，因此客户端就必须把历史一直保存到底。

如果一个客户端直到最近才加入，要让它相信某笔交易有有效的来历，有两种办法：

1）把追溯到最初生成的币的完整历史展示给它看。

2）把历史展示到某个足够深的区块为止，然后相信：既然这么多节点都说直到那里为止的历史是正确的，那它就必定是真的。

但如果网络不知道所有交易的金额和流转脉络，我觉得它就没法做到第 2 种。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Red on August 12, 2010, 01:10:19 AM](https://bitcointalk.org/index.php?topic=770.msg8824#msg8824)**

> **[Quote from: satoshi on August 11, 2010, 09:07:59 PM](https://bitcointalk.org/index.php?topic=770.msg8798#msg8798)**
>
> > I believe the clients would have to keep the entire history back to the original generated coins.  The fact that clients have to keep the entire history reduces the privacy benefit.
>
> I thought this too at first. But then I convinced myself otherwise.

Are you back to talking about the existing Bitcoin system here?

I was talking about in the hypothetical system I was describing, if the network doesn't know the values and lineage of the transactions, then it can't verify them and vouch for them, so the clients would have to keep the history all the way back.

If a client wasn't present until recently, the two ways to convince it that a transaction has a valid past is:

1) Show it the entire history back to the original generated coin.

2) Show it a history back to a thoroughly deep block, then trust that if so many nodes all said the history up to then was correct then it must be true.

But if the network didn't know all the values and lineage of the transactions, it couldn't do 2), I don't think.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=770.msg8836#msg8836>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/347/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Not a suggestion", BitcoinTalk, August 12, 2010. <https://bitcointalk.org/index.php?topic=770.msg8836#msg8836>
- **引用译文**：中本聪：《回复：不算建议》，BitcoinTalk 论坛，2010 年 8 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/347-re-not-a-suggestion.md>

---

[← 上一帖](346-re-bsd-detection.md) · [返回帖文索引](README.md) · [下一帖 →](348-re-bsd-detection.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
