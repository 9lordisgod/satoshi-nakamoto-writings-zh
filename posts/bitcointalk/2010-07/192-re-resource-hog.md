# 回复：资源占用大户

> **原文标题**：Re: resource hog  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-15 14:59 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=327.msg3162#msg3162> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/192/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/98/#12> |
| 主题帖 | 资源占用大户（topic 327）· [本项目中该主题帖的首帖](179-re-resource-hog.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=327.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/98/) |

---

## 译文

那么这些 CPU 时间都来自生成线程，它肯定是以可能的最低优先级——空闲优先级（idle priority）运行的。你的 CPU 占用率显示 100% 是正常的。正因为它是空闲优先级，所以即使 CPU 占用率是 100%，它实际上也不会拖慢任何其他程序。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Then all the CPU time is the generate thread, which definitely runs at the lowest possible priority, idle priority.  It's normal that your CPU meter is 100%.  Since it's idle priority, it won't actually slow anything else down, even though the CPU meter is 100%.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=327.msg3162#msg3162>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/192/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: resource hog", BitcoinTalk, July 15, 2010. <https://bitcointalk.org/index.php?topic=327.msg3162#msg3162>
- **引用译文**：中本聪：《回复：资源占用大户》，BitcoinTalk 论坛，2010 年 7 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/192-re-resource-hog.md>

---

[← 上一帖](191-re-static-linux-x86-64-bins-for-those-having.md) · [返回帖文索引](README.md) · [下一帖 →](193-bitcoin-0-3-1-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
