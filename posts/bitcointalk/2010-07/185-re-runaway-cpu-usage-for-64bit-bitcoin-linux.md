# 回复：64 位 BitCoin（Linux 客户端）CPU 占用失控

> **原文标题**：Re: Runaway CPU usage for 64bit BitCoin (Linux Client)  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-14 18:45 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=299.msg2908#msg2908> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/185/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/91/#18> |
| 主题帖 | 64 位 BitCoin（Linux 客户端）CPU 占用失控（topic 299）· [本项目中该主题帖的首帖](185-re-runaway-cpu-usage-for-64bit-bitcoin-linux.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=299.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/91/) |

---

## 译文

在最初错误地尝试把自己设为最低优先级之后，生成线程只有在发现区块时才会再次暂时改变自己的优先级。当你找到一个区块时，你肯定希望它赶在别人抢先找到、让你的区块作废之前，尽快把它广播出去。生成线程每隔几天才会以更高优先级运行不到一秒。

应该很快会为此发布 0.3.1。在发布之前，还有几个其他问题我们需要在 0.3.1 里着手修掉。

**[引用 knightmb 的发言（July 12, 2010, 10:39:13 PM）](https://bitcointalk.org/index.php?topic=299.msg2409#msg2409)**

> 另外，我把另一个 GUI 问题的原因也查明了。

>

> “最小化到托盘而不是任务栏”这个选项正是吃掉我系统全部 CPU 的元凶。把它关掉之后，CPU 占用失控的问题就解决了。

>

> 这似乎只影响 64 位客户端，我手头的 32 位客户端好像都不受影响。

>

> 我还注意到在 64 位客户端上会发生这样的情况：它不断生成多个“托盘”图标，直到 X server 最终倒下。所以我想我是不是该把这个 bug 提交到什么地方去？ :-/

有意思。我知道 Ubuntu 上最小化到托盘的功能非常笨重，但不知道它还有把 CPU 吃满的问题。还有其他人能复现这个问题吗？我们以前在 Linux 上是禁用这个功能的，但后来觉得，与其彻底失去这个功能，不如保留一个不完美的 UI。我在想，我们或许应该在 Linux 上再次禁用它。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

After it initially tries incorrectly to set itself to the lowest priority, the generate thread only changes its priority again temporarily when it finds a block.  When you've found a block, you should want it to hurry up and broadcast it as soon a possible before someone else finds one and makes yours invalid.  The generate thread only changes to higher priority for less than a second every few days.

There should be a 0.3.1 release for this soon.  There are a few other issues we need to look at fixing in 0.3.1 before making a release.

**[Quote from: knightmb on July 12, 2010, 10:39:13 PM](https://bitcointalk.org/index.php?topic=299.msg2409#msg2409)**

> On a side note, I've tracked down the other GUI issue.
>
> The "minimize to tray instead of taskbar" is what was eating up all the CPU on my system. After I turned this off, the issue was resolved with Runaway CPU.
>
> This only seems to affect the 64 bit Client, as the 32 bit Clients I have don't seem to be affected by this.
>
> I did notice on the 64 bit Client, what happens is, it spawns multiple "tray" icons until X server finally kills over, so I guess I should submit that as a bug to somewhere?  :-/

That's interesting.  I know the minimize to tray on Ubuntu is very clunky, but I didn't know it had a CPU peg problem too.  Anyone else able to reproduce this problem?  We had this feature disabled on Linux before, but then it seemed better to have the imperfect UI than to lose the feature entirely.  I'm thinking we should disable it again on Linux.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=299.msg2908#msg2908>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/185/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Runaway CPU usage for 64bit BitCoin (Linux Client)", BitcoinTalk, July 14, 2010. <https://bitcointalk.org/index.php?topic=299.msg2908#msg2908>
- **引用译文**：中本聪：《回复：64 位 BitCoin（Linux 客户端）CPU 占用失控》，BitcoinTalk 论坛，2010 年 7 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/185-re-runaway-cpu-usage-for-64bit-bitcoin-linux.md>

---

[← 上一帖](184-re-error-on-ubuntu-10-04.md) · [返回帖文索引](README.md) · [下一帖 →](186-re-warning-this-block-was-not-received-by-any.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
