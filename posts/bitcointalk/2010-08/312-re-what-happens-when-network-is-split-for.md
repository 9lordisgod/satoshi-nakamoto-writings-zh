# 回复：网络长时间分割后再重连会发生什么？

> **原文标题**：Re: What happens when network is split for prolonged time and reconnected?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-03 22:45 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=661.msg7356#msg7356> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/312/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/157/#39> |
| 主题帖 | 网络长时间分割后再重连会发生什么？（topic 661）· [本项目中该主题帖的首帖](312-re-what-happens-when-network-is-split-for.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=661.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/157/) |

---

## 译文

creighto：我同意这个想法。几个小时之后，客户端应该就有可能察觉到，区块的流量是否下降到了单凭偶然不太可能出现的程度。它能察觉出自己是不是已经听不见世界的嗡鸣了。

**[引用 knightmb 的发言（August 03, 2010, 07:02:13 PM）](https://bitcointalk.org/index.php?topic=661.msg7303#msg7303)**

> **[引用 gavinandresen 的发言（August 03, 2010, 06:38:44 PM）](https://bitcointalk.org/index.php?topic=661.msg7293#msg7293)**
>
> > 或者，如果分割持续得足够久（超过 100 个区块），涉及较短链上生成的比特币的交易，在合并时会失效。
>
> 有意思。也就是说，除了一些双重支付的问题之外，只要区块链的分离不超过 100 个区块左右（或 16 个小时以上），

实际上，分割很可能非常不对称。很难把世界正好对半分开。更可能的情况是一个国家对世界其他地方，比方说 1:10 的分割。那样的话，少数分支要生成 100 个区块就得花上 10 倍的时间，也就是大约 7 天。而且客户端会极其容易地意识到，它听到的区块少得离谱，肯定有什么地方不对劲。

**[引用 knightmb 的发言（August 03, 2010, 07:02:13 PM）](https://bitcointalk.org/index.php?topic=661.msg7303#msg7303)**

> 分割延迟有没有硬编码的上限？意思是：如果我有一个从公共网络分割出去的小网络，在上面花了些币，几天之后回来，让它跟公共网络重新同步（如果在那边生成过币，则另当别论），交易应该都没问题吧？

没有时间限制。只要你没有花费在少数分支里生成的币，也没有花费你收到的别人的双重支付交易，你的交易可以在之后的任何时候进入另一条链。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

creighto: I agree with that idea.  After a few hours, it should be possible for the client to notice if the flow of blocks has dropped off by more than would be likely just by chance.  It could tell if it's not hearing the hum of the world anymore.

**[Quote from: knightmb on August 03, 2010, 07:02:13 PM](https://bitcointalk.org/index.php?topic=661.msg7303#msg7303)**

> **[Quote from: gavinandresen on August 03, 2010, 06:38:44 PM](https://bitcointalk.org/index.php?topic=661.msg7293#msg7293)**
>
> > Or if the split lasted long enough (more than 100 blocks), transactions that involve generated coins on the shorter chain would be invalid at the merge.
>
> Interesting info, so other than some double-spending issues, as long as the block chain isn't separated for more than 100 or so blocks (or 16+ hours),

In practice, splits are likely to be very asymmetrical.  It would be hard to split the world down the middle.  More likely it would be a single country vs the rest of the world, lets say a 1:10 split.  In that case, it would take the minority fork 10 times as long to generate 100 blocks, so about 7 days.  Also it would be super easy for the client to realize it's hearing way too few blocks and something must be wrong.

**[Quote from: knightmb on August 03, 2010, 07:02:13 PM](https://bitcointalk.org/index.php?topic=661.msg7303#msg7303)**

> If there a hard coded limit on split delay? Meaning if I had a small network split from the public network, spent some coin around, came back a few days later and got them sync up to the public network (other than coin generation if it happened) transactions should be fine?

There's no time limit.  Assuming you weren't spending coins generated in the minority fork, or spending someone's double-spends you received, your transactions can get into the other chain at any time later.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=661.msg7356#msg7356>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/312/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: What happens when network is split for prolonged time and reconnected?", BitcoinTalk, August 3, 2010. <https://bitcointalk.org/index.php?topic=661.msg7356#msg7356>
- **引用译文**：中本聪：《回复：网络长时间分割后再重连会发生什么？》，BitcoinTalk 论坛，2010 年 8 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/312-re-what-happens-when-network-is-split-for.md>

---

[← 上一帖](311-re-content-length-header-and-500-was-re.md) · [返回帖文索引](README.md) · [下一帖 →](313-please-upgrade-to-0-3-8.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
