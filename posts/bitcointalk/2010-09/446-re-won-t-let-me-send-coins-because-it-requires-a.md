# 回复：因为要求交易费，不让我发送比特币？

> **原文标题**：Re: Won't let me send coins because it requires a transaction fee?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-10 00:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1013.msg12342#msg12342> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/446/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/216/#6> |
| 主题帖 | 因为要求交易费，不让我发送比特币？（topic 1013）· [本项目中该主题帖的首帖](445-re-won-t-let-me-send-coins-because-it-requires-a.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1013.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/216/) |

---

## 译文

我想我知道是怎么回事了。双击那条生成的交易看看。它里面很可能带着一笔低于 0.01 的交易费。

有人一直在支付 0.00000010 的交易费。我觉得这个值连 -paytxfee 都设不出来，恐怕得改代码才行。你生成的区块价值 50.00000010，所以当你想把它整个发送出去时，找零会剩下 0.00000010，这就触发了针对粉尘垃圾交易（dust spam）的 0.01 交易费。

通常情况下这无害，只会在这个边界情形出问题。我应该在 CreateTransaction 里加一个特例来处理它。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I think I know what happened.  Doubleclick on the generated transaction.  It probably has a sub-0.01 transaction fee in it.

Someone has been paying a 0.00000010 transaction fee.  I don't think you can even set that with -paytxfee, I think you'd have to modify the code to do it.  Your generated block is worth 50.00000010, so when you try to send the whole thing you have 0.00000010 left over for the change, which triggers the dust spam 0.01 fee.

It would normally be harmless except in this corner case.  I should add a special case to CreateTransaction to handle this.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1013.msg12342#msg12342>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/446/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Won't let me send coins because it requires a transaction fee?", BitcoinTalk, September 10, 2010. <https://bitcointalk.org/index.php?topic=1013.msg12342#msg12342>
- **引用译文**：中本聪：《回复：因为要求交易费，不让我发送比特币？》，BitcoinTalk 论坛，2010 年 9 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/446-re-won-t-let-me-send-coins-because-it-requires-a.md>

---

[← 上一帖](445-re-won-t-let-me-send-coins-because-it-requires-a.md) · [返回帖文索引](README.md) · [下一帖 →](447-re-won-t-let-me-send-coins-because-it-requires-a.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
