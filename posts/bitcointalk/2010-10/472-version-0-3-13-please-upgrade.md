# 0.3.13 版本，请升级

> **原文标题**：Version 0.3.13, please upgrade  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-01 00:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1327.msg14788#msg14788> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/472/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/230/#1> |
| 主题帖 | 0.3.13 版本，请升级（topic 1327）· [本项目中该主题帖的首帖](472-version-0-3-13-please-upgrade.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1327.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/230/) |

---

## 译文

0.3.13 版本现已可用。你应该升级，以防止 0/未确认交易可能带来的问题。注意：如果你还没有花费过 0/未确认的交易，0.3.13 能防止出问题；但如果已经发生了，你就需要 0.3.13.2。

变更：

- 在付款获得 1 个确认之前，不将其计入余额，也不予花费。

- 内部版本号从 312 改为 31300。

- 仅在指定了 -allowreceivebyip 时才接受通过 IP 地址发送的交易。

- 去掉了 Berkeley DB 的 DB\_PRIVATE 标志。

- 修复了找零中含有不足一美分零头时发送最后一分钱的问题。

- 在 Linux 上自动检测是否使用 128 位 4 路 SSE2。

Gavin Andresen：

- 新增 -rpcallowip= 选项，接受来自其他机器的 JSON-RPC 连接。

- 在 Linux 上收到 SIGTERM 时干净地关闭。

下载：

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.13/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.13/)

（感谢 Laszlo 制作 Mac OSX 版本！）

注意：

Linux 64 位版本中的 SSE2 自动检测在 AMD 的 64 位模式下不起作用。请改用这个版本，并告诉我它的检测是否正确：

[http://www.bitcoin.org/download/bitcoin-0.3.13.1-specialbuild-linux64.tar.gz](http://www.bitcoin.org/download/bitcoin-0.3.13.1-specialbuild-linux64.tar.gz)

你仍然可以用 -4way 和 -4way=0 手动控制 SSE2 的使用。

0.3.13.2 版本（SVN rev 161）针对你已经有过 0/未确认交易、而且可能已经花费掉的情况做了改进。这是它的一个 Windows 版本：

[http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Version 0.3.13 is now available.  You should upgrade to prevent potential problems with 0/unconfirmed transactions.  Note: 0.3.13 prevents problems if you haven't already spent a 0/unconfirmed transaction, but if that already happened, you need 0.3.13.2.

Changes:

- Don't count or spend payments until they have 1 confirmation.

- Internal version number from 312 to 31300.

- Only accept transactions sent by IP address if -allowreceivebyip is specified.

- Dropped DB\_PRIVATE Berkeley DB flag.

- Fix problem sending the last cent with sub-cent fractional change.

- Auto-detect whether to use 128-bit 4-way SSE2 on Linux.

Gavin Andresen:

- Option -rpcallowip= to accept json-rpc connections from another machine.

- Clean shutdown on SIGTERM on Linux.

Download:

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.13/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.13/)

(Thanks Laszlo for the Mac OSX build!)

Note:

The SSE2 auto-detect in the Linux 64-bit version doesn't work with AMD in 64-bit mode.  Please try this instead and let me know if it gets it right:

[http://www.bitcoin.org/download/bitcoin-0.3.13.1-specialbuild-linux64.tar.gz](http://www.bitcoin.org/download/bitcoin-0.3.13.1-specialbuild-linux64.tar.gz)

You can still control the SSE2 use manually with -4way and -4way=0.

Version 0.3.13.2 (SVN rev 161) has improvements for the case where you already had 0/unconfirmed transactions that you might have already spent.  Here's a Windows build of it:

[http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1327.msg14788#msg14788>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/472/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Version 0.3.13, please upgrade", BitcoinTalk, October 1, 2010. <https://bitcointalk.org/index.php?topic=1327.msg14788#msg14788>
- **引用译文**：中本聪：《0.3.13 版本，请升级》，BitcoinTalk 论坛，2010 年 10 月 1 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/472-version-0-3-13-please-upgrade.md>

---

[← 上一帖](471-re-0-3-13-rc1-for-windows-please-test.md) · [返回帖文索引](README.md) · [下一帖 →](473-re-version-0-3-13.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
