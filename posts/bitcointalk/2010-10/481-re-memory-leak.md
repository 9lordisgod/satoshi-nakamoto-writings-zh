# 回复：内存泄漏

> **原文标题**：Re: Memory leak  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-03 22:07 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1023.msg15150#msg15150> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/481/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/217/#5> |
| 主题帖 | 内存泄漏（topic 1023）· [本项目中该主题帖的首帖](../2010-09/452-re-memory-leak.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1023.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/217/) |

---

## 译文

你连上的是你自己。全部 21 次连接尝试都是连向一个版本号为 31300（0.3.13）的节点。还不是每个人都用上了 0.3.13。

IRC 看起来工作正常。它应该还有别的节点可以试。

可能还需要我做点什么，确保它在断开之后不会立刻再次尝试连接自己。不过我看不出这是怎么发生的：它本应重置 nLastTry，从而把这个地址排到队列末尾，但日志里没有体现出来。

你可以试试把 addr.dat 挪到别处。也许它里面有什么问题。

你是在用 -addnode 吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

You're connecting to yourself.  All 21 connection attempts were to a node with version 31300 (0.3.13).  Not everyone has 0.3.13 yet.

IRC seems to be working.  It ought to have other nodes to try.

There may be something I need to do to make sure it doesn't try to connect to itself again right away after disconnecting.  I can't see how it's happening though, it should be resetting nLastTry which would put it to the back of the queue, but the log doesn't show it.

You can try moving addr.dat aside.  Maybe there's something wrong in it.

Are you using -addnode?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1023.msg15150#msg15150>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/481/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Memory leak", BitcoinTalk, October 3, 2010. <https://bitcointalk.org/index.php?topic=1023.msg15150#msg15150>
- **引用译文**：中本聪：《回复：内存泄漏》，BitcoinTalk 论坛，2010 年 10 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/481-re-memory-leak.md>

---

[← 上一帖](480-re-version-0-3-13-please-upgrade.md) · [返回帖文索引](README.md) · [下一帖 →](482-re-version-0-3-13-please-upgrade.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
