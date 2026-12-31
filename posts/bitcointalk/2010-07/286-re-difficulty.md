# 回复：难度

> **原文标题**：Re: Difficulty  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-29 01:16 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=587.msg6301#msg6301> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/286/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/138/#7> |
| 主题帖 | 难度（topic 587）· [本项目中该主题帖的首帖](286-re-difficulty.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=587.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/138/) |

---

## 译文

你看错了代码。适用的是这一段：

代码：
```
bool CBlock::CheckBlock() const
{
...
    // Check timestamp
    if (nTime > GetAdjustedTime() + 2 * 60 * 60)
        return error("CheckBlock() : block timestamp too far in the future");
...

bool CBlock::AcceptBlock()
{
   ...
    // Check timestamp against prev
    if (nTime <= pindexPrev->GetMedianTimePast())
        return error("AcceptBlock() : block's timestamp is too early");
```

时间戳最多只允许超前 2 小时。它可以早于前一个区块，但必须大于最近 11 个区块的中位数。之所以这样设计，是为了在前一个区块的时间超前太多时（就像这次发生的情况），时间可以在下一个区块里得到纠正。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

You were looking at the wrong code.  Here's the code that applies:

`Code:`
```
bool CBlock::CheckBlock() const
{
...
    // Check timestamp
    if (nTime > GetAdjustedTime() + 2 * 60 * 60)
        return error("CheckBlock() : block timestamp too far in the future");
...

bool CBlock::AcceptBlock()
{
   ...
    // Check timestamp against prev
    if (nTime <= pindexPrev->GetMedianTimePast())
        return error("AcceptBlock() : block's timestamp is too early");
```

The timestamp is limited to up to 2 hours in the future.  It can be earlier than the previous block, but it must be greater than the median of the last 11 blocks.  The reason for doing it that way is so the time can get corrected in the next block if the previous block had the time too far in the future, like what happened.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=587.msg6301#msg6301>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/286/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Difficulty", BitcoinTalk, July 29, 2010. <https://bitcointalk.org/index.php?topic=587.msg6301#msg6301>
- **引用译文**：中本聪：《回复：难度》，BitcoinTalk 论坛，2010 年 7 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/286-re-difficulty.md>

---

[← 上一帖](285-re-build-error-svn-r115-on-my-mac-workaround.md) · [返回帖文索引](README.md) · [下一帖 →](287-re-scalability-and-transaction-rate.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
