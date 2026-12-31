# 回复：溢出 bug，严重

> **原文标题**：Re: overflow bug SERIOUS  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-15 22:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=823.msg9573#msg9573> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/372/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/#31> |
| 主题帖 | 溢出 bug，严重（topic 823）· [本项目中该主题帖的首帖](368-re-overflow-bug-serious.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=823.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/) |

---

## 译文

不要去更新那份区块链下载。拿别人的区块链下载时，不要拿正好下到最新处的。稍微旧一点的更好，这样客户端还能自己下载并验证最近的那些区块。

tcatm 的 4 路 SSE2 SHA-256 在 sha256.cpp 文件里，几个修订版之前就已经上传了。

我刚上传了 rev 134，也就是让 Linux 构建启用它来编译的 makefile.unix。现在在 Linux 上编译 rev 134，就会得到 -4way 开关。

如果你因为它而编译出问题，就编辑 makefile.unix，然后：

- 删去 -DFOURWAYSSE2

- 从下面这几行的末尾删去 obj/sha256.o：

bitcoin: $(OBJS) obj/ui.o obj/uibase.o obj/sha256.o

bitcoind: $(OBJS:obj/%=obj/nogui/%) obj/sha256.o

等我构建 0.3.10 的 Linux 版时，里面*一定会*带上 -4way 选项。

以下是 Windows 的补丁下载：

[http://www.bitcoin.org/download/bitcoin-0.3.10-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.10-win32-setup.exe)

[http://www.bitcoin.org/download/bitcoin-0.3.10-win32.zip](http://www.bitcoin.org/download/bitcoin-0.3.10-win32.zip)

SHA1 16645ec5fcdb35bc54bc7195309a1a81105242bb bitcoin-0.3.10-win32-setup.exe

SHA1 4f35ad7711a38fe8c880c6c9beab430824c426d3 bitcoin-0.3.10-win32.zip

步骤：

1) 关闭程序。

2) 下载 knightmb 的 blk 文件，替换你的 blk0001.dat 和 blkindex.dat 文件。

[http://knightmb.dyndns.org/files/bitcoin/blocks/](http://knightmb.dyndns.org/files/bitcoin/blocks/)

[http://rapidshare.com/files/413168038/BitcoinBlocks.torrent](http://rapidshare.com/files/413168038/BitcoinBlocks.torrent)

3) 升级到 0.3.10。

4) 启动时应该只有不到 74000 个区块，然后重新下载其余的。

或者，如果你不想折腾下载 blk 文件，直接这样做也行：

1) 关闭程序。

2) 删除（或移走）blk*.dat

3) 升级到 0.3.10。

4) 它会重新下载全部区块，大概要花一个小时。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Don't update the block chain download.  When you take someone's block chain download, you don't want it right up to the end.  A somewhat old one is better so it can download and verify the most recent blocks.

tcatm's 4-way SSE2 SHA-256 is in the file sha256.cpp and already uploaded a few revs ago.

I just now uploaded rev 134 which is the makefile.unix that enables building with it on Linux.  If you build rev 134 on Linux now you'll get the -4way switch.

If you have problems building because of it, then edit makefile.unix and:

- remove -DFOURWAYSSE2

- remove obj/sha256.o from the end of these lines:

bitcoin: $(OBJS) obj/ui.o obj/uibase.o obj/sha256.o

bitcoind: $(OBJS:obj/%=obj/nogui/%) obj/sha256.o

The 0.3.10 linux build *will* have the -4way option when I build it.

Here are the patch downloads for Windows:

[http://www.bitcoin.org/download/bitcoin-0.3.10-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.10-win32-setup.exe)

[http://www.bitcoin.org/download/bitcoin-0.3.10-win32.zip](http://www.bitcoin.org/download/bitcoin-0.3.10-win32.zip)

SHA1 16645ec5fcdb35bc54bc7195309a1a81105242bb bitcoin-0.3.10-win32-setup.exe

SHA1 4f35ad7711a38fe8c880c6c9beab430824c426d3 bitcoin-0.3.10-win32.zip

Steps:

1) Shut down.

2) Download knightmb's blk files and replace your blk0001.dat and blkindex.dat files.

[http://knightmb.dyndns.org/files/bitcoin/blocks/](http://knightmb.dyndns.org/files/bitcoin/blocks/)

[http://rapidshare.com/files/413168038/BitcoinBlocks.torrent](http://rapidshare.com/files/413168038/BitcoinBlocks.torrent)

3) Upgrade to 0.3.10.

4) It should start out with less than 74000 blocks and redownload the rest.

Or if you don't want to mess with downloading blk files, you can just do this:

1) Shut down.

2) Delete (or move) blk*.dat

3) Upgrade to 0.3.10.

4) It redownloads all blocks, probably take about an hour.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=823.msg9573#msg9573>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/372/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: overflow bug SERIOUS", BitcoinTalk, August 15, 2010. <https://bitcointalk.org/index.php?topic=823.msg9573#msg9573>
- **引用译文**：中本聪：《回复：溢出 bug，严重》，BitcoinTalk 论坛，2010 年 8 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/372-re-overflow-bug-serious.md>

---

[← 上一帖](371-re-overflow-bug-serious.md) · [返回帖文索引](README.md) · [下一帖 →](373-re-overflow-bug-serious.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
