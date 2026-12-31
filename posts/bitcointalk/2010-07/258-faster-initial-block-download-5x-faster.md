# 更快的初始区块下载（快 5 倍）

> **原文标题**：Faster initial block download (5x faster)  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-23 18:24 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=550.msg5349#msg5349> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/258/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/129/#1> |
| 主题帖 | 更快的初始区块下载（快 5 倍）（topic 550）· [本项目中该主题帖的首帖](258-faster-initial-block-download-5x-faster.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=550.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/129/) |

---

## 译文

通过对数据库设置做了一些调整，我把初始区块下载（initial block download）提速了大约 5 倍。现在下载只要 30 分钟左右。

数据库的默认设置是把每个区块同步写进磁盘，这其实没有必要。我改了设置，让它把改动先缓存在内存里，再成批写出。区块仍然是按事务方式写入的，所以要么改动完整发生，要么完全不发生，无论哪种情况，数据都处于有效状态。

我只在初始区块下载期间启用这项改动。当你距离最新区块不到 2000 个区块时，这些改动会自动关闭，速度降回原来的方式。

我做了一个测试版构建，如果你想现在就开始用：

[http://www.bitcoin.org/download/bitcoin-0.3.2.5-win32.zip](http://www.bitcoin.org/download/bitcoin-0.3.2.5-win32.zip)

[http://www.bitcoin.org/download/bitcoin-0.3.2.5-linux.tar.gz](http://www.bitcoin.org/download/bitcoin-0.3.2.5-linux.tar.gz)

这些二进制文件还包含 Gavin Andresen 的 JSON-RPC HTTP 认证功能，以及 0.3.2 的其他重要安全改进。

过去 24 小时里我一直在跑一个测试：在它做初始区块下载的过程中，每隔 2 到 60 秒随机把它杀掉再重启（可怜的家伙），一直都没出问题。

它处理 wallet.dat 的方式没有任何改动。这项改动只涉及 blk*.dat 和无关紧要的 addr.dat。万一 blk*.dat 坏掉了，随时可以删掉它，让它重新下载。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

By making some adjustments to the database settings, I was able to make the initial block download about 5 times faster.  It downloads in about 30 minutes.

The database default had it writing each block to disk synchronously, which is not necessary.  I changed the settings to let it cache the changes in memory and write them out in a batch.  Blocks are still written transactionally, so either the complete change occurs or none of it does, in either case the data is left in a valid state.

I only enabled this change during the initial block download.  When you come within 2000 blocks of the latest block, these changes turn off and it slows down to the old way.

I built a test build if you'd like to start using it:

[http://www.bitcoin.org/download/bitcoin-0.3.2.5-win32.zip](http://www.bitcoin.org/download/bitcoin-0.3.2.5-win32.zip)

[http://www.bitcoin.org/download/bitcoin-0.3.2.5-linux.tar.gz](http://www.bitcoin.org/download/bitcoin-0.3.2.5-linux.tar.gz)

These binaries also include Gavin Andresen's JSON-RPC HTTP authentication feature and the other important security improvements from 0.3.2.

I've been running a test over the last 24 hours that kills and restarts it randomly every 2-60 seconds (poor thing) while it's trying to do an initial block download and it's been fine.

There are no changes to the way it handles wallet.dat.  This change is only for blk*.dat and the non-critical addr.dat.  You can always delete blk*.dat if it gets screwed up and let it re-download.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=550.msg5349#msg5349>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/258/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Faster initial block download (5x faster)", BitcoinTalk, July 23, 2010. <https://bitcointalk.org/index.php?topic=550.msg5349#msg5349>
- **引用译文**：中本聪：《更快的初始区块下载（快 5 倍）》，BitcoinTalk 论坛，2010 年 7 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/258-faster-initial-block-download-5x-faster.md>

---

[← 上一帖](257-re-bitcoind-not-responding-to-rpc.md) · [返回帖文索引](README.md) · [下一帖 →](259-re-faster-initial-block-download.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
