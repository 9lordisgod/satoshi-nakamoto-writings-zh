# 回复：Win7 64 位自上个补丁星期二后开始崩溃

> **原文标题**：Re: Win7 64bit since last patch Tues now crashes  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-23 18:52 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1540.msg18246#msg18246> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/495/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/238/#3> |
| 主题帖 | Win7 64 位自上个补丁星期二后开始崩溃（topic 1540）· [本项目中该主题帖的首帖](495-re-win7-64bit-since-last-patch-tues-now-crashes.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1540.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/238/) |

---

## 译文

**[引用 Odin 的发言（October 22, 2010, 09:24:38 PM）](https://bitcointalk.org/index.php?topic=1540.msg18105#msg18105)**

> Fault Module Name:   mingwm10.dll

这是条重要线索。我相信它表示崩溃就发生在那个模块里。也许还有其他版本可以换着试试。mingwm10.dll 只是个简单的占位用的东西，用来满足多线程程序的某个回调需求。

还有其他人能在 Windows 64 位上正常运行吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Odin on October 22, 2010, 09:24:38 PM](https://bitcointalk.org/index.php?topic=1540.msg18105#msg18105)**

> Fault Module Name:   mingwm10.dll

This is the important clue.  I believe it's saying it crashed in that.  Maybe there are other versions of it to try.  mingwm10.dll is just a simple placeholder thing that satisfies some callback requirement for multithreaded apps.

Is anyone else running OK on Windows 64-bit?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1540.msg18246#msg18246>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/495/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Win7 64bit since last patch Tues now crashes", BitcoinTalk, October 23, 2010. <https://bitcointalk.org/index.php?topic=1540.msg18246#msg18246>
- **引用译文**：中本聪：《回复：Win7 64 位自上个补丁星期二后开始崩溃》，BitcoinTalk 论坛，2010 年 10 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/495-re-win7-64bit-since-last-patch-tues-now-crashes.md>

---

[← 上一帖](494-re-error-please-help-me.md) · [返回帖文索引](README.md) · [下一帖 →](496-re-suggestion-allow-short-messages-to-be-sent.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
