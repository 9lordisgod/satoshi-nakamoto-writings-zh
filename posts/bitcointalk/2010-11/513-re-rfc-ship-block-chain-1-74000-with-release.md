# 回复：RFC：随发行包一起分发第 1-74000 号区块链？

> **原文标题**：Re: RFC: ship block chain 1-74000 with release tarballs?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-26 17:32 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1931.msg24662#msg24662> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/513/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/#9> |
| 主题帖 | RFC：随发行包一起分发第 1-74000 号区块链？（topic 1931）· [本项目中该主题帖的首帖](511-re-rfc-ship-block-chain-1-74000-with-release.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1931.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/) |

---

## 译文

我在一块用了 7 年的慢硬盘上做过测试，带宽和 CPU 显然都不是瓶颈。初始下载花了 1 小时 20 分钟。

如果你花的时间远不止这些——比如达到了 24 小时——那一定是正在从某个非常慢的节点下载，或者你的连接比每秒大约 15KB（120kbps）慢得多，或者是别的什么地方出了问题。出现这种情况时，最好能弄清楚瓶颈看起来出在哪里。

大约每 10 分钟，当最新区块被发送时，它都应该有机会切换到更快的节点。当最新区块被广播时，它会向其他节点请求接下来的 500 个区块，并从发送最快的那个节点继续下载。至少，它应该就是这样工作的。

**[引用 jgarzik 的发言（November 26, 2010, 02:07:43 AM）](https://bitcointalk.org/index.php?topic=1931.msg24522#msg24522)**

> **[引用 satoshi 的发言（November 25, 2010, 05:51:39 PM）](https://bitcointalk.org/index.php?topic=1931.msg24438#msg24438)**
>
> > 也许 Berkeley DB 有一些我们可以调整的设置，用来启用或增大缓存内存。
>
> 下载时你需要 [ACID](http://en.wikipedia.org/wiki/ACID) 的哪些特性？

它可能只是需要更多的读取缓存。为了建立索引，它必须在 blk0001.dat 和 blkindex.dat 里随机地到处读取。它不能假定文件比内存小，尽管目前实际上仍然如此。缓存应该是有效的，因为大部分依赖都是最近的数据。

应该有人用不同的 Berkeley DB 设置做些实验，看看有没有什么设置能让下载显著加快。如果有实质性发现，我们再去敲定具体细节。

**引用**

> 添加 BDB 记录只是在向日志文件追加内容，直到你执行一次检查点。检查点随后会更新主数据库文件。

我们每 500 个区块做一次检查点。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I tested it on a slow 7 year old drive, where bandwidth and CPU were clearly not the bottleneck.  Initial download took 1 hour 20 minutes.

If it's taking a lot longer than that, certainly 24 hours, then it must be downloading from a very slow node, or your connection is much slower than around 15KB per sec (120kbps), or something else is wrong.  It would be nice to know what appears to be the bottleneck when that happens.

Every 10 minutes or so when the latest block is sent, it should have the chance to change to a faster node.  When the latest block is broadcast, it requests the next 500 blocks from other nodes, and continues the download from the one that sends it fastest.  At least, that's how it should work.

**[Quote from: jgarzik on November 26, 2010, 02:07:43 AM](https://bitcointalk.org/index.php?topic=1931.msg24522#msg24522)**

> **[Quote from: satoshi on November 25, 2010, 05:51:39 PM](https://bitcointalk.org/index.php?topic=1931.msg24438#msg24438)**
>
> > Maybe Berkeley DB has some tweaks we can make to enable or increase cache memory.
>
> Which of the [ACID](http://en.wikipedia.org/wiki/ACID) properties do you need, while downloading?

It may only need more read caching.  It has to read randomly all over blk0001.dat and blkindex.dat to index.  It can't assume the file is smaller than memory, although it currently still is.  Caching would be effective, since most dependencies are recent.

Someone should experiment with different Berkeley DB settings and see if there's something that makes the download substantially faster.  If something substantial is discovered, then we can work out the particulars.

**Quote**

> Adding BDB records is simply appending to a log file, until you issue a checkpoint.  The checkpoint then updates the main database file.

We checkpoint every 500 blocks.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1931.msg24662#msg24662>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/513/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: RFC: ship block chain 1-74000 with release tarballs?", BitcoinTalk, November 26, 2010. <https://bitcointalk.org/index.php?topic=1931.msg24662#msg24662>
- **引用译文**：中本聪：《回复：RFC：随发行包一起分发第 1-74000 号区块链？》，BitcoinTalk 论坛，2010 年 11 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/513-re-rfc-ship-block-chain-1-74000-with-release.md>

---

[← 上一帖](512-version-0-3-17.md) · [返回帖文索引](README.md) · [下一帖 →](514-re-version-0-3-17.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
