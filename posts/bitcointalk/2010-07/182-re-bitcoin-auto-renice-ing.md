# 回复：bitcoin 的自动 renice

> **原文标题**：Re: bitcoin auto-renice-ing  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-14 17:38 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=72.msg2886#msg2886> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/182/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/41/#7> |
| 主题帖 | bitcoin 自动 renice（topic 72）· [本项目中该主题帖的首帖](../2010-03/090-re-bitcoin-auto-renice-ing.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=72.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/41/) |

---

## 译文

Laszlo 已经修正了这个问题，但可惜没能赶上 0.3.0。不过应该很快就会有 0.3.1。

问题在于我用的是 PRIO\_MIN，而要设最低优先级本该用 PRIO\_MAX。操作系统本来就不该允许你提高优先级，所以用 PRIO\_MIN 应该会让它停留在优先级 0。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Laszlo corrected this, but unfortunately it was too late to make it into 0.3.0.  There will probably be a 0.3.1 soon though.

The problem is I used PRIO\_MIN, I should have used PRIO\_MAX for the lowest priority.  The OS isn't supposed to let you increase priority, so the PRIO\_MIN ought to leave it at priority 0.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=72.msg2886#msg2886>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/182/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoin auto-renice-ing", BitcoinTalk, July 14, 2010. <https://bitcointalk.org/index.php?topic=72.msg2886#msg2886>
- **引用译文**：中本聪：《回复：bitcoin 的自动 renice》，BitcoinTalk 论坛，2010 年 7 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/182-re-bitcoin-auto-renice-ing.md>

---

[← 上一帖](181-re-building-bitcoin-0-3.md) · [返回帖文索引](README.md) · [下一帖 →](183-re-stuck-on-513-blocks.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
