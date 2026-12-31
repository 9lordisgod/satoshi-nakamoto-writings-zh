# 回复：Bitcoin 0.3.2 发布

> **原文标题**：Re: Bitcoin 0.3.2 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-17 22:54 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=437.msg3825#msg3825> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/235/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/118/#3> |
| 主题帖 | Bitcoin 0.3.2 发布（topic 437）· [本项目中该主题帖的首帖](232-bitcoin-0-3-2-released.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=437.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/118/) |

---

## 译文

**[引用 llama 的发言（July 17, 2010, 09:56:25 PM）](https://bitcointalk.org/index.php?topic=437.msg3810#msg3810)**

> 不过，重要的是别把锁一路上到最新的那个区块。否则，攻击者可能恰好在你要上锁之前生成一个（或几个）假区块，那样他的攻击会比没有区块锁时容易得多。

我往回退了大约 200 个区块。区块链是一条干净的直线，没有任何分支，而且被锁的那个区块只有一个已知的版本。

**[引用 llama 的发言（July 17, 2010, 09:56:25 PM）](https://bitcointalk.org/index.php?topic=437.msg3810#msg3810)**

> 另外，我猜区块锁意味着这些区块也会预先打包，随客户端一起发布。是这样吗？

抱歉，还不是，不过我确实想让初始区块下载（initial block download）变得更快。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: llama on July 17, 2010, 09:56:25 PM](https://bitcointalk.org/index.php?topic=437.msg3810#msg3810)**

> However, it's important that you don't lock all the way up the very latest block.  Otherwise, the attacker could generate a fake block (or a few) right before you happen to lock it, and then his attack would be far easier than it would have been without the block lock.

I went about 200 blocks back.  The block chain was a clean straight line without branches, and there was only one known version of the locked block.

**[Quote from: llama on July 17, 2010, 09:56:25 PM](https://bitcointalk.org/index.php?topic=437.msg3810#msg3810)**

> Also, I'm assuming that the block lock means that the blocks will also come prepackaged with the client.  Is this so?

Sorry, not yet, but I do want to make the initial block download faster.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=437.msg3825#msg3825>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/235/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin 0.3.2 released", BitcoinTalk, July 17, 2010. <https://bitcointalk.org/index.php?topic=437.msg3825#msg3825>
- **引用译文**：中本聪：《回复：Bitcoin 0.3.2 发布》，BitcoinTalk 论坛，2010 年 7 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/235-re-bitcoin-0-3-2-released.md>

---

[← 上一帖](234-re-assertion-failure-ubuntu-lucid.md) · [返回帖文索引](README.md) · [下一帖 →](236-re-source-code-documentation.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
