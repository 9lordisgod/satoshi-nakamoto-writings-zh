# [bitcoin-list] Bitcoin 0.3.18 已发布

> **原文标题**：[bitcoin-list] Bitcoin 0.3.18 is released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：bitcoin-list 邮件列表  
> **发表时间**：2010-12-08 23:11 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://sourceforge.net/p/bitcoin/mailman/message/26722835/> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/33/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/15/#26722835> |

---

## 译文

0.3.18 版现已可用。

更新内容：

- 修复了一个 wallet.dat 兼容性问题：先从 0.3.17 降级、之后再升级时会出问题

- 加入 IsStandard() 检查，区块中只包含已知类型的交易

- Jgarzik 的优化，让初始区块下载（initial block download）稍微加快了一些

本版本最主要的新增内容，是 Gavin 一直在开发的基于账户（Accounts）的 JSON-RPC 命令（详情见 <http://www.bitcoin.org/smf/index.php?topic=1886.0>）。

- getaccountaddress

- sendfrom

- move

- getbalance

- listtransactions

下载：

http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.18/

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Version 0.3.18 is now available.

Changes:

- Fixed a wallet.dat compatibility problem if you downgraded from 0.3.17 and then upgraded again

- IsStandard() check to only include known transaction types in blocks

- Jgarzik's optimisation to speed up the initial block download a little

The main addition in this release is the Accounts-based JSON-RPC commands that Gavin's been working on (more details at http://www.bitcoin.org/smf/index.php?topic=1886.0).

- getaccountaddress

- sendfrom

- move

- getbalance

- listtransactions

Download:

http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.18/

</details>

---

## 来源与引用

- **原始出处**：<https://sourceforge.net/p/bitcoin/mailman/message/26722835/>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/33/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[bitcoin-list] Bitcoin 0.3.18 is released", bitcoin-list, December 8, 2010. <https://sourceforge.net/p/bitcoin/mailman/message/26722835/>
- **引用译文**：中本聪：《[bitcoin-list] Bitcoin 0.3.18 已发布》，bitcoin-list 邮件列表，2010 年 12 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/02-bitcoin-list/033-bitcoin-0-3-18-is-released.md>

---

[← 上一封](032-alert-we-are-investigating-a-problem.md) · [返回邮件索引](README.md) · [下一封 →](034-bitcoin-0-3-19-is-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
