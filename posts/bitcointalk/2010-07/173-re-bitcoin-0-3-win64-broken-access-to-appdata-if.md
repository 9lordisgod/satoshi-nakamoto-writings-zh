# 回复：bitcoin 0.3 win64——用户名含非拉丁字符时无法正常访问 APPDATA

> **原文标题**：Re: bitcoin 0.3 win64 - broken access to APPDATA if non-latin characters in username  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-09 03:01 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=246.msg2077#msg2077> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/173/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/84/#3> |
| 主题帖 | bitcoin 0.3 win64——用户名含非拉丁字符时无法正常访问 APPDATA（topic 246）· [本项目中该主题帖的首帖](171-re-bitcoin-0-3-win64-broken-access-to-appdata-if.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=246.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/84/) |

---

## 译文

我想我看问题出在哪里了。凑巧的是，我最近刚好为出问题的那个函数写了一个替代版本，应该能修复它。它还没有启用，但在 SVN 版本里，它会在 debug.log 中打印一条调试消息，显示出新、旧目录值以供对比。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I think I see where the problem is.  Coincidentally, I recently coded a replacement for the function in question which should fix it.  It's not enabled yet, but in the SVN version it prints a debug message in debug.log showing the new directory value and old value for comparison.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=246.msg2077#msg2077>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/173/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoin 0.3 win64 - broken access to APPDATA if non-latin characters in username", BitcoinTalk, July 9, 2010. <https://bitcointalk.org/index.php?topic=246.msg2077#msg2077>
- **引用译文**：中本聪：《回复：bitcoin 0.3 win64——用户名含非拉丁字符时无法正常访问 APPDATA》，BitcoinTalk 论坛，2010 年 7 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/173-re-bitcoin-0-3-win64-broken-access-to-appdata-if.md>

---

[← 上一帖](172-re-anonymity.md) · [返回帖文索引](README.md) · [下一帖 →](174-re-btc-vulnerability-massive-attack-against-btc.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
