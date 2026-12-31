# 回复：命令行与 JSON-RPC

> **原文标题**：Re: Command Line and JSON-RPC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-03-05 01:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=63.msg633#msg633> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/89/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/#22> |
| 主题帖 | 命令行与 JSON-RPC（topic 63）· [本项目中该主题帖的首帖](../2010-02/071-command-line-and-json-rpc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=63.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/) |

---

## 译文

**[引用 sirius-m 的发言（February 24, 2010, 06:17:35 PM）](https://bitcointalk.org/index.php?topic=63.msg502#msg502)**

> 这很奇怪……当我在 64 位 Linux 服务器上以守护进程方式启动 Bitcoin 时，它会把剩余的 250MB 内存全部吃光，再吃掉 700MB 交换空间，最后崩溃。而在我的 32 位 Ubuntu 桌面机上，它运行正常，内存占用停留在 15MB。服务器上跑的是 64 位构建的 Bitcoin。也许是构建出了什么问题。

sirius-m 把这个问题调试清楚了，与 64 位有关。

修复现在已经在 SVN 上，文件是 util.cpp。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: sirius-m on February 24, 2010, 06:17:35 PM](https://bitcointalk.org/index.php?topic=63.msg502#msg502)**

> This is strange... When I start Bitcoin as a daemon on my 64 bit Linux server, it eats up all the 250MB of remaining RAM, 700MB of swap and eventually crashes. On my 32 bit Ubuntu desktop, it works fine and stays at 15MB of memory usage. The server is running a 64 bit build of Bitcoin. Maybe there's something wrong with the build or something.

sirius-m debugged this, it was 64-bit related.

The fix is now available on SVN, file util.cpp.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=63.msg633#msg633>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/89/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Command Line and JSON-RPC", BitcoinTalk, March 5, 2010. <https://bitcointalk.org/index.php?topic=63.msg633#msg633>
- **引用译文**：中本聪：《回复：命令行与 JSON-RPC》，BitcoinTalk 论坛，2010 年 3 月 5 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-03/089-re-command-line-and-json-rpc.md>

---

[← 上一帖](088-re-money-transfer-regulations.md) · [返回帖文索引](README.md) · [下一帖 →](090-re-bitcoin-auto-renice-ing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
