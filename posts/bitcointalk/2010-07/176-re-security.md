# 回复：安全性

> **原文标题**：Re: Security  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-10 12:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=240.msg2132#msg2132> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/176/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/81/#4> |
| 主题帖 | 安全性（topic 240）· [本项目中该主题帖的首帖](176-re-security.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=240.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/81/) |

---

## 译文

我会开始想想该怎么实现这个。

就目前而言，你可以勉强用 -connect 来做到。你可以用 -connect 让它连接你局域网内的本地计算机，比如 -connect=192.168.0.100。如果你在空白状态下启动它、不让它连接主网络，难度就还停留在最初的低难度上。不过如果你做了端口转发，外部节点仍可能主动从外面连到你这里。

用 -connect 时它仍然会连 IRC。你是不是觉得，既然已经用 -connect 告诉它只连接特定节点，它就不该再上 IRC？-connect 的主要使用场景是你有一个服务器机群：两台连接到网络，其余的都连接到这两台。在这种情况下，你不会希望那些 -connect 的计算机去上 IRC。

void ThreadIRCSeed(void* parg)

{

if (mapArgs.count("-connect"))

return;

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I'll start thinking about how to do this.

At the moment, you can kind of use -connect.  You can use -connect to make it connect to local computers on your LAN, like -connect=192.168.0.100.  If you start it out blank and don't let it connect to the main network, the difficulty is still at the original low difficulty.  If you've port-forwarded though, then outside nodes might still connect inward to you.

With -connect it still uses IRC, do you think it shouldn't get on IRC when you're telling it to only connect to specific nodes with -connect?  The main scenario for -connect is where you have a server farm, with two connected to the network and the rest connected to the first two.  In that case, you wouldn't want the -connect computers on IRC.

void ThreadIRCSeed(void* parg)

{

if (mapArgs.count("-connect"))

return;

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=240.msg2132#msg2132>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/176/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Security", BitcoinTalk, July 10, 2010. <https://bitcointalk.org/index.php?topic=240.msg2132#msg2132>
- **引用译文**：中本聪：《回复：安全性》，BitcoinTalk 论坛，2010 年 7 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/176-re-security.md>

---

[← 上一帖](175-re-bitcoin-0-3-win64-broken-access-to-appdata-if.md) · [返回帖文索引](README.md) · [下一帖 →](177-re-major-meltdown.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
