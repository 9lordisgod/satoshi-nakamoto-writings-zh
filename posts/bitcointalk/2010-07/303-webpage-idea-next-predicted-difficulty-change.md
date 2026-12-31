# 网页点子：预测下一次难度调整

> **原文标题**：Webpage idea: Next predicted difficulty change  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-31 01:32 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=651.msg6760#msg6760> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/303/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/153/#1> |
| 主题帖 | 网页点子：预测下一次难度调整（topic 651）· [本项目中该主题帖的首帖](303-webpage-idea-next-predicted-difficulty-change.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=651.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/153/) |

---

## 译文

要是有人能做一个页面（比如 [http://www.alloscomp.com/bitcoin/calculator.php](http://www.alloscomp.com/bitcoin/calculator.php) 上那个挺好用的计算器），推算出下一次难度调整会是多少，那就太棒了。

预测的难度调整倍数 =

自上次调整以来的区块数 / 2016

------------------------------------

自上次调整以来的时间 / 14 天

举例来说，如果只用了 3.5 天（而不是 7 天）就走完了到下一次调整的一半路程，我们就可以预期难度翻倍：

(1008/2016) / (3.5/14) = 0.5/0.25 = 2.0

另外，它还可以显示下一次调整预计发生的时间，并说明上一次调整是什么时候、变化了多少。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It would be neat if someone had a page (like that handy calculator at [http://www.alloscomp.com/bitcoin/calculator.php](http://www.alloscomp.com/bitcoin/calculator.php)) that projects what the next difficulty adjustment will be.

projected difficulty adjustment multiplier =

blocks\_since\_last\_adjustment / 2016

------------------------------------

time\_since\_last\_adjustment / 14\_days

For instance, if it already got half way to the next adjustment in only 3.5 days instead of 7, we would expect difficulty to double:

(1008/2016) / (3.5/14) = 0.5/0.25 = 2.0

Also, it could show the predicted time when the next adjustment will occur, and tell when the last adjustment was and how much it changed.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=651.msg6760#msg6760>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/303/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Webpage idea: Next predicted difficulty change", BitcoinTalk, July 31, 2010. <https://bitcointalk.org/index.php?topic=651.msg6760#msg6760>
- **引用译文**：中本聪：《网页点子：预测下一次难度调整》，BitcoinTalk 论坛，2010 年 7 月 31 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/303-webpage-idea-next-predicted-difficulty-change.md>

---

[← 上一帖](302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](304-re-linux-distribution-download.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
