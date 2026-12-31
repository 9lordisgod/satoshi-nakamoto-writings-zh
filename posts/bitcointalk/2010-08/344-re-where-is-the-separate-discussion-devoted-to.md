# 回复：专门讨论 Bitcoin 可能存在的弱点的帖子在哪里？

> **原文标题**：Re: Where is the separate discussion devoted to possible Bitcoin weaknesses.  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-11 22:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=788.msg8804#msg8804> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/344/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/177/#7> |
| 主题帖 | 专门讨论 Bitcoin 可能存在的弱点的帖子在哪里？（topic 788）· [本项目中该主题帖的首帖](344-re-where-is-the-separate-discussion-devoted-to.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=788.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/177/) |

---

## 译文

这不一定非得是这么剧烈的破坏性变更。新节点可以在很长一段时间内继续接受旧交易，直到大多数节点都已升级之后，再开始拒绝不带工作量证明（PoW）的交易。或者，它们也可以始终接受旧交易，但每个时间段内只接受有限的数量。

我反复考虑过在交易上加 PoW，但通常想来想去，还是觉得 0.01 的交易费本质上与之类似，而且更好。0.01 基本上就是一份工作量证明，只是没有白白浪费掉。不过，如果问题在于要验证海量交易，那么 PoW 可以更快地完成校验。

一个更通用的、能起到部分兜底作用的方案，是实现这样一种思路：检测收到的区块数量是否出现了不太可能出现的骤降。这样一来，攻击者仍需掌握网络算力的相当大一部分，才能从 DoS 攻击中获益。

**[引用 gavinandresen 的发言（August 11, 2010, 04:10:56 PM）](https://bitcointalk.org/index.php?topic=788.msg8761#msg8761)**

> Bitcoin 的 p2p 网络容易受到各种类型的拒绝服务攻击。
>
> 好了，我说出来了。

+1

在当前这个阶段做任何演示性的测试，只会证明我们已经知道的东西，还会把开发时间从加固系统挪去搞救火式的应急运维。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It doesn't have to be such a breaking change.  New nodes could accept old transactions for a long time until most nodes have already upgraded before starting to refuse transactions without PoW.  Or, they could always accept old transactions, but only a limited number per time period.

I've thought about PoW on transactions many times, but usually I end up thinking a 0.01 transaction fee is essentially similar and better.  0.01 is basically a proof of work, but not wasted.  But if the problem is validating loads of transactions, then PoW could be checked faster.

A more general umbrella partial solution would be to implement the idea where an unlikely dropoff in blocks received is detected.  Then an attacker would still need a substantial portion of the network's power to benefit from a DoS attack.

**[Quote from: gavinandresen on August 11, 2010, 04:10:56 PM](https://bitcointalk.org/index.php?topic=788.msg8761#msg8761)**

> Bitcoin's p2p network is subject to various kinds of denial of service attacks.
>
> There, I said it.

+1

Any demonstration tests at this point would only show what we already know, and divert dev time from strengthening the system to operational fire fighting.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=788.msg8804#msg8804>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/344/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Where is the separate discussion devoted to possible Bitcoin weaknesses.", BitcoinTalk, August 11, 2010. <https://bitcointalk.org/index.php?topic=788.msg8804#msg8804>
- **引用译文**：中本聪：《回复：专门讨论 Bitcoin 可能存在的弱点的帖子在哪里？》，BitcoinTalk 论坛，2010 年 8 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/344-re-where-is-the-separate-discussion-devoted-to.md>

---

[← 上一帖](343-re-lost-large-number-of-bitcoins.md) · [返回帖文索引](README.md) · [下一帖 →](345-re-flood-attack-0-00000001-bc.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
