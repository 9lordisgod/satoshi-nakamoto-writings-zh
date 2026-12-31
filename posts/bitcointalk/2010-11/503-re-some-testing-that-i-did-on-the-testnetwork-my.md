# 回复：我在 testnet 上做的一些测试与发现

> **原文标题**：Re: Some testing that I did on the testnetwork, my findings.  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-14 16:53 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1668.msg21959#msg21959> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/503/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/240/#11> |
| 主题帖 | 我在 testnet 上做的一些测试与发现（topic 1668）· [本项目中该主题帖的首帖](501-re-some-testing-that-i-did-on-the-testnetwork-my.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1668.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/240/) |

---

## 译文

**[引用 ByteCoin 的发言（November 13, 2010, 11:55:11 PM）](https://bitcointalk.org/index.php?topic=1668.msg21899#msg21899)**

> 当然，如果网络没有被泛洪，而你也不怎么在意当前这笔交易被耽搁，那么优先使用你的 0 确认交易可能是值得的，这样你可以把高优先级的币“省”下来，留到网络**真的**被泛洪的时候再用。

你还是应该保有一定的优先级，以防下一个区块到来之前就来了一场泛洪。

只要所有依赖都有至少 1 个确认，即使交易起初的优先级不够，依赖也会随时间老化，直到优先级够为止。

**引用**

> 按我上面的帖子所说，把 1000 枚左右近期周转过的 BTC 塞进交易里来抬高优先级——这种钻系统空子的手法当然依然管用！

又或者控制你在每笔交易上花费多少优先级。软件得知道你未来的计划，才能决定是现在就把优先级花掉，还是省下来留待以后。不过我觉得我们不需要细到那个地步。正常用户与泛洪者之间的差别已经足够大。

优先级不必包办一切。一旦你知道出现了泛洪，可以加上 -paytxfee=0.01。希望有了优先级机制，你在此之前的交易最坏也只是慢一些，而不是卡住。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: ByteCoin on November 13, 2010, 11:55:11 PM](https://bitcointalk.org/index.php?topic=1668.msg21899#msg21899)**

> Of course, if the network is not being flooded and you're not overly concerned about the current transaction getting held up then it's probably worth preferring to use your 0 conf transactions so that you can "save" the higher priority coins for when the network **is** being flooded.

You should use at least some priority in case a flood comes along before the next block.

As long as all dependencies have at least 1 conf, if the transaction doesn't have enough priority at first, the dependencies will age until it does.

**Quote**

> Gaming the system  by including 1000 or so recently turned over BTC to bump the priority as described in my post above still works of course!

Or managing how much priority you spend on a transaction.  The software would have to know your future plans to know whether to spend your priority now or save it for later.  I don't think we'll need to get into that much detail though.  There's a wide enough difference between normal users and flooders.

Priority doesn't have to do everything.  Once you know there's a flood, you can add -paytxfee=0.01.  Hopefully with priority, your transactions before that should be at worst slow, not stuck.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1668.msg21959#msg21959>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/503/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Some testing that I did on the testnetwork, my findings.", BitcoinTalk, November 14, 2010. <https://bitcointalk.org/index.php?topic=1668.msg21959#msg21959>
- **引用译文**：中本聪：《回复：我在 testnet 上做的一些测试与发现》，BitcoinTalk 论坛，2010 年 11 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/503-re-some-testing-that-i-did-on-the-testnetwork-my.md>

---

[← 上一帖](502-version-0-3-15.md) · [返回帖文索引](README.md) · [下一帖 →](504-re-need-op-blocknumber-to-allow-time-limited.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
