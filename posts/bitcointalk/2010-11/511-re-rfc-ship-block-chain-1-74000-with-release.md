# 回复：RFC：随发行包一起分发第 1-74000 号区块链？

> **原文标题**：Re: RFC: ship block chain 1-74000 with release tarballs?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-25 17:51 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1931.msg24438#msg24438> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/511/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/#5> |
| 主题帖 | RFC：随发行包一起分发第 1-74000 号区块链？（topic 1931）· [本项目中该主题帖的首帖](511-re-rfc-ship-block-chain-1-74000-with-release.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1931.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/) |

---

## 译文

花时间的不是下载，而是对它进行验证和建立索引。

从带宽上看，这比你直接下载一个压缩包更高效。Bitcoin 只下载 blk0001.dat 里的数据（目前为 55MB），然后自己构建 blkindex.dat（47MB）。构建 blkindex.dat 正是造成所有磁盘活动的原因。

下载区块期间，它每 500 个区块才把数据库刷写进磁盘一次。你可能会看到区块计数在 ??499 和 ??999 处停顿一下。那就是它在刷写。

自己动手验证和建立索引，是确保索引数据安全的唯一办法。如果你从不受信任的来源复制 blk0001.dat 和 blkindex.dat，就无法知道其中的全部内容是否可信。

也许 Berkeley DB 有一些我们可以调整的设置，用来启用或增大缓存内存。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's not the downloading that takes the time, it's verifying and indexing it.

Bandwidthwise, it's more efficient than if you downloaded an archive.  Bitcoin only downloads the data in blk0001.dat, which is currently 55MB, and builds blkindex.dat itself, which is 47MB.  Building blkindex.dat is what causes all the disk activity.

During the block download, it only flushes the database to disk every 500 blocks.  You may see the block count pause at ??499 and ??999.  That's when it's flushing.

Doing your own verifying and indexing is the only way to be sure your index data is secure.  If you copy blk0001.dat and blkindex.dat from an untrusted source, there's no way to know if you can trust all the contents in them.

Maybe Berkeley DB has some tweaks we can make to enable or increase cache memory.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1931.msg24438#msg24438>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/511/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: RFC: ship block chain 1-74000 with release tarballs?", BitcoinTalk, November 25, 2010. <https://bitcointalk.org/index.php?topic=1931.msg24438#msg24438>
- **引用译文**：中本聪：《回复：RFC：随发行包一起分发第 1-74000 号区块链？》，BitcoinTalk 论坛，2010 年 11 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/511-re-rfc-ship-block-chain-1-74000-with-release.md>

---

[← 上一帖](510-re-opencl-miner-for-the-masses.md) · [返回帖文索引](README.md) · [下一帖 →](512-version-0-3-17.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
