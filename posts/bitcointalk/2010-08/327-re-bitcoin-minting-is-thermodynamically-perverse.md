# 回复：Bitcoin 铸造在热力学上是反常的

> **原文标题**：Re: Bitcoin minting is thermodynamically perverse  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-07 17:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=721.msg8114#msg8114> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/327/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/167/#29> |
| 主题帖 | Bitcoin 铸造在热力学上是反常的（topic 721）· [本项目中该主题帖的首帖](327-re-bitcoin-minting-is-thermodynamically-perverse.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=721.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/167/) |

---

## 译文

这和黄金与金矿开采是同样的情况。金矿开采的边际成本往往保持在接近金价的位置。开采黄金是一种浪费，但这种浪费远小于让黄金作为一种随时可用的交换媒介所带来的效用。

我认为 Bitcoin 也会是同样的情况。Bitcoin 使之成为可能的那些交换所带来的效用，将远远超过所耗费的电力成本。因此，*没有* Bitcoin 才是净浪费。

**[引用 gridecon 的发言（August 06, 2010, 04:48:00 PM）](https://bitcointalk.org/index.php?topic=721.msg7889#msg7889)**

> 总的来说，我也不同意“生成比特币的巨大计算负担实际上是当前系统的必需”这种说法。据我理解，货币的创造从根本上是由“时间”来计量的——如果那才是根本的控制变量，为什么还需要每个人在那段给定的时间里“尽可能多地掷骰子”？币的所有权和交易的“证明链”并不依赖于生成币的方法。

每个节点对网络的影响力与其算力（CPU power）成正比。而要向网络展示你有多少算力，唯一的办法就是真的把它用起来。

如果还有别的什么东西是每个人拥有量有限、可以拿来算“一人一票”的，我想不出来。IP 地址……比起 CPU 要容易弄到一大堆得多。

我想，或许可以在*特定时刻*测量算力。比如，算力挑战平均每 10 分钟只运行 1 分钟。这样你仍然可以在给定时刻证明你的总算力，而不必一直运行。不过我不确定这该如何实现。当时不在场的节点没有办法知道，过去的某条链其实是在带 9 分钟间歇的占空周期（duty cycle）里生成的，而不是一个接一个连续生成的。

工作量证明（proof-of-work）有一个很好的性质：它能通过不受信任的中介来传递。我们不必担心通信的监管链（chain of custody）。由谁告诉你一条最长链并不重要，工作量证明本身就能说明问题。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's the same situation as gold and gold mining.  The marginal cost of gold mining tends to stay near the price of gold.  Gold mining is a waste, but that waste is far less than the utility of having gold available as a medium of exchange.

I think the case will be the same for Bitcoin.  The utility of the exchanges made possible by Bitcoin will far exceed the cost of electricity used.  Therefore, *not* having Bitcoin would be the net waste.

**[Quote from: gridecon on August 06, 2010, 04:48:00 PM](https://bitcointalk.org/index.php?topic=721.msg7889#msg7889)**

> As an overall point, I also do not agree with the idea that the very high computational burden of coin generation is in fact a necessity of the current system. As I understand it, currency creation is fundamentally metered by TIME - and if that is the fundamental controlling variable, what is the need for everyone to "roll as many dice as posible" within that given time period? The "chain of proof" for coin ownership and transactions doesn't depend on the method for spawning coins.

Each node's influence on the network is proportional to its CPU power.  The only way to show the network how much CPU power you have is to actually use it.

If there's something else each person has a finite amount of that we could count for one-person-one-vote, I can't think of it.  IP addresses... much easier to get lots of them than CPUs.

I suppose it might be possible to measure CPU power *at certain times*.  For instance, if the CPU power challenge was only run for an average of 1 minute every 10 minutes.  You could still prove your total power at given times without running it all the time.  I'm not sure how that could be implemented though.  There's no way for a node that wasn't present at the time to know that a past chain was actually generated in a duty cycle with 9 minute breaks, not back to back.

Proof-of-work has the nice property that it can be relayed through untrusted middlemen.  We don't have to worry about a chain of custody of communication.  It doesn't matter who tells you a longest chain, the proof-of-work speaks for itself.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=721.msg8114#msg8114>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/327/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin minting is thermodynamically perverse", BitcoinTalk, August 7, 2010. <https://bitcointalk.org/index.php?topic=721.msg8114#msg8114>
- **引用译文**：中本聪：《回复：Bitcoin 铸造在热力学上是反常的》，BitcoinTalk 论坛，2010 年 8 月 7 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/327-re-bitcoin-minting-is-thermodynamically-perverse.md>

---

[← 上一帖](326-re-latency-and-locality.md) · [返回帖文索引](README.md) · [下一帖 →](328-re-a-proposal-for-a-semi-automated-escrow.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
