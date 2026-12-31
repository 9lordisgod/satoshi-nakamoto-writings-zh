# 回复：因为要求交易费，不让我发送比特币？

> **原文标题**：Re: Won't let me send coins because it requires a transaction fee?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-10 00:23 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1013.msg12341#msg12341> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/445/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/216/#5> |
| 主题帖 | 因为要求交易费，不让我发送比特币？（topic 1013）· [本项目中该主题帖的首帖](445-re-won-t-let-me-send-coins-because-it-requires-a.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1013.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/216/) |

---

## 译文

出这个问题的是哪个版本？是发布的构建版，还是你自己编译的？什么操作系统？

你是按 IP 发送，还是按比特币地址发送？

你发送 49.99 的时候，它有没有提示你支付 0.01 的交易费？

GetMinFee 曾有一处改动，但我看不出它怎么会导致这个问题。它只在区块变得巨大时才开始生效。

区块编号有差异的原因是：0.3.11 把显示的编号减了 1，因为那样更合理。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

What version is the one where this happened?  Release build, or built it yourself?  Which operating system?

Were you sending by IP or by Bitcoin Address?

When you sent 49.99, did it prompt you to pay a 0.01 fee?

There was a change in GetMinFee, but I can't see how it would cause this.  It only starts to apply when a block gets huge.

The reason for the difference in block number is the number displayed was reduced by 1 in 0.3.11 because it made more sense that way.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1013.msg12341#msg12341>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/445/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Won't let me send coins because it requires a transaction fee?", BitcoinTalk, September 10, 2010. <https://bitcointalk.org/index.php?topic=1013.msg12341#msg12341>
- **引用译文**：中本聪：《回复：因为要求交易费，不让我发送比特币？》，BitcoinTalk 论坛，2010 年 9 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/445-re-won-t-let-me-send-coins-because-it-requires-a.md>

---

[← 上一帖](444-auto-detect-for-128-bit-4-way-sse2.md) · [返回帖文索引](README.md) · [下一帖 →](446-re-won-t-let-me-send-coins-because-it-requires-a.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
