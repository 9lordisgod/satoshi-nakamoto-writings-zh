# 回复：发送比特币时 Bitcoin 崩溃

> **原文标题**：Re: Bitcoin crash when sending coins  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-03 23:29 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=27.msg219#msg219> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/39/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/16/#5> |
| 主题帖 | 发送比特币时 Bitcoin 崩溃（topic 27）· [本项目中该主题帖的首帖](../2010-01/032-re-bitcoin-crash-when-sending-coins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=27.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/16/) |

---

## 译文

我已经把这个修复上传到了 SVN。它会留意已花费的币，在加载时更新你的钱包，并且在区块不断到来时持续更新。我还加了一条更清楚的错误提示，不过应该永远碰不到它，因为它总会提前发现已花费的币——除非你在两台电脑上同时把同一笔钱花了出去。

如果你想试试，请私信或发邮件告诉我你的电子邮箱地址（我会把补丁作为附件发给你），以及你的操作系统（win、linux 32 位、linux 64 位）。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I uploaded this fix to the SVN.  It watches for spent coins and updates your wallet on load and also continuously as blocks come in.  I also put a better error message, but it should never hit it because it always finds spent coins ahead of time, unless you spent the same money at the same time on two computers at once.

If you want to try it, PM or e-mail me your e-mail address where I can send it as an attachment and also what OS (win, linux 32-bit, linux 64-bit).

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=27.msg219#msg219>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/39/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin crash when sending coins", BitcoinTalk, February 3, 2010. <https://bitcointalk.org/index.php?topic=27.msg219#msg219>
- **引用译文**：中本聪：《回复：发送比特币时 Bitcoin 崩溃》，BitcoinTalk 论坛，2010 年 2 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/039-re-bitcoin-crash-when-sending-coins.md>

---

（已是第一帖） · [返回帖文索引](README.md) · [下一帖 →](040-re-win32-cpu-cycles-vs-live-protection-engines.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
