# 回复：BSD 检测

> **原文标题**：Re: BSD detection  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-12 21:14 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=790.msg8919#msg8919> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/348/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/178/#4> |
| 主题帖 | BSD 检测（topic 790）· [本项目中该主题帖的首帖](346-re-bsd-detection.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=790.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/178/) |

---

## 译文

这已提交到 SVN rev 130。请检查一下能否正确编译。

`代码：`
```
#if (defined(__unix__) || defined(unix)) && !defined(USG)
#include <sys/param.h>  // to get BSD define
#endif
#ifdef __WXMAC_OSX__
#ifndef BSD
#define BSD 1
#endif
#endif
```

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

This is in SVN rev 130.  Check that it compiles right.

`Code:`
```
#if (defined(__unix__) || defined(unix)) && !defined(USG)
#include <sys/param.h>  // to get BSD define
#endif
#ifdef __WXMAC_OSX__
#ifndef BSD
#define BSD 1
#endif
#endif
```

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=790.msg8919#msg8919>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/348/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: BSD detection", BitcoinTalk, August 12, 2010. <https://bitcointalk.org/index.php?topic=790.msg8919#msg8919>
- **引用译文**：中本聪：《回复：BSD 检测》，BitcoinTalk 论坛，2010 年 8 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/348-re-bsd-detection.md>

---

[← 上一帖](347-re-not-a-suggestion.md) · [返回帖文索引](README.md) · [下一帖 →](349-bugfixes-in-svn-rev-130.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
