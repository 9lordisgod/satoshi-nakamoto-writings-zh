# 0.3.13 RC1 的 Windows 版，请测试

> **原文标题**：0.3.13 RC1 for Windows, please test  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-30 17:04 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1322.msg14722#msg14722> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/466/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/229/#1> |
| 主题帖 | 0.3.13 RC1 的 Windows 版，请测试（topic 1322）· [本项目中该主题帖的首帖](466-0-3-13-rc1-for-windows-please-test.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1322.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/229/) |

---

## 译文

0.3.13 发布候选版，很快就会正式发布，请大家测试：

[http://www.bitcoin.org/download/bitcoin-0.3.13-rc1-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.13-rc1-win32-setup.exe)

- 在付款获得 1 个确认之前，不将其计入余额，也不予花费

[http://bitcointalk.org/index.php?topic=1306.0](http://bitcointalk.org/index.php?topic=1306.0)

- 内部版本号从 312 改为 31300

- 仅在指定了 -allowreceivebyip 时才接受通过 IP 地址发送的交易

- 去掉了 Berkeley DB 的 DB\_PRIVATE 标志

- 修复了找零中含有不足一美分零头时发送最后一分钱的问题

- 在 Linux 上自动检测是否使用 128 位 4 路 SSE2

Gavin Andresen：

- 新增 -rpcallowip= 选项，接受来自其他机器的 JSON-RPC 连接

- 在 Linux 上收到 SIGTERM 时干净地关闭

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

0.3.13 release candidate, to be released soon so please test:

[http://www.bitcoin.org/download/bitcoin-0.3.13-rc1-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.13-rc1-win32-setup.exe)

- don't count or spend payments until they have 1 confirmation

[http://bitcointalk.org/index.php?topic=1306.0](http://bitcointalk.org/index.php?topic=1306.0)

- internal version number from 312 to 31300

- only accept transactions sent by IP address if -allowreceivebyip is specified

- dropped DB\_PRIVATE Berkeley DB flag

- fix problem sending the last cent with sub-cent fractional change

- auto-detect whether to use 128-bit 4-way SSE2 on Linux

Gavin Andresen:

- option -rpcallowip= to accept json-rpc connections from another machine

- clean shutdown on SIGTERM on Linux

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1322.msg14722#msg14722>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/466/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "0.3.13 RC1 for Windows, please test", BitcoinTalk, September 30, 2010. <https://bitcointalk.org/index.php?topic=1322.msg14722#msg14722>
- **引用译文**：中本聪：《0.3.13 RC1 的 Windows 版，请测试》，BitcoinTalk 论坛，2010 年 9 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/466-0-3-13-rc1-for-windows-please-test.md>

---

[← 上一帖](465-re-i-broke-my-wallet-sends-never-confirm-now.md) · [返回帖文索引](README.md) · [下一帖 →](467-re-bitcoin-wikipedia-page-deleted.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
