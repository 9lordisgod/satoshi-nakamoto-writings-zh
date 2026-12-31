# SVN rev 130 的 bug 修复

> **原文标题**：Bugfixes in SVN rev 130  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-12 21:20 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=795.msg8920#msg8920> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/349/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/179/#1> |
| 主题帖 | SVN rev 130 的 bug 修复（topic 795）· [本项目中该主题帖的首帖](349-bugfixes-in-svn-rev-130.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=795.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/179/) |

---

## 译文

rev 130 中的杂项 bug 修复：

修复使用相对路径的 -datadir

开机自启现在默认关闭，Windows 除外

修复用 msvc 编译时偶发的 "vector iterator not dereferencable" 断言

修复 linux 构建中 readlink 的编译警告

改用 sys/param.h 和 BSD 宏定义来代替 _\_BSD\__

-paytxfee 开关，例如 -paytxfee=0.01

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Misc bugfixes in rev 130:

fix -datadir with relative path

autostart is now off by default except on windows

fix occasional "vector iterator not dereferencable" assertion when compiled with msvc

fix readlink compile warning on linux build

use sys/param.h and BSD define instead of _\_BSD\__

-paytxfee switch, e.g. -paytxfee=0.01

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=795.msg8920#msg8920>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/349/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bugfixes in SVN rev 130", BitcoinTalk, August 12, 2010. <https://bitcointalk.org/index.php?topic=795.msg8920#msg8920>
- **引用译文**：中本聪：《SVN rev 130 的 bug 修复》，BitcoinTalk 论坛，2010 年 8 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/349-bugfixes-in-svn-rev-130.md>

---

[← 上一帖](348-re-bsd-detection.md) · [返回帖文索引](README.md) · [下一帖 →](350-re-bitcoin-watchdog-service.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
