# 账户功能示例代码

> **原文标题**：Accounts example code  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-10 19:21 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2202.msg28947#msg28947> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/536/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/257/#1> |
| 主题帖 | 账户功能示例代码（topic 2202）· [本项目中该主题帖的首帖](536-accounts-example-code.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2202.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/257/) |

---

## 译文

下面是一些示例伪代码，演示如何使用 0.3.18 版本中新增的基于账户（Accounts）功能的各个命令。

print "send to " + getaccountaddress(username) + " to fund your account"

print "balance: " + getbalance(username, 0)

print "available balance: " + getbalance(username, 6)

// 如果做成了一笔销售，就把这笔钱从对方的账户转移到你的 "" 账户里

if (move(username, "", amount, 6, "purchased item"))

SendTheGoods()

// 取款

sendfrom(username, bitcoinaddress, amount, 6, "withdrawal by user")

你可以使用 listtransactions(username) 来向他们展示一份其最近交易记录的列表。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Some sample pseudocode using the new Accounts based commands in 0.3.18.

print "send to " + getaccountaddress(username) + " to fund your account"

print "balance: " + getbalance(username, 0)

print "available balance: " + getbalance(username, 6)

// if you make a sale, move the money from their account to your "" account

if (move(username, "", amount, 6, "purchased item"))

SendTheGoods()

// withdrawal

sendfrom(username, bitcoinaddress, amount, 6, "withdrawal by user")

You can use listtransactions(username) to show them a list of their recent transactions.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2202.msg28947#msg28947>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/536/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Accounts example code", BitcoinTalk, December 10, 2010. <https://bitcointalk.org/index.php?topic=2202.msg28947#msg28947>
- **引用译文**：中本聪：《账户功能示例代码》，BitcoinTalk 论坛，2010 年 12 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/536-accounts-example-code.md>

---

[← 上一帖](535-re-bitdns-and-generalizing-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](537-re-bitdns-and-generalizing-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
