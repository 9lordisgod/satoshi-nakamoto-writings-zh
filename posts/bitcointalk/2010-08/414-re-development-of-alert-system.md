# 回复：警报系统的开发

> **原文标题**：Re: Development of alert system  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-25 15:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=898.msg11150#msg11150> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/414/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/201/#32> |
| 主题帖 | 警报系统的开发（topic 898）· [本项目中该主题帖的首帖](409-development-of-alert-system.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=898.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/201/) |

---

## 译文

它无法远程执行任意操作。也许你们有些人是在回应其他发帖人——是他们建议警报系统应该做更多事情？

一旦有警报，以下 json-rpc 方法会返回错误：

sendtoaddress

getbalance

getreceivedbyaddress

getreceivedbylabel

listreceivedbyaddress

listreceivedbylabel

其余 14 个方法照常工作。

我认为更安全的选项应该默认启用。如果你想让你的服务器继续交易、无视那条提醒它收到的钱可能和溢出 bug 里的那些钱一样的警报，你可以用那个开关，亏了钱也不要怪任何人。

就算让警报保持启用，最坏的情况也只是你的网站停止交易，直到你升级或加上 -disablesafemode 开关。

在节点本来就有风险的情况下，被一段临时停机吓一跳，总好过被小偷把你的全部资金偷个精光。

等将来我们很长时间都没发现新 bug、代码经过了彻底的安全审查也没查出任何问题，就可以把这个机制收敛回去。我并不是在说这会是永恒不变的定局。它还是 beta 软件。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It can't do arbitrary actions remotely.  Maybe some of you are responding to other posters who suggested the alert system should do more?

If there is an alert, the following json-rpc methods return an error:

sendtoaddress

getbalance

getreceivedbyaddress

getreceivedbylabel

listreceivedbyaddress

listreceivedbylabel

The remaining 14 methods function as normal.

I believe the safer option should be enabled by default.  If you want your server to keep trading and ignore an alert saying the money its receiving might be like the money from the overflow bug, then you can use the switch and not blame anyone else if you lose your money.

Worst case if you leave alerts enabled, your site stops trading until you upgrade or add the -disablesafemode switch.

Getting surprised by some temporary down time when your node would otherwise be at risk is better than getting surprised by a thief draining all your inventory.

Someday when we haven't found any new bugs for a long time and it has been thoroughly security reviewed without finding anything, this can be scaled back.  I'm not arguing that this is the permanent way of things forever.  It's still beta software.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=898.msg11150#msg11150>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/414/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Development of alert system", BitcoinTalk, August 25, 2010. <https://bitcointalk.org/index.php?topic=898.msg11150#msg11150>
- **引用译文**：中本聪：《回复：警报系统的开发》，BitcoinTalk 论坛，2010 年 8 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/414-re-development-of-alert-system.md>

---

[← 上一帖](413-re-development-of-alert-system.md) · [返回帖文索引](README.md) · [下一帖 →](415-re-development-of-alert-system.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
