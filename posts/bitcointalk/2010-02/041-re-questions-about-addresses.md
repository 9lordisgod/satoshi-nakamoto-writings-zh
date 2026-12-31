# 回复：关于地址的几个问题

> **原文标题**：Re: Questions about Addresses  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-04 00:07 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=34.msg222#msg222> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/41/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/20/#10> |
| 主题帖 | 关于地址的几个问题（topic 34）· [本项目中该主题帖的首帖](041-re-questions-about-addresses.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=34.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/20/) |

---

## 译文

端口转发是把一个端口转发给一台电脑。它告诉路由器：发往这个端口的连接由哪台电脑处理。所以接收方就是那台电脑。

如果你没有设置端口转发，进来的连接就不会落到任何一台电脑上，向那个 IP 发送时也只会提示无法连接到接收方，什么都发不出去。按 IP 发送时，你仍然是发送到一个比特币地址，只不过你的计算机会连接到那个 IP，从对方那里获取一个新的比特币地址，把交易直接交给对方，并确认交易已被接收且被接受。

应该有人把自己的固定 IP 贴出来，让大家可以试试按 IP 发送，同时也给那位用户送上白送的钱。

比特币地址里有一个 32 位的校验和，所以你不会一不小心输入一个无效的地址。

如果是 4）你发送给了一个已经弃用或丢失了 wallet.dat 的接收方，那么这笔钱就丢了。这里还能引出一个微妙之处：既然这样一来流通中的货币总量变少了，每个人剩下的钱价值都会略微提高，也就是所谓的“自然通缩”（natural deflation）。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Port forwarding forwards a port to one computer.  It tells the router which computer handles connections to that port.  So that's the computer receiving.

If you didn't set up port forwarding, then incoming connections won't go to any computer, and attempts to send to that IP would just say it couldn't connect to the recipient and nothing is sent.  When sending by IP, you still send to a bitcoin address, but your computer connects to that IP, gets a new bitcoin address from it, gives the transaction directly to the them and confirms that it was received and accepted.

Someone should post their static IP so people can try out sending by IP and also give that user free money.

There's a 32-bit checksum in bitcoin addresses so you can't accidentally type an invalid address.

If 4) you send to a recipient who has abandoned or lost their wallet.dat, then the money is lost.  A subtle point can be made that since there is then less total money in circulation, everyone's remaining money is worth slightly more, aka "natural deflation".

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=34.msg222#msg222>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/41/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Questions about Addresses", BitcoinTalk, February 4, 2010. <https://bitcointalk.org/index.php?topic=34.msg222#msg222>
- **引用译文**：中本聪：《回复：关于地址的几个问题》，BitcoinTalk 论坛，2010 年 2 月 4 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/041-re-questions-about-addresses.md>

---

[← 上一帖](040-re-win32-cpu-cycles-vs-live-protection-engines.md) · [返回帖文索引](README.md) · [下一帖 →](042-re-tor-and-i2p.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
