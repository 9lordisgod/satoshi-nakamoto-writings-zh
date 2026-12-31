# 回复：警告：请检查你的系统（帮帮我）

> **原文标题**：Re: Warning : Check your system   ( Help me )  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-23 16:28 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=960.msg13833#msg13833> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/459/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/208/#14> |
| 主题帖 | 警告：请检查你的系统（求助）（topic 960）· [本项目中该主题帖的首帖](434-re-warning-check-your-system-help-me.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=960.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/208/) |

---

## 译文

我不明白，你是不是以为这个程序会去设置系统时钟？它不会的。

**[引用 Cdecker 的发言（September 19, 2010, 08:14:08 PM）](https://bitcointalk.org/index.php?topic=960.msg13212#msg13212)**

> 我们已经有办法让各个客户端（大致）同步了，为什么不利用起来呢？

我们采用一种基于其他节点时间中位数的内部偏移量，但出于安全考虑，不允许它们把我们偏移超过一小时。如果它们表明我们偏差超过了一小时，我们就只能提醒用户去修正自己的时钟。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I don't understand, are you under the impression that the program sets the system clock?  It doesn't.

**[Quote from: Cdecker on September 19, 2010, 08:14:08 PM](https://bitcointalk.org/index.php?topic=960.msg13212#msg13212)**

> We already have ways to synchronize (approximately) the clients, so why not make use of that?

We use an internal offset based on the median of other nodes' times, but for security reasons we don't let them offset us by more than an hour.  If they indicate we're off by more than an hour, then we resort to alerting the user to fix their clock.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=960.msg13833#msg13833>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/459/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Warning : Check your system   ( Help me )", BitcoinTalk, September 23, 2010. <https://bitcointalk.org/index.php?topic=960.msg13833#msg13833>
- **引用译文**：中本聪：《回复：警告：请检查你的系统（帮帮我）》，BitcoinTalk 论坛，2010 年 9 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/459-re-warning-check-your-system-help-me.md>

---

[← 上一帖](458-internal-version-number.md) · [返回帖文索引](README.md) · [下一帖 →](460-re-porn.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
