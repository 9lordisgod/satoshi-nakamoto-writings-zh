# 回复：一台电脑，多个钱包

> **原文标题**：Re: Multiple Wallets, one computer  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-25 16:53 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=665.msg18508#msg18508> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/498/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/158/#19> |
| 主题帖 | 一台电脑，多个钱包（topic 665）· [本项目中该主题帖的首帖](497-re-multiple-wallets-one-computer.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=665.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/158/) |

---

## 译文

下面是一段伪代码，展示你会如何使用基于账户的命令。这确实让网站集成容易多了。

print “请发送到 ” + getaccountaddress(username) + “ 来给你的账户充值”

print “余额：” + getbalance(username, 0)

print “可用余额：” + getbalance(username, 6)

// 如果做成了一笔销售，就把钱从他们的账户里移出

move(username, "", amount, 6)

// 提现

sendfrom(username, bitcoinaddress, amount, 6)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Here's some pseudocode of how you would use the account based commands.  It sure makes website integration a lot easier.

print "send to " + getaccountaddress(username) + " to fund your account"

print "balance: " + getbalance(username, 0)

print "available balance: " + getbalance(username, 6)

// if you make a sale, move the money out of their account

move(username, "", amount, 6)

// withdrawal

sendfrom(username, bitcoinaddress, amount, 6)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=665.msg18508#msg18508>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/498/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Multiple Wallets, one computer", BitcoinTalk, October 25, 2010. <https://bitcointalk.org/index.php?topic=665.msg18508#msg18508>
- **引用译文**：中本聪：《回复：一台电脑，多个钱包》，BitcoinTalk 论坛，2010 年 10 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/498-re-multiple-wallets-one-computer.md>

---

[← 上一帖](497-re-multiple-wallets-one-computer.md) · [返回帖文索引](README.md) · [下一帖 →](499-re-win7-64bit-since-last-patch-tues-now-crashes.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
