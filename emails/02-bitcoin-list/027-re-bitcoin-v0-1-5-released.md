# 回复：[bitcoin-list] Bitcoin v0.1.5 发布

> **原文标题**：Re: [bitcoin-list] Bitcoin v0.1.5 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：bitcoin-list 邮件列表  
> **发表时间**：2009-03-04 16:59 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://sourceforge.net/p/bitcoin/mailman/message/21740046/> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/27/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/9/#21740046> |
| 回复对象 | Hal Finney，2009-02-27 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/9/#21697543)） |

---

## 译文

Hal Finney 写道：

> 听起来不错。我还希望能在多台机器上运行多个币 / 区块生成器，而且全部位于同一个 NAT 地址之后。这个我还没试过，所以不知道目前的软件是否支持。

目前的版本就能正常工作。它们各自通过互联网向外连接，而入站连接只会到达 8333 端口所路由到的那台主机。

作为一个优化，我会加一个开关“-connect=1.2.3.4”，让它只连接到特定地址。你可以让额外的节点都连接到你的主节点，只有主节点连接互联网。目前这其实无关紧要，因为网络要变得非常庞大之后，带宽才会算得上是个问题。

> 顺便说一下，我不记得我们是否讨论过这个，但前几天有些人提到了安全时间戳——你希望能够证明某个文档在过去某个时刻就已经存在。在我看来，bitcoin 的区块堆栈用来做这件事再合适不过了。

确实，Bitcoin 就是一台针对交易的分布式安全时间戳服务器（distributed secure timestamp server）。只需几行代码，就能创建一笔交易，在其中额外包含一个哈希，指向任何需要加时间戳的东西。我应该加一个命令，用这种方式给文件加时间戳。

> > > 之后我想添加一些接口，让任何服务器端语言都能非常容易地把它集成进网站。

> 对，我还希望看到更多的库接口（library interface），能从编程语言或脚本语言中调用，在客户端一侧也同样如此。

正是如此。

Satoshi Nakamoto

http://www.bitcoin.org

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Hal Finney wrote:

> That sounds good. I'd also like to be able to run multiple coin/block generators on multiple machines, all behind a single NAT address. I haven't tried this yet so I don't know if it works on the current software.

The current version will work fine.  They'll each connect over the Internet, while incoming connections only come to the host that port 8333 is routed to.

As an optimisation, I'll make a switch "-connect=1.2.3.4" to make it only connect to a specific address.  You could make your extra nodes connect to your primary, and only the primary connects over the Internet.  It doesn't really matter for now, since the network would have to get huge before the bandwidth is anything more than trivial.

> BTW I don't remember if we talked about this, but the other day some people were mentioning secure timestamping. You want to be able to prove that a certain document existed at a certain time in the past. Seems to me that bitcoin's stack of blocks would be perfect for this.

Indeed, Bitcoin is a distributed secure timestamp server for transactions.  A few lines of code could create a transaction with an extra hash in it of anything that needs to be timestamped. I should add a command to timestamp a file that way.

> > > Later I want to add interfaces to make it really easy to integrate into websites from any server side language.
>
> Right, and I'd like to see more of a library interface that could be called from programming or scripting languages, on the client side as well.

Exactly.

Satoshi Nakamoto

http://www.bitcoin.org

</details>

---

## 来源与引用

- **原始出处**：<https://sourceforge.net/p/bitcoin/mailman/message/21740046/>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/27/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: [bitcoin-list] Bitcoin v0.1.5 released", bitcoin-list, March 4, 2009. <https://sourceforge.net/p/bitcoin/mailman/message/21740046/>
- **引用译文**：中本聪：《回复：[bitcoin-list] Bitcoin v0.1.5 发布》，bitcoin-list 邮件列表，2009 年 3 月 4 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/02-bitcoin-list/027-re-bitcoin-v0-1-5-released.md>

---

[← 上一封](026-re-bitcoin-v0-1-5-released.md) · [返回邮件索引](README.md) · [下一封 →](028-re-does-bitcoin-crash-in-windows.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
