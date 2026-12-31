# 回复：在 NAT 后面架设多台比特币机器

> **原文标题**：Re: Setting up multiple bitcoin machines behind NAT  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-16 01:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=54.msg360#msg360> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/59/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/29/#2> |
| 主题帖 | 在 NAT 后面架设多台比特币机器（topic 54）· [本项目中该主题帖的首帖](059-re-setting-up-multiple-bitcoin-machines-behind.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=54.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/29/) |

---

## 译文

目前还没有实现这一点的端口设置。这是个尚未实现的功能。你只能把 NAT 设置成向其中一台电脑做端口转发。（我之前说过一些关于 NAT 端口转换的想法，但那行不通，其他节点不知道要连接那个端口）

如果愿意，作为一种小的优化，你可以把其余的电脑都这样运行：

bitcoin -connect=&lt;第一台电脑的 IP>

这样它们所有的网络通信都经由第一台电脑，而不必各自单独连上互联网去获取同样的信息。这能节省带宽，不过它本来占用的带宽也不多，所以除非你有非常多的电脑，否则影响不大。

为了在第一台电脑宕机时留个冗余，你可以让两台电脑向外连接，其余的电脑同时连接这两台。前两台按正常方式运行，其余的这样运行：

bitcoin -connect=&lt;IP1> -connect=&lt;IP2>

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Right now there isn't a port number setting to do that.  It's a feature yet to be implemented.  You can only set up your NAT to port-forward to one of the computers.  (I said something earlier about NAT port translation, but that wouldn't work, other nodes wouldn't know to connect to that port)

If you want, as a small optimization, you could run the rest of your computers as:

bitcoin -connect=&lt;the IP of the first computer>

so they get all their network communication from the first computer and don't all connect over the net individually for the same information.  This saves bandwidth, although it doesn't use much bandwidth to begin with, so it wouldn't really matter unless you had tons of computers.

For redundancy in case the first computer goes down, you could have two that connect out and the rest connect to both of them.  The first two are run normally, the rest are run like:

bitcoin -connect=&lt;IP1> -connect=&lt;IP2>

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=54.msg360#msg360>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/59/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Setting up multiple bitcoin machines behind NAT", BitcoinTalk, February 16, 2010. <https://bitcointalk.org/index.php?topic=54.msg360#msg360>
- **引用译文**：中本聪：《回复：在 NAT 后面架设多台比特币机器》，BitcoinTalk 论坛，2010 年 2 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/059-re-setting-up-multiple-bitcoin-machines-behind.md>

---

[← 上一帖](058-re-proof-of-work-difficulty-increasing.md) · [返回帖文索引](README.md) · [下一帖 →](060-re-proof-of-work-difficulty-increasing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
