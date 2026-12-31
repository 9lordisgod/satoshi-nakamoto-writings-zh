# 回复：在 NAT 后面架设多台比特币机器

> **原文标题**：Re: Setting up multiple bitcoin machines behind NAT  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-16 23:56 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=54.msg1135#msg1135> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/103/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/29/#4> |
| 主题帖 | 在 NAT 后面架设多台比特币机器（topic 54）· [本项目中该主题帖的首帖](../2010-02/059-re-setting-up-multiple-bitcoin-machines-behind.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=54.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/29/) |

---

## 译文

目前，它总是假定入站端口是 8333，所以即使你是从另一个端口号转发过来的，它也会让其他 bitcoin 节点去连接 router:8333。

我不急于修这个问题，因为我想不出有一个以上入站连接端口能带来什么好处。只要你提供了一个入站端口，就已经为帮助网络尽了自己的一份力。同一个人开两个入站端口，对冗余并没有帮助。

如果你有很多台电脑，那么更有意义的做法是在大多数机器上用 -connect 开关连接到本地。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

At the moment, it always assumes the incoming port is 8333, so it would tell other bitcoin nodes to connect to router:8333 even if you're redirecting from another port number.

I'm not in a big hurry to fix this because I can't think of any benefit to having more than one incoming connection port.  If you're providing one incoming port, then you've done your bit to help the network.  Having two incoming ports to the same person doesn't help redundancy.

If you have many computers, then using the -connect switch on most of them to connect locally makes more sense.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=54.msg1135#msg1135>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/103/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Setting up multiple bitcoin machines behind NAT", BitcoinTalk, May 16, 2010. <https://bitcointalk.org/index.php?topic=54.msg1135#msg1135>
- **引用译文**：中本聪：《回复：在 NAT 后面架设多台比特币机器》，BitcoinTalk 论坛，2010 年 5 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/103-re-setting-up-multiple-bitcoin-machines-behind.md>

---

[← 上一帖](102-re-removing-bitcoin-addresses.md) · [返回帖文索引](README.md) · [下一帖 →](104-re-is-there-a-way-to-automate-bitcoin-payments.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
