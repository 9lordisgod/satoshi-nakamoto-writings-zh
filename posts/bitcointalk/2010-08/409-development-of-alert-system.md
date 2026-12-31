# 警报系统的开发

> **原文标题**：Development of alert system  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-22 23:55 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=898.msg10722#msg10722> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/409/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/201/#1> |
| 主题帖 | 警报系统的开发（topic 898）· [本项目中该主题帖的首帖](409-development-of-alert-system.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=898.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/201/) |

---

## 译文

我一直在编写警报系统。警报通过网络广播，并适用于一个版本号范围。警报消息用一把只有我持有的私钥签名。

节点收到警报后可以做两件事：

- 在状态栏上显示一条警告消息。

- 让 json-rpc 接口中处理资金的方法返回错误。

在溢出 bug 或分叉这类用户可能无法信任所收款项的情况下，警报应当能让旧版本在升级之前基本保持安全。手动操作的用户在查看收到的付款时会注意到状态栏的警告，json-rpc 的安全模式则会阻止自动化网站继续进行任何交易，直到它们升级。

警报期间会返回错误的 json-rpc 方法有：

sendtoaddress

getbalance

getreceivedbyaddress

getreceivedbylabel

listreceivedbyaddress

listreceivedbylabel

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I've been working on writing the alert system.  Alerts are broadcast through the network and apply to a range of version numbers.  Alert messages are signed with a private key that only I have.

Nodes can do two things in response to an alert:

- Put a warning message on the status bar.

- Make the money handling methods of the json-rpc interface return an error.

In cases like the overflow bug or a fork where users may not be able to trust received payments, the alert should keep old versions mostly safe until they upgrade.  Manual users should notice the status bar warning when looking for received payments, and the json-rpc safe mode stops automated websites from making any more trades until they're upgraded.

The json-rpc methods that return errors during an alert are:

sendtoaddress

getbalance

getreceivedbyaddress

getreceivedbylabel

listreceivedbyaddress

listreceivedbylabel

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=898.msg10722#msg10722>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/409/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Development of alert system", BitcoinTalk, August 22, 2010. <https://bitcointalk.org/index.php?topic=898.msg10722#msg10722>
- **引用译文**：中本聪：《警报系统的开发》，BitcoinTalk 论坛，2010 年 8 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/409-development-of-alert-system.md>

---

[← 上一帖](408-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in.md) · [返回帖文索引](README.md) · [下一帖 →](410-re-integrating-digital-payments-into-p2p.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
