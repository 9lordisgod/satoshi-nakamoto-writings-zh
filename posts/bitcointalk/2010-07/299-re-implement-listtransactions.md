# 回复：[补丁] 实现 'listtransactions'

> **原文标题**：Re: [PATCH] implement 'listtransactions'  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-30 19:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=611.msg6706#msg6706> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/299/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/142/#14> |
| 主题帖 | [补丁] 实现 'listtransactions'（topic 611）· [本项目中该主题帖的首帖](299-re-implement-listtransactions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=611.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/142/) |

---

## 译文

你需要用 listtransactions 来做什么？

我之所以没有实现 listtransactions，就是想确保做网页的程序员不会去用它。大家很容易顺手就拿它来盯着收到的付款。但用那种办法，没有任何可靠的途径能确保不漏掉任何一笔。在我们拿出过硬的示例代码——用 getreceivedbyaddress 和 getreceivedbylabel 写的、能拿来指着说“用这个！用这个！别用 listtransactions！”的那种——之前，我认为不应该实现 listtransactions。

等我们真的实现 listtransactions 的时候，也许有一种对抗这种误用的办法：把输出全部做成纯文本。不要把字段拆分成 comment、confirmations、credit、debit 之类。它可以是一整条排版好的字符串，类似 "0/unconfirmed   0:0:0 date   comment      debit 4  credit 0" 这样，让程序员很难错误地把它拆开处理。它只是用来看你的服务器状态的。不过我猜，对那些更想把结果格式化成 html 各栏的网页界面来说，这会有点烦。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

What are you needing to use listtransactions for?

The reason I didn't implement listtransactions is I want to make sure web programmers don't use it.  It would be very easy to latch onto that for watching for received payments.  There is no reliable way to do it that way and make sure nothing can slip through the cracks.  Until we have solid example code using getreceivedbyaddress and getreceivedbylabel to point to and say "use this! use this! don't use listtransactions!", I don't think we should implement listtransactions.

When we do implement listtransactions, maybe one way to fight that is to make it all text.  It should not break down the fields into e.g. comment, confirmations, credit, debit.  It could be one pretty formatted string like "0/unconfirmed   0:0:0 date   comment      debit 4  credit 0" or something so it's hard for programmers to do the wrong thing and process it.  It's only for viewing the status of your server.  I guess that would be kinda annoying for web interfaces that would rather format it into html columns though.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=611.msg6706#msg6706>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/299/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: [PATCH] implement 'listtransactions'", BitcoinTalk, July 30, 2010. <https://bitcointalk.org/index.php?topic=611.msg6706#msg6706>
- **引用译文**：中本聪：《回复：[补丁] 实现 'listtransactions'》，BitcoinTalk 论坛，2010 年 7 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/299-re-implement-listtransactions.md>

---

[← 上一帖](298-re-bug-immature-coins-lost-in-wallet-dat-during.md) · [返回帖文索引](README.md) · [下一帖 →](300-re-alert-upgrade-to-0-3-6-asap.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
