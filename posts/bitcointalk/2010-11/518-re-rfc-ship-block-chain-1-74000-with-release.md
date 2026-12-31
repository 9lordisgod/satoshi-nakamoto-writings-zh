# 回复：RFC：随发行包一起分发第 1-74000 号区块链？

> **原文标题**：Re: RFC: ship block chain 1-74000 with release tarballs?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-28 17:13 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1931.msg25138#msg25138> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/518/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/#20> |
| 主题帖 | RFC：随发行包一起分发第 1-74000 号区块链？（topic 1931）· [本项目中该主题帖的首帖](511-re-rfc-ship-block-chain-1-74000-with-release.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1931.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/) |

---

## 译文

抛开前面说的其他一切不谈，当前的下一步是：

**引用**

> 应该有人用不同的 Berkeley DB 设置做些实验，看看有没有什么设置能让下载明显加快。如果有实质性的发现，我们再去敲定具体细节。

我尤其怀疑，更大的读取缓存可能会带来很大帮助。

**[引用 jgarzik 的发言（November 28, 2010, 02:33:29 AM）](https://bitcointalk.org/index.php?topic=1931.msg25017#msg25017)**

> IRC 上又来了一位新用户，这次是 Linux，下载速度是每 4 秒一个区块——估计总下载时间要 4 天左右。

那就说明还有更具体的地方出了问题。这并不是正常的初始下载耗时。没有更多细节就无法诊断。如果是下载慢导致的，那么在 10 到 20 分钟之后——此时下一个区块的广播本应让它切换到更快的源——速度有没有提上来？debug.log 里可能有线索。他们的互联网连接有多快？是一直都慢，还是只在某个时间点慢了下来？

**引用**

> 我们已经把创世区块直到第 74000 号区块的哈希硬编码（编译）进了 bitcoin，所以没有理由不能从*任何地方*自动下载一份区块数据库的压缩 zip 包，解压、验证，然后开始运行。

74000 这个检查点不足以保护你，而且如果下载已经过了 74000，它就毫无作用。-checkblocks 能做的更多，但同样很容易被绕过。你依然必须信任 zip 包的提供者。

如果真有“验证”这一步，那耗时会和现在正常的初始下载一样长——而在初始下载中，瓶颈是建立索引，而不是下载数据。

**[引用 jgarzik 的发言（November 28, 2010, 07:33:55 AM）](https://bitcointalk.org/index.php?topic=1931.msg25058#msg25058)**

> 想必将来某个时候会出现只下载区块头的轻量客户端，但届时那种客户端依然会有数十万之多……

每个区块头 80 字节，也没有索引工作要做。可能 1 分钟就搞定。

**引用**

> 用一个并非为批量数据传输而设计的协议（bitcoin P2P）传输未压缩的数据。

这些数据大部分是哈希、密钥和签名，本身就无法压缩。

初始下载的速度并不反映协议的批量数据传输速率。真正的制约因素是下载过程中的索引建立。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Despite everything else said, the current next step is:

**Quote**

> Someone should experiment with different Berkeley DB settings and see if there's something that makes the download substantially faster.  If something substantial is discovered, then we can work out the particulars.

In particular, I suspect that more read caching might help a lot.

**[Quote from: jgarzik on November 28, 2010, 02:33:29 AM](https://bitcointalk.org/index.php?topic=1931.msg25017#msg25017)**

> Another new user on IRC, Linux this time, was downloading at a rate of 1 block every 4 seconds -- estimated total download time around 4 days.

Then something more specific was wrong.  That's not due to normal initial download time.  Without more details, it can't be diagnosed.  If it was due to slow download, did it speed up after 10-20 minutes when the next block broadcast should have made it switch to a faster source?  debug.log might have clues.  How fast is their Internet connection?  Was it steadily slow, or just slow down at one point?

**Quote**

> We have the hashes for genesis block through block 74000 hardcoded (compiled) into bitcoin, so there's no reason why we shouldn't be able to automatically download a compressed zipfile of the block database from *anywhere*, unpack it, verify it, and start running.

The 74000 checkpoint is not enough to protect you, and does nothing if the download is already past 74000.  -checkblocks does more, but is still easily defeated.  You still must trust the supplier of the zipfile.

If there was a "verify it" step, that would take as long as the current normal initial download, in which it is the indexing, not the data download, that is the bottleneck.

**[Quote from: jgarzik on November 28, 2010, 07:33:55 AM](https://bitcointalk.org/index.php?topic=1931.msg25058#msg25058)**

> Presumably at some point there will be a lightweight client that only downloads block headers, but there will still be hundreds of thousands of those...

80 bytes per header and no indexing work.  Might take 1 minute.

**Quote**

> uncompressed data using a protocol (bitcoin P2P) that wasn't designed for bulk data transfer.

The data is mostly hashes and keys and signatures that are uncompressible.

The speed of initial download is not a reflection of the bulk data transfer rate of the protocol.  The gating factor is the indexing while it downloads.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1931.msg25138#msg25138>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/518/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: RFC: ship block chain 1-74000 with release tarballs?", BitcoinTalk, November 28, 2010. <https://bitcointalk.org/index.php?topic=1931.msg25138#msg25138>
- **引用译文**：中本聪：《回复：RFC：随发行包一起分发第 1-74000 号区块链？》，BitcoinTalk 论坛，2010 年 11 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/518-re-rfc-ship-block-chain-1-74000-with-release.md>

---

[← 上一帖](517-re-cooperative-mining.md) · [返回帖文索引](README.md) · [下一帖 →](519-re-is-safe-running-bitcoins-with-the-same-wallet.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
