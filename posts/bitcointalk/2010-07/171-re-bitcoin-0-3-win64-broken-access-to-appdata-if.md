# 回复：bitcoin 0.3 win64——用户名含非拉丁字符时无法正常访问 APPDATA

> **原文标题**：Re: bitcoin 0.3 win64 - broken access to APPDATA if non-latin characters in username  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-08 18:24 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=246.msg2068#msg2068> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/171/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/84/#2> |
| 主题帖 | bitcoin 0.3 win64——用户名含非拉丁字符时无法正常访问 APPDATA（topic 246）· [本项目中该主题帖的首帖](171-re-bitcoin-0-3-win64-broken-access-to-appdata-if.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=246.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/84/) |

---

## 译文

谢谢你找出这个问题。我们在 0.2 时用的是 ANSI，到 0.3 版改成了 UTF-8，所以问题多半与此有关。

想确认一下：如果你用含非拉丁字符的用户名登录，还没有 appdata/Bitcoin 目录，然后运行 Bitcoin、让它从头创建数据库，它能正常工作吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Thanks for finding that.  We switched from ANSI in 0.2 to UTF-8 in version 0.3, so it must be related to that.

Just to confirm, if you log in with the non-latin character username, not having an appdata/Bitcoin directory yet, and run Bitcoin and let it create the database from scratch, does it work or not?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=246.msg2068#msg2068>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/171/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoin 0.3 win64 - broken access to APPDATA if non-latin characters in username", BitcoinTalk, July 8, 2010. <https://bitcointalk.org/index.php?topic=246.msg2068#msg2068>
- **引用译文**：中本聪：《回复：bitcoin 0.3 win64——用户名含非拉丁字符时无法正常访问 APPDATA》，BitcoinTalk 论坛，2010 年 7 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/171-re-bitcoin-0-3-win64-broken-access-to-appdata-if.md>

---

[← 上一帖](170-re-on-irc-bootstrapping.md) · [返回帖文索引](README.md) · [下一帖 →](172-re-anonymity.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
