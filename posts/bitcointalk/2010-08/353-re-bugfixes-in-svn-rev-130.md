# 回复：SVN rev 130 的 bug 修复

> **原文标题**：Re: Bugfixes in SVN rev 130  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-13 03:15 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=795.msg8960#msg8960> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/353/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/179/#4> |
| 主题帖 | SVN rev 130 的 bug 修复（topic 795）· [本项目中该主题帖的首帖](349-bugfixes-in-svn-rev-130.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=795.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/179/) |

---

## 译文

不，不是那么回事。

-paytxfee 允许你在交易中附上一笔交易费。如果交易确认变慢，你可以使用 "-paytxfee=0.01" 来获得优先处理。你发出的每笔交易都会多花 0.01。没有理由用超过 0.01 的金额。

它放在那里只是为了以防万一。多半用不上；真要用到的话，到时候可以再多做解释。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

No, that's not what it is.

-paytxfee allows you to include a transaction fee with your transactions.  If transaction confirmations become slow, you can get priority by using "-paytxfee=0.01".  Any transactions you send would cost an extra 0.01.  There's no reason to use more than 0.01.

It's just there in case we need it.  It probably won't be needed, and it can be explained more if we do.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=795.msg8960#msg8960>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/353/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bugfixes in SVN rev 130", BitcoinTalk, August 13, 2010. <https://bitcointalk.org/index.php?topic=795.msg8960#msg8960>
- **引用译文**：中本聪：《回复：SVN rev 130 的 bug 修复》，BitcoinTalk 论坛，2010 年 8 月 13 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/353-re-bugfixes-in-svn-rev-130.md>

---

[← 上一帖](352-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](354-re-bitcoin-watchdog-service.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
