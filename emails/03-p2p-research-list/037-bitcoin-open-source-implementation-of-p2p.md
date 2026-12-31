# [p2p-research] Bitcoin：P2P 货币的开源实现

> **原文标题**：[p2p-research] Bitcoin open source implementation of P2P currency  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：P2P 研究邮件列表（P2P Research List）  
> **发表时间**：2009-02-13 02:38 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001362.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/37/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/threads/17/#001362> |
| 回复对象 | Martien van Steenbergen，2009-02-12 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/p2p-research/threads/17/#001357)） |

---

## 译文

Martien van Steenbergen 写道：

> 还希望看到对这样一种模式的支持：不必供应和管理货币。这会让维护更容易、更廉价，并且让货币无论何时何地都充足够用。没有稀缺，没有过剩，任何时候数量都恰到好处，自我组织。

这是可以做到的。可以给它编程，让它遵循任何一套规则。

如果你想实现像 Marc 的设想以及这里讨论过的其他那种可编程的 P2P 社会货币，我把 Bitcoin 看作地基和第一步。首先你得让普通的、基础的 P2P 货币运转起来。一旦它确立起来并被证明可行，动态的智能货币就是轻而易举的下一步。

我很喜欢让虚拟的、不受地理限制的社区来试验新经济范式这个想法。

> 让我想起：

> * AardRock » Wizard Rabbit Treasurer

> <http://wiki.aardrock.com/Wizard_Rabbit_Treasurer>；以及

> * AardRock » Pekunio <http://wiki.aardrock.com/Pekunio>

确实，在把每笔交易的冗余副本喷洒给网络上若干对等节点这个概念上，它与 Pekunio 非常相似，但它的实现并不是像 Wizard Rabbit Treasurer 那样的声誉网络（reputation network）。事实上，Bitcoin 完全不使用声誉。它把网络只当成一大群人，不太在乎自己在和谁通信、是谁告诉它某个信息，只要其中至少有一个节点把正在全网广播的信息中继过来就行。它之所以不在乎，是因为没有任何办法能骗过它：你要么向它出示某件事的密码学证明（crypto proof），要么就被它无视。

> 你熟悉 Ripple 吗？

在信任系统当中，Ripple 的独特之处在于它把信任分散出去，而不是集中起来。

> bitcoin 也有协议规范说明书（protocol spec）可用吗（以便支持不同语言的绑定与实现；在规范上统一，在实现上竞争）。

最好还是参考 C++ 源代码。我计划实现一些接口，让任何语言都能用这个软件收发交易，这样服务器端代码就能轻松地把它用于基于 Web 的电子商务网站。

Satoshi

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Martien van Steenbergen wrote:

> Would love to also see support for not having to supply and managing  money. Would make it easier and cheaper to maintain and results in have sufficient money, always and everywhere. No scarcity, no abundance, exactly the right amount all times, self-organizing.

That's do-able.  It can be programmed to follow any set of rules.

I see Bitcoin as a foundation and first step if you want to implement programmable P2P social currencies like Marc's ideas and others discussed here.  First you need normal, basic P2P currency working. Once that is established and proven out, dynamic smart money is an easy next step.

I love the idea of virtual, non-geographic communities experimenting with new economic paradigms.

> Reminds me of:
>
> * AardRock » Wizard Rabbit Treasurer
>
> <http://wiki.aardrock.com/Wizard_Rabbit_Treasurer>; and
>
> * AardRock » Pekunio <http://wiki.aardrock.com/Pekunio>

Indeed, it is much like Pekunio in the concept of spraying redundant copies of every transaction to a number of peers on the network, but the implementation is not a reputation network like Wizard Rabbit Treasurer. In fact, Bitcoin does not use reputation at all.  It sees the network as just a big crowd and doesn't much care who it talks to or who tells it something, as long as at least one of them relays the information being broadcast around the network.  It doesn't care because there's no way to lie to it.  Either you tell it crypto proof of something, or it ignores you.

> Are you familiar with Ripple?

As trust systems go, Ripple is unique in spreading trust around rather than concentrating it.

> Is bitcoin also available as a protocol spec (facilitating differen language bindings and implementations; unite on specs, compete on implementation).

It would be best to refer to the C++ source code.  I plan to implement interfaces for using the software to send and receive transactions from any language, so server side code can easily use it for web based e-commerce sites.

Satoshi

</details>

---

## 来源与引用

- **原始出处**：<https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001362.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/p2p-research/37/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[p2p-research] Bitcoin open source implementation of P2P currency", P2P Research List, February 13, 2009. <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001362.html>
- **引用译文**：中本聪：《[p2p-research] Bitcoin：P2P 货币的开源实现》，P2P 研究邮件列表（P2P Research List），2009 年 2 月 13 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/03-p2p-research-list/037-bitcoin-open-source-implementation-of-p2p.md>

---

[← 上一封](036-bitcoin-open-source-implementation-of-p2p.md) · [返回邮件索引](README.md) · [下一封 →](038-bitcoin-open-source-implementation-of-p2p.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
