# 回复：工作量证明难度在上升

> **原文标题**：Re: Proof-of-work difficulty increasing  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-16 17:36 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=43.msg376#msg376> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/60/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/#7> |
| 主题帖 | 工作量证明难度在上升（topic 43）· [本项目中该主题帖的首帖](043-proof-of-work-difficulty-increasing.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=43.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/) |

---

## 译文

**[引用 Suggester 的发言（February 16, 2010, 02:15:49 AM）](https://bitcointalk.org/index.php?topic=43.msg361#msg361)**

> Satoshi，我算了算，我这台较新的 Core 2 Duo 得不间断地跑大约 20 个小时才能生成 ฿50.00！用老一点的电脑就更不知道要等到什么时候了。人们喜欢那种尽快“拥有”某样东西的感觉，有没有办法把生成弄得更容易分割？比如说，不是每 20 小时生成 ฿50，而是每 2 小时生成 ฿5？

我考虑过这个想法，但没有实际可行的办法去做更小的增量。区块生成的频率是在“尽快确认交易”与“网络延迟”之间折中的结果。

算法的目标是平均每小时 6 个区块。如果是 5 bc、每小时 60 个，区块数量会是现在的 10 倍，初始区块下载（initial block download）要花的时间也会是 10 倍。而且反正行不通：那样区块之间平均只有 1 分钟，在网络变大之后就太接近广播延迟了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Suggester on February 16, 2010, 02:15:49 AM](https://bitcointalk.org/index.php?topic=43.msg361#msg361)**

> Satoshi, I figured it will take my modern core 2 duo about 20 hours of nonstop work to create ฿50.00! With older PCs it will take forever. People like to feel that they "own" something as soon as possible, is there a way to make the generation more divisible? So say, instead of making ฿50 every 20 hours, make ฿5 every 2 hours?

I thought about that but there wasn't a practical way to do smaller increments.  The frequency of block generation is balanced between confirming transactions as fast as possible and the latency of the network.

The algorithm aims for an average of 6 blocks per hour.  If it was 5 bc and 60 per hour, there would be 10 times as many blocks and the initial block download would take 10 times as long.  It wouldn't work anyway because that would be only 1 minute average between blocks, too close to the broadcast latency when the network gets larger.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=43.msg376#msg376>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/60/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Proof-of-work difficulty increasing", BitcoinTalk, February 16, 2010. <https://bitcointalk.org/index.php?topic=43.msg376#msg376>
- **引用译文**：中本聪：《回复：工作量证明难度在上升》，BitcoinTalk 论坛，2010 年 2 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/060-re-proof-of-work-difficulty-increasing.md>

---

[← 上一帖](059-re-setting-up-multiple-bitcoin-machines-behind.md) · [返回帖文索引](README.md) · [下一帖 →](061-re-proof-of-work-difficulty-increasing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
