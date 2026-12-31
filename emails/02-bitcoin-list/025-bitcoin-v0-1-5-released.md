# [bitcoin-list] Bitcoin v0.1.5 发布

> **原文标题**：[bitcoin-list] Bitcoin v0.1.5 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：bitcoin-list 邮件列表  
> **发表时间**：2009-02-04 19:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://sourceforge.net/p/bitcoin/mailman/message/21500063/> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/25/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/9/#21500063> |

---

## 译文

0.1.5 版现已可用。它修复了 Nicholas 遇到的那个问题，加入了磁盘已满检查，还做了一些改动，尽力改进那些令人困惑的地方。

特别感谢 Nicholas 和 Dustin 的所有帮助与反馈！

下载链接：

http://sourceforge.net/project/showfiles.php?group_id=244765&package_id=298441

更新内容：

- 磁盘已满警告

- 修复了 DNS 查找失败时可能出现的一个 bug

- 禁止在地址簿中录入你自己的地址——那样会令人困惑地改变你自己地址的标签

- 把找零地址（change address）按钮移到了选项下的菜单里

- 一些微调，让它更快地建立连接

- 退出时关闭套接字（socket）

- 为低于 1 美分的交易引入了最低手续费

- 隐藏了只有一个选项的交易类型选择框

- 稍微整理了一下 ParseMoney

- 消息文本重新排版，稍微整洁了一些

- 更改了交易详情对话框中的字体

- 在交易详情中为生成的比特币增加了一些说明文字

- 重新措辞了“用比特币地址接收的交易”的描述文字

Satoshi Nakamoto

http://www.bitcoin.org

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Version 0.1.5 is now available.  It includes the fix for the problem Nicholas had, checking for disk full and changes to try to improve things that were confusing.

Special thanks to Nicholas and Dustin for all their help and feedback!

Download link:

http://sourceforge.net/project/showfiles.php?group_id=244765&package_id=298441

Changes:

- disk full warning

- fixed a bug that could occur if dns lookup failed

- prevent entering your own address in the address book, which confusingly changed the label for your own address

- moved change address button to menu under options

- tweaks to make it get connected faster

- close sockets on exit

- created minimum fee for transactions less than 1 cent

- hid the transaction-type selection box that only had one choice

- cleaned up ParseMoney a little

- slightly cleaner reformatting of message text

- changed the font in transaction details dialog

- added some explanation text to transaction details for generated coins

- reworded the description for transactions received with bitcoin address

Satoshi Nakamoto

http://www.bitcoin.org

</details>

---

## 来源与引用

- **原始出处**：<https://sourceforge.net/p/bitcoin/mailman/message/21500063/>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/25/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[bitcoin-list] Bitcoin v0.1.5 released", bitcoin-list, February 4, 2009. <https://sourceforge.net/p/bitcoin/mailman/message/21500063/>
- **引用译文**：中本聪：《[bitcoin-list] Bitcoin v0.1.5 发布》，bitcoin-list 邮件列表，2009 年 2 月 4 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/02-bitcoin-list/025-bitcoin-v0-1-5-released.md>

---

[← 上一封](024-re-problems.md) · [返回邮件索引](README.md) · [下一封 →](026-re-bitcoin-v0-1-5-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
