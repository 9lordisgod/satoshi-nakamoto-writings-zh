# 回复：关于丢失的币 / 转账的假设性问题

> **原文标题**：Re: Hypothetical question on lost coins / transfers  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-19 20:28 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=870.msg10300#msg10300> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/405/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/198/#3> |
| 主题帖 | 关于丢失的币 / 转账的假设性问题（topic 870）· [本项目中该主题帖的首帖](405-re-hypothetical-question-on-lost-coins-transfers.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=870.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/198/) |

---

## 译文

没错。交易要正常工作，并不需要你不断重新广播。

当任何一个节点断开某个分叉时，它会把分叉里的所有交易倒回交易池，以便加到新链上。整个网络都会确保你的交易再次被整合进去。你唯一会看到的，是确认数从 0 重新开始计数。

在某些类型的分叉里，你的交易可能已经进了两个分叉，所以无论哪边胜出你都已经没问题了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That's right.  You don't need to be re-broadcasting your transactions for it to work.

When any node disconnects a fork, it dumps all the transactions from the fork back into the transaction pool to add to the new chain.  The entire network is making sure to re-integrate your transactions again.  All you should see is that your number of confirmations starts over from 0.

In some types of forks, your transaction would have gotten into both forks already, so you're already good either way.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=870.msg10300#msg10300>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/405/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Hypothetical question on lost coins / transfers", BitcoinTalk, August 19, 2010. <https://bitcointalk.org/index.php?topic=870.msg10300#msg10300>
- **引用译文**：中本聪：《回复：关于丢失的币 / 转账的假设性问题》，BitcoinTalk 论坛，2010 年 8 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/405-re-hypothetical-question-on-lost-coins-transfers.md>

---

[← 上一帖](404-need-a-post-writing-up-some-things-users-should.md) · [返回帖文索引](README.md) · [下一帖 →](406-re-need-a-post-writing-up-some-things-users.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
