# 回复：Win7 64 位自上个补丁星期二后开始崩溃

> **原文标题**：Re: Win7 64bit since last patch Tues now crashes  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-25 17:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1540.msg18511#msg18511> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/499/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/238/#7> |
| 主题帖 | Win7 64 位自上个补丁星期二后开始崩溃（topic 1540）· [本项目中该主题帖的首帖](495-re-win7-64bit-since-last-patch-tues-now-crashes.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1540.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/238/) |

---

## 译文

我唯一能想到的办法，就是看看你能不能弄到 mingwm10.dll 的其他版本。mingwm10.dll 是 MinGW 编译器附带的一个很小的 DLL，为多线程进行构建时需要它。我不清楚它具体做什么，但它大概只是说一句“好的 Windows，你看，就像你坚持要求的那样，我待在一个 DLL 里”。

你的 debug.log 文件的末尾可能会显示出它在崩溃前最后在做什么。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The only thing I can think of is to see if there are other versions of mingwm10.dll you can get.  mingwm10.dll is a tiny little DLL that came with the MinGW compiler that you need when you build for multi-thread.  I don't know exactly what it does, but it probably just says something like "yes Windows, see I'm in a DLL like you insisted."

The end of your debug.log file might show the last thing it was doing before it crashed.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1540.msg18511#msg18511>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/499/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Win7 64bit since last patch Tues now crashes", BitcoinTalk, October 25, 2010. <https://bitcointalk.org/index.php?topic=1540.msg18511#msg18511>
- **引用译文**：中本聪：《回复：Win7 64 位自上个补丁星期二后开始崩溃》，BitcoinTalk 论坛，2010 年 10 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/499-re-win7-64bit-since-last-patch-tues-now-crashes.md>

---

[← 上一帖](498-re-multiple-wallets-one-computer.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
