# 0.3.10 版本——区块 74638 溢出补丁！

> **原文标题**：Version 0.3.10 - block 74638 overflow PATCH!  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-15 23:48 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=827.msg9590#msg9590> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/376/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/186/#1> |
| 主题帖 | 0.3.10 版本——区块 74638 溢出补丁！（topic 827）· [本项目中该主题帖的首帖](376-version-0-3-10-block-74638-overflow-patch.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=827.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/186/) |

---

## 译文

0.3.10 版本修复了区块 74638 的溢出 bug。 [http://bitcointalk.org/index.php?topic=823](http://bitcointalk.org/index.php?topic=823)

Linux 版包含了 tcatm 的 4 路 SSE2 SHA-256，在 i5、i7（开启超线程时）和 AMD 的 CPU 上能让生成更快。试试 "-4way" 开关启用它，看看对你来说是不是更快。

从 sourceforge 网站下载：

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.10/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.10/)

SHA1 16645ec5fcdb35bc54bc7195309a1a81105242bb bitcoin-0.3.10-win32-setup.exe

SHA1 4f35ad7711a38fe8c880c6c9beab430824c426d3 bitcoin-0.3.10-win32.zip

SHA1 e3fda1ddb31b0d5c35156cacd80dee6ea6ae6423 bitcoin-0.3.10-linux.tar.gz

SHA1 b812ccff4881778b9090f7c0b0255bcba7b078ac bitcoin-0.3.10-macosx.zip

现在已经不需要删除 blk*.dat 了。好的区块链已经超过了坏的区块链，所以直接升级就行，客户端会自动把坏的区块链重组（reorg）掉。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Version 0.3.10 patches the block 74638 overflow bug.   [http://bitcointalk.org/index.php?topic=823](http://bitcointalk.org/index.php?topic=823)

The Linux version includes tcatm's 4-way SSE2 SHA-256 that makes generating faster on i5, i7 (with hyperthreading) and AMD CPU's.  Try the "-4way" switch to enable it and check if it's faster for you.

Download from sourceforge:

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.10/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.10/)

SHA1 16645ec5fcdb35bc54bc7195309a1a81105242bb bitcoin-0.3.10-win32-setup.exe

SHA1 4f35ad7711a38fe8c880c6c9beab430824c426d3 bitcoin-0.3.10-win32.zip

SHA1 e3fda1ddb31b0d5c35156cacd80dee6ea6ae6423 bitcoin-0.3.10-linux.tar.gz

SHA1 b812ccff4881778b9090f7c0b0255bcba7b078ac bitcoin-0.3.10-macosx.zip

It is no longer necessary to delete blk*.dat.  The good block chain has overtaken the bad block chain, so you can just upgrade and it'll automatically reorg away the bad block chain.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=827.msg9590#msg9590>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/376/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Version 0.3.10 - block 74638 overflow PATCH!", BitcoinTalk, August 15, 2010. <https://bitcointalk.org/index.php?topic=827.msg9590#msg9590>
- **引用译文**：中本聪：《0.3.10 版本——区块 74638 溢出补丁！》，BitcoinTalk 论坛，2010 年 8 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/376-version-0-3-10-block-74638-overflow-patch.md>

---

[← 上一帖](375-re-overflow-bug-serious.md) · [返回帖文索引](README.md) · [下一帖 →](377-re-0-3-10-1-question-on-where-block-should-be.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
