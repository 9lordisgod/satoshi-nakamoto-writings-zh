# 回复：正在进行的交易 / 垃圾信息泛洪攻击

> **原文标题**：Re: Transaction / spam flood attack currently under way  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-19 23:50 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1850.msg22952#msg22952> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/505/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/245/#13> |
| 主题帖 | 正在进行的交易 / 垃圾信息泛洪攻击（topic 1850）· [本项目中该主题帖的首帖](505-re-transaction-spam-flood-attack-currently-under.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1850.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/245/) |

---

## 译文

**[引用 creighto 的发言（November 19, 2010, 08:29:12 PM）](https://bitcointalk.org/index.php?topic=1850.msg22896#msg22896)**

> 也许除了最近实现的时长优先级规则之外，还应该为免交易费的交易加一条最低时长规则。换个说法，也许可以定一条生成规则：一笔免费交易必须埋深达到 3 个区块之后，才能再次免费转移。这仍然能让真实用户在必要时立即花掉新收到的资金，同时仍然允许真实用户为满足自身需要而重新调配资金，而无需付出额外成本。我认为这会显著遏制目前正在进行的这类垃圾交易攻击。

我做的正是类似的事。优先级就是你所说的这个概念的一个更形式化的版本。

**[引用 FreeMoney 的发言（November 19, 2010, 05:39:44 PM）](https://bitcointalk.org/index.php?topic=1842.msg22844#msg22844)**

> 就目前而言，3.15 有不少免费交易空间，而且这个空间优先分配给 [age]*[value]/[size] 最高的交易，对吗？把空闲空间中任意划出的一部分设为要求 [age]*[value]/[size] > C，这样合理吗？
>
> 也许可以把 C 设成这样：一笔标准的 1BTC 交易在下一个区块就能进入主免费区；一笔 0.1 的交易等上大约 10 个区块后也能进入；再让允许 [age]*[value]/[size] &lt; C 的区域每次放进来大约十来笔交易。

对，就像这样。而那个不要求优先级的区域是 3K，每个区块大约能进来十来笔交易。

我刚刚上传了 SVN rev 185，其中对免费交易加入了最低优先级要求。交易泛洪是由被一遍又一遍重复花费的币组成的，所以它们会反复依赖自己的 0 确认交易。0 确认交易的优先级为 0，所以这类免费交易只能一笔一笔地等待进入区块。

0.3.15 版本不会写入使用 0 确认依赖的交易，除非它只剩下这些可用，所以正常用户通常不会因此遇到问题。

我认为在不把默认手续费设为 0.01 的前提下，这是一个不错的折中。要求免费交易只能按一定的频率周转币，这个要求并不算高。如果你使用免费交易，你就是在接受慈善，那么用同一批币享受慈善的频率就必须有个限制。

我们一直都说，免费交易的处理速度可能会慢一些。你可以加上 -paytxfee=0.01，帮助确保你的交易快速通过。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: creighto on November 19, 2010, 08:29:12 PM](https://bitcointalk.org/index.php?topic=1850.msg22896#msg22896)**

> Perhaps in addition to the age priority rule recently implimented, there should be a minimum age rule without a transaction fee.  Said another way, perhaps a generation rule that says that a free transaction must be 3 blocks deep before it can be transfered again for free.  This will still allow real users to immediately spend new funds if they have to, while still permitting real users to reshuffle funds to suit their needs without an overhead cost.  I think that this would significantly inhibit the type of spamming attack that is currently underway.

I'm doing something like that.  Priority is a more formalised version of the concept you're describing.

**[Quote from: FreeMoney on November 19, 2010, 05:39:44 PM](https://bitcointalk.org/index.php?topic=1842.msg22844#msg22844)**

> As it stands now 3.15 has a lot of free transaction space and that space is given first to transactions with the highest [age]*[value]/[size] correct? Would it be reasonable to make some arbitrary portion of the free space require [age]*[value]/[size] > C ?
>
> Maybe set C so that a standard 1BTC transaction can get into the main free area on the next block. And a .1 can get in after waiting about 10 blocks. And make the area which allows [age]*[value]/[size] &lt; C to let in about a dozen transactions or so.

Yes, like this.  And the no-priority-requirement area is 3K, about a dozen transactions per block.

I just uploaded SVN rev 185 which has a minimal priority requirement for free transactions.  Transaction floods are made up of coins that are re-spent over and over, so they depend on their own 0 conf transactions repeatedly.  0 conf transactions have 0 priority, so free transactions like that will have to wait for one transaction to get into a block at a time.

Version 0.3.15 doesn't write transactions using 0 conf dependencies unless that's all it has left, so normal users shouldn't usually have a problem with this.

I think this is a good compromise short of making the default fee 0.01.  It's not so much to ask that free transactions can only be used to turn coins over so often.  If you're using free transactions, you're taking charity and there has to be some limit on how often you can use it with the same coins.

We've always said free transactions may be processed more slowly.  You can help ensure your transactions go through quickly by adding -paytxfee=0.01.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1850.msg22952#msg22952>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/505/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Transaction / spam flood attack currently under way", BitcoinTalk, November 19, 2010. <https://bitcointalk.org/index.php?topic=1850.msg22952#msg22952>
- **引用译文**：中本聪：《回复：正在进行的交易 / 垃圾信息泛洪攻击》，BitcoinTalk 论坛，2010 年 11 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/505-re-transaction-spam-flood-attack-currently-under.md>

---

[← 上一帖](504-re-need-op-blocknumber-to-allow-time-limited.md) · [返回帖文索引](README.md) · [下一帖 →](506-re-opencl-miner-for-the-masses.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
