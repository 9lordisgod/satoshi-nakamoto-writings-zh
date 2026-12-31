# 回复：0.3.1 候选版本，请帮忙测试

> **原文标题**：Re: 0.3.1 release candidate, please test  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-15 21:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=383.msg3295#msg3295> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/200/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/#21> |
| 主题帖 | Bitcoin 0.3.1 发布（topic 383）· [本项目中该主题帖的首帖](193-bitcoin-0-3-1-released.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=383.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/) |

---

## 译文

**[引用 knightmb 的发言（July 15, 2010, 07:37:10 PM）](https://bitcointalk.org/index.php?topic=383.msg3269#msg3269)**

> 在 Windows 上，Coin Generation（生成比特币）的优先级仍然被设为 normal（正常）。如果你以 Generate Coin（生成比特币）模式运行 BitCoin，然后跑一个把 CPU 全部吃光的东西（比如 CPU hog：[http://www.microtask.ca/cpuhog.html](http://www.microtask.ca/cpuhog.html)），你会看到 BitCoin 和 CPU hog 以 50/50 平分 CPU，而不是 CPU hog 独占全部 CPU、BitCoin 只以 idle/low 的进程优先级运行。khash/s 也随之减半，这进一步说明这些线程并没有运行在比 normal 更低的优先级上。

我没能复现这个问题。我的机器是双处理器（dual-proc）的，所以我同时跑了两个内存吞噬程序。任务管理器显示 Bitcoin 占用的 CPU 是 0%。khash/sec 计数器一直卡着不动，因为它一点 CPU 都分不到，没法刷新。

你有双处理器吗？你确定你运行的不是只占单个处理器的 hog 程序吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: knightmb on July 15, 2010, 07:37:10 PM](https://bitcointalk.org/index.php?topic=383.msg3269#msg3269)**

> On Windows, the priority of the Coin Generation is still net for normal. If you run BitCoin in Generate Coin mode, then load up something to eat up all the CPU (like CPU hog for example: [http://www.microtask.ca/cpuhog.html](http://www.microtask.ca/cpuhog.html)) you'll see that both BitCoin and CPU hog share the CPU 50/50 instead of CPU Hog taking all the CPU and BitCoin running only on idle/low process. The khash/s is also reduced in half, so further evidence that the threads are not running in a lower than normal prioirty.

I was not able to reproduce this.  I have dual-proc, so I ran two memory hogs.  Bitcoin got 0% of CPU according to the task manager.  The khash/sec meter stayed stuck because it couldn't get any CPU to update it.

Do you have dual-proc?  Are you sure you weren't running a single processor hog?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=383.msg3295#msg3295>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/200/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3.1 release candidate, please test", BitcoinTalk, July 15, 2010. <https://bitcointalk.org/index.php?topic=383.msg3295#msg3295>
- **引用译文**：中本聪：《回复：0.3.1 候选版本，请帮忙测试》，BitcoinTalk 论坛，2010 年 7 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/200-re-0-3-1-release-candidate-please-test.md>

---

[← 上一帖](199-re-website-and-software-translations.md) · [返回帖文索引](README.md) · [下一帖 →](201-re-0-3-1-release-candidate-please-test.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
