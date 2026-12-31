# UI 改进

> **原文标题**：UI improvements  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-21 21:48 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=60.msg426#msg426> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/66/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/34/#1> |
| 主题帖 | UI 改进（topic 60）· [本项目中该主题帖的首帖](066-ui-improvements.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=60.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/34/) |

---

## 译文

已把一些 UI 改动上传到 SVN，版本为 0.2.5。

不再用 View->Show Generated（查看->显示已生成），现在改用了标签页：

- All Transactions（所有交易）

- Sent/Received（发送 / 接收）

- Sent（发送）

- Received（接收）

这样切换到“接收”标签页查看有没有付款就方便多了。

把 “Your Addresses”（你的地址）簿挪进了主地址簿里。有两个地址簿让人分不清。

我发现 “From: unknown, To: (one of your bitcoin addresses)” 里的 “To:” 还是让人困惑，所以把它改成了 “From: unknown, Received with:”。比特币地址以缩写显示，这样你就能看到自己在地址簿 Receiving 标签页里设置的那个标签。

修复了升级到 wxWidgets 2.9.0 之后的几处 UI 小毛病。

我没有忘记你们这些想要无界面版本的人，不过在继续折腾构建之前，我得先做点好玩的东西。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Uploaded some UI changes to SVN as version 0.2.5.

Instead of View->Show Generated, we now have tabs:

- All Transactions

- Sent/Received

- Sent

- Received

Makes it a lot easier to flip to received and check for payments.

Moved the "Your Addresses" book inside the main address book.  It was confusing having two address books.

I found the "To:" in "From: unknown, To: (one of your bitcoin addresses)" still confusing, so I changed it to "From: unknown, Received with:".  The bitcoin address is abbreviated so you can see the label that you set in the Receiving tab of the address book.

Fixed a few UI glitches from the upgrade to wxWidgets 2.9.0.

I haven't forgotten about you people who want non-UI, but I had to do some fun stuff before more build bashing.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=60.msg426#msg426>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/66/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "UI improvements", BitcoinTalk, February 21, 2010. <https://bitcointalk.org/index.php?topic=60.msg426#msg426>
- **引用译文**：中本聪：《UI 改进》，BitcoinTalk 论坛，2010 年 2 月 21 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/066-ui-improvements.md>

---

[← 上一帖](065-re-current-bitcoin-economic-model-is.md) · [返回帖文索引](README.md) · [下一帖 →](067-re-generation-slowed-down-dramatically.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
