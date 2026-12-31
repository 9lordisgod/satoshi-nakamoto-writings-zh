# 回复：0.3 即将就绪

> **原文标题**：Re: 0.3 almost ready  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-22 19:11 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=199.msg1675#msg1675> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/140/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/#11> |
| 主题帖 | 0.3 即将就绪——请帮忙测试 Mac 版本！（topic 199）· [本项目中该主题帖的首帖](134-0-3-almost-ready-please-test-the-mac-version.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=199.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/) |

---

## 译文

**[引用 davidonpda 的发言（June 22, 2010, 06:23:26 PM）](https://bitcointalk.org/index.php?topic=199.msg1673#msg1673)**

> EXCEPTION: 22DbRunRecoveryException
>
> DBENv::open: DB\_RUNRECOVERY: Fatal error, run database recovery
>
> C:\Program Files\Bitcoin\bitcoin.exe in OnInit()

你用的是什么操作系统？

通常出现这种情况，是因为数据目录应当位于其中的那个目录并不存在。看看 "%appdata%" 目录是否存在。

你用 0.2 时也会报这个错吗？很难理解你怎么会在 0.3 上碰到它而 0.2 上却没有，因为在这方面两者没有任何不同。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: davidonpda on June 22, 2010, 06:23:26 PM](https://bitcointalk.org/index.php?topic=199.msg1673#msg1673)**

> EXCEPTION: 22DbRunRecoveryException
>
> DBENv::open: DB\_RUNRECOVERY: Fatal error, run database recovery
>
> C:\Program Files\Bitcoin\bitcoin.exe in OnInit()

What operating system?

Normally when it does that it's because the directory where the data directory should go doesn't exist.  See if the "%appdata%" directory exists.

Do you get that error with 0.2 also?  It's hard to see how you could get that with 0.3 and not with 0.2 since there's nothing different in that regard.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=199.msg1675#msg1675>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/140/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3 almost ready", BitcoinTalk, June 22, 2010. <https://bitcointalk.org/index.php?topic=199.msg1675#msg1675>
- **引用译文**：中本聪：《回复：0.3 即将就绪》，BitcoinTalk 论坛，2010 年 6 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/140-re-0-3-almost-ready.md>

---

[← 上一帖](139-re-0-3-almost-ready.md) · [返回帖文索引](README.md) · [下一帖 →](141-re-0-3-almost-ready.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
