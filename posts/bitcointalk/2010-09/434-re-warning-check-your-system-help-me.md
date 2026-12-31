# 回复：警告：请检查你的系统（求助）

> **原文标题**：Re: Warning : Check your system   ( Help me )  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-05 23:36 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=960.msg12063#msg12063> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/434/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/208/#3> |
| 主题帖 | 警告：请检查你的系统（求助）（topic 960）· [本项目中该主题帖的首帖](434-re-warning-check-your-system-help-me.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=960.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/208/) |

---

## 译文

这条错误信息的文字有没有更好的写法建议？好让下一个人不那么容易被搞糊涂？

它是想告诉用户：你的时钟不对，需要修正。

它依赖 3 个时间来源：

1) 系统时钟

2) 其他节点，前提是与系统时钟相差在一小时以内

如果前两者不一致，那么

3) 用户（请用户去修正系统时钟）

我考虑过 NTP，但这个办法更安全。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Any suggestions for better text to put for this error message so the next person will be less likely to be confused?

It's trying to tell them their clock is wrong and they need to correct it.

It's relying on 3 time sources:

1) the system clock

2) the other nodes, if within an hour of the system clock

if those disagree, then

3) the user (asking the user to fix the system clock)

I've thought about NTP, but this is more secure.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=960.msg12063#msg12063>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/434/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Warning : Check your system   ( Help me )", BitcoinTalk, September 5, 2010. <https://bitcointalk.org/index.php?topic=960.msg12063#msg12063>
- **引用译文**：中本聪：《回复：警告：请检查你的系统（求助）》，BitcoinTalk 论坛，2010 年 9 月 5 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/434-re-warning-check-your-system-help-me.md>

---

[← 上一帖](433-re-cryptopp-assertion-error.md) · [返回帖文索引](README.md) · [下一帖 →](435-re-http-status-codes-from-the-json-rpc-api.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
