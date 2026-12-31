# 回复：0.3.13 版本

> **原文标题**：Re: Version 0.3.13  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-03 18:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1327.msg15102#msg15102> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/473/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/230/#11> |
| 主题帖 | 0.3.13 版本，请升级（topic 1327）· [本项目中该主题帖的首帖](472-version-0-3-13-please-upgrade.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1327.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/230/) |

---

## 译文

**[引用 ShadowOfHarbringer 的发言（October 02, 2010, 01:00:07 PM）](https://bitcointalk.org/index.php?topic=1327.msg14997#msg14997)**

> 那挺好，不过自动 4way 检测在我这个 Gentoo 的 AMD 64 位客户端上不起作用。
>
> 我还是得加上 "-4way" 开关。

忘了说，我本来就怀疑这个检测在 64 位 AMD 上可能不管用。虽然我觉得难以置信，但 AMD 在 64 位模式下报告的型号编号确实不一样。

你能在你的 debug.log 里 grep 一下 CPUID，告诉我它说了什么吗？（其他用 64 位 AMD 的人也请这样做）另外，你用的是什么 AMD 芯片？

是不是所有支持 64 位的 AMD 同时也带有更好的 SSE2 硬件？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: ShadowOfHarbringer on October 02, 2010, 01:00:07 PM](https://bitcointalk.org/index.php?topic=1327.msg14997#msg14997)**

> That's nice, however the automatic 4way detection is not working on my Gentoo AMD 64 version client.
>
> I still have to add the "-4way" switch.

Forgot to say, I suspected the detect might not work on 64-bit AMD.  I found it hard to believe but AMD reports a different model number in 64-bit mode.

Could you grep CPUID your debug.log and tell me what it says?  (and anyone else with 64-bit AMD)  And what AMD chip do you have?

Do all AMDs that support 64-bit have the better SSE2 hardware also?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1327.msg15102#msg15102>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/473/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Version 0.3.13", BitcoinTalk, October 3, 2010. <https://bitcointalk.org/index.php?topic=1327.msg15102#msg15102>
- **引用译文**：中本聪：《回复：0.3.13 版本》，BitcoinTalk 论坛，2010 年 10 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/473-re-version-0-3-13.md>

---

[← 上一帖](472-version-0-3-13-please-upgrade.md) · [返回帖文索引](README.md) · [下一帖 →](474-re-version-0-3-13-please-upgrade.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
