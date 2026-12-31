# 回复：*** 警报 *** 请尽快升级到 0.3.6！

> **原文标题**：Re: *** ALERT *** Upgrade to 0.3.6 ASAP!  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-29 21:20 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=626.msg6490#msg6490> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/292/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/#18> |
| 主题帖 | *** 警报 *** 请升级到 0.3.6（topic 626）· [本项目中该主题帖的首帖](289-alert-upgrade-to-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=626.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/) |

---

## 译文

0.3.6 的 Linux 构建版换回了旧的 makefile.unix。它是静态链接 libjpeg 的，所以那个应该不成问题了。

这样是不是好一些了？

如果你遇到了 22DbRunRecoveryException，而且以前用过别人构建的版本，你可能需要删除（或者把文件挪到别处）database/log.000000*

Windows 和 Linux 用户：如果你用的还是 0.3.5，仍然需要升级到 0.3.6。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

0.3.6 Linux build is back to the old makefile.unix.  It static links libjpeg so that shouldn't be a problem.

Is that working better?

If you got 22DbRunRecoveryException and you've used someone else's build before, you may need to delete (or move the files somewhere else) database/log.000000*

Windows and Linux users: if you got 0.3.5 you still need to upgrade to 0.3.6.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=626.msg6490#msg6490>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/292/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: *** ALERT *** Upgrade to 0.3.6 ASAP!", BitcoinTalk, July 29, 2010. <https://bitcointalk.org/index.php?topic=626.msg6490#msg6490>
- **引用译文**：中本聪：《回复：*** 警报 *** 请尽快升级到 0.3.6！》，BitcoinTalk 论坛，2010 年 7 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/292-re-alert-upgrade-to-0-3-6-asap.md>

---

[← 上一帖](291-re-alert-version-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](293-re-alert-upgrade-to-0-3-6-asap.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
