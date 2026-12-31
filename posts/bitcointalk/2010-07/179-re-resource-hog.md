# 回复：资源占用大户

> **原文标题**：Re: resource hog  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-14 16:29 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=327.msg2871#msg2871> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/179/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/98/#10> |
| 主题帖 | 资源占用大户（topic 327）· [本项目中该主题帖的首帖](179-re-resource-hog.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=327.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/98/) |

---

## 译文

在 Windows 里，你可以在任务管理器中选中该进程，右键点击，选 Set Priority（设置优先级），把它设为 BelowNormal 或 Low。不过这应该不会有太大影响。

如果你把 Generate Coins（生成比特币）关掉，CPU 占用会不会随即降下来？那样就能证实它占用的全部 CPU 时间都用在生成上，而生成本来就是空闲优先级。

也可能它慢只是因为你同时运行的东西太多，内存不够用了。当你从一个程序切换到另一个时，系统必须把它从磁盘换页进来。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

In Windows, you select the process in the task manager, right click, Set Priority.  Set it to BelowNormal or Low.  That shouldn't make a difference though.

If you turn off Generate Coins, does the CPU usage go flat?  That would confirm that all the CPU time it's taking is generate, which is idle priority already.

It could be it's slow just because you have too many things running at once and you're out of memory.  When you switch from one thing to another, it has to page it in from disk.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=327.msg2871#msg2871>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/179/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: resource hog", BitcoinTalk, July 14, 2010. <https://bitcointalk.org/index.php?topic=327.msg2871#msg2871>
- **引用译文**：中本聪：《回复：资源占用大户》，BitcoinTalk 论坛，2010 年 7 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/179-re-resource-hog.md>

---

[← 上一帖](178-re-no-blocks-downloaded-why.md) · [返回帖文索引](README.md) · [下一帖 →](180-re-stopped-prodicing-coins.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
