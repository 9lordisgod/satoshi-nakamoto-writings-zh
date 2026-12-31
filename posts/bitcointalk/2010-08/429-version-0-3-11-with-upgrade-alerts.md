# 0.3.11 版本发布，带升级警报

> **原文标题**：Version 0.3.11 with upgrade alerts  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-27 21:54 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=941.msg11439#msg11439> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/429/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/206/#1> |
| 主题帖 | 0.3.11 版本发布，带升级警报（topic 941）· [本项目中该主题帖的首帖](429-version-0-3-11-with-upgrade-alerts.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=941.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/206/) |

---

## 译文

0.3.11 版本现已发布。

改动：

- 加载时对部分 blk*.dat 文件进行检查

- 用 -march=amdfam10 编译了 -4way 代码，速度略有提升

- 时钟偏差太大时给出警告

- 警告 / 错误 / 警报也可以通过 getinfo 命令查看

- 警报系统

警报系统可以在状态栏上显示通知，当你运行的版本因为一项重要的安全更新而需要升级时，它会提醒你。

收到警报后，你的节点还可能进入安全模式，禁用以下 json-rpc 命令（自动化网站会用到这些命令），以免在你来得及升级之前蒙受资金损失：

sendtoaddress

getbalance

getreceivedbyaddress

getreceivedbylabel

listreceivedbyaddress

listreceivedbylabel

如果你认定这是误报、想碰碰运气，可以用 -disablesafemode 开关重新启用它们。

这是一项重要的安全性改进。对很大一类可能出现的问题来说，它能在问题一旦被发现时立即警告所有人，防止大家基于错误信息采取行动。

收到警报后节点仍会照常运行，不会停止生成，因此旧版本仍可能试图制造分叉，但警报系统能确保用户得到警告，不去对分叉中的任何内容采取行动。

下载：

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.11/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.11/)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Version 0.3.11 is now available.

Changes:

- Some blk*.dat checking on load

- Built the -4way code with -march=amdfam10, which makes it a little faster

- Warning if your clock is too far off

- Warnings/errors/alerts can also be seen in the getinfo command

- Alert system

The alert system can display notifications on the status bar to alert you if you're running a version that needs to be upgraded for an important security update.

In response to an alert, your node may also go into safe mode, which disables the following json-rpc commands (used by automated websites) to protect it from losing money until you get a chance to upgrade:

sendtoaddress

getbalance

getreceivedbyaddress

getreceivedbylabel

listreceivedbyaddress

listreceivedbylabel

If you decide it's a false alarm and want to take your chances, you can use the switch -disablesafemode to re-enable them.

This is an important safety improvement.  For a large segment of possible problems, this can warn everyone immediately once a problem is discovered and prevent them from acting on bad information.

Nodes keep operating and do not stop generating in response to an alert, so old versions may still try to make a fork, but the alert system can make sure users are warned not to act on anything in the fork.

Download:

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.11/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.11/)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=941.msg11439#msg11439>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/429/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Version 0.3.11 with upgrade alerts", BitcoinTalk, August 27, 2010. <https://bitcointalk.org/index.php?topic=941.msg11439#msg11439>
- **引用译文**：中本聪：《0.3.11 版本发布，带升级警报》，BitcoinTalk 论坛，2010 年 8 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/429-version-0-3-11-with-upgrade-alerts.md>

---

[← 上一帖](428-re-bitcoin-does-not-violate-mises-regression.md) · [返回帖文索引](README.md) · [下一帖 →](430-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
