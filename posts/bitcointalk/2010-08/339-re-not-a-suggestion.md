# 回复：不算建议

> **原文标题**：Re: Not a suggestion  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-11 00:14 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=770.msg8637#msg8637> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/339/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/#8> |
| 主题帖 | 不算建议（topic 770）· [本项目中该主题帖的首帖](339-re-not-a-suggestion.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=770.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/) |

---

## 译文

这是一个非常有意思的话题。如果找到了解决办法，就有可能做出一种好得多、更简单、更方便的 Bitcoin 实现。

在最初的设计中，一枚币本可以只是一条签名链。有了时间戳服务，旧币最终可以在回溯扩散（fan-out）变得太多之前被丢弃，或者币可以单独保存，也可以按面额保存。正是需要检查不存在双重支付（double-spends）这一点，才要求掌握所有交易的全局信息。

难点在于，如何证明不存在其他花费？看起来，节点必须知道所有交易才能对此加以验证。如果它只知道输入点/输出点（in/outpoints）的哈希，就无法检查签名来判断某个输出点以前是否已被花费。对此你有什么想法？

很难想出在这种情况下如何应用零知识证明（zero-knowledge proofs）。

我们要证明的是某样东西不存在，而这似乎要求知晓全部情况，再检查那样东西没有被包含在内。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

This is a very interesting topic.  If a solution was found, a much better, easier, more convenient implementation of Bitcoin would be possible.

Originally, a coin can be just a chain of signatures.  With a timestamp service, the old ones could be dropped eventually before there's too much backtrace fan-out, or coins could be kept individually or in denominations.  It's the need to check for the absence of double-spends that requires global knowledge of all transactions.

The challenge is, how do you prove that no other spends exist?  It seems a node must know about all transactions to be able to verify that.  If it only knows the hash of the in/outpoints, it can't check the signatures to see if an outpoint has been spent before.  Do you have any ideas on this?

It's hard to think of how to apply zero-knowledge-proofs in this case.

We're trying to prove the absence of something, which seems to require knowing about all and checking that the something isn't included.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=770.msg8637#msg8637>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/339/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Not a suggestion", BitcoinTalk, August 11, 2010. <https://bitcointalk.org/index.php?topic=770.msg8637#msg8637>
- **引用译文**：中本聪：《回复：不算建议》，BitcoinTalk 论坛，2010 年 8 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/339-re-not-a-suggestion.md>

---

[← 上一帖](338-re-version-0-3-8-1-update-for-linux-64-bit.md) · [返回帖文索引](README.md) · [下一帖 →](340-re-escrow.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
