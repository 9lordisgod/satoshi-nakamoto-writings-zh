# 回复：生成速度大幅变慢

> **原文标题**：Re: generation slowed down dramatically  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-23 00:49 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=61.msg433#msg433> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/67/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/35/#4> |
| 主题帖 | 生成速度大幅变慢（topic 61）· [本项目中该主题帖的首帖](067-re-generation-slowed-down-dramatically.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=61.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/35/) |

---

## 译文

只是随机碰上了一阵坏运气而已。在我看来它很平稳。

竞争要到下一次自动重新设定目标（retarget）时才会产生影响，而我们还没到那一步。

调整是每 2016 个区块一次。要计算我们朝下一次调整走了多远，用区块总数除以 2016，小数部分就是当前的进度。

我的粗略估算：42032 区块 / 2016 = 20.85，也就是已走完 85% 的路程。距离下一次调整还剩约 1.5 天。到时候距离上一次调整只有大约 10 天，而目标是 14 天，所以 14/10 = 1.4，难度上调 40% 左右。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Just a random streak of bad luck.  It looks steady to me.

Competition doesn't have an effect until the next automatic retarget adjustment, and we haven't reached the next one yet.

The adjustments are every 2016 blocks.  To calculate our progress towards the next one, divide the block total by 2016.  The fractional part is how far we are to the next one.

My back-of-the-envelope projection: 42032 blocks/2016 = 20.85 = 85% of the way.  About 1.5 days to go until the next one.  That'll only be about 10 days since the last one, the target is 14 days, so 14/10 = 1.4 = around 40% difficulty increase.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=61.msg433#msg433>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/67/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: generation slowed down dramatically", BitcoinTalk, February 23, 2010. <https://bitcointalk.org/index.php?topic=61.msg433#msg433>
- **引用译文**：中本聪：《回复：生成速度大幅变慢》，BitcoinTalk 论坛，2010 年 2 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/067-re-generation-slowed-down-dramatically.md>

---

[← 上一帖](066-ui-improvements.md) · [返回帖文索引](README.md) · [下一帖 →](068-re-ui-improvements.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
