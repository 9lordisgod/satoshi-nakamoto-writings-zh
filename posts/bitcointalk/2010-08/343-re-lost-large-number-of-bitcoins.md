# 回复：丢失大量比特币

> **原文标题**：Re: Lost large number of bitcoins  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-11 21:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=782.msg8803#msg8803> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/343/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/175/#25> |
| 主题帖 | 丢失大量比特币（topic 782）· [本项目中该主题帖的首帖](343-re-lost-large-number-of-bitcoins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=782.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/175/) |

---

## 译文

**[引用 sirius-m 的发言（August 11, 2010, 02:01:53 AM）](https://bitcointalk.org/index.php?topic=782.msg8657#msg8657)**

> 我在 FAQ 里加上了每笔交易之后都要备份的警告。顺便问一下，备份之前有必要先停掉客户端吗？那样有点不方便。自动备份确实会很有用。

如果备份之前的几秒内（比如 5 秒）你没有进行任何操作、也没有收到付款，那么不停客户端直接备份也没问题。

**[引用 gridecon 的发言（August 11, 2010, 08:46:08 PM）](https://bitcointalk.org/index.php?topic=782.msg8795#msg8795)**

> 等等，我又被搞糊涂了。我原以为让人意外的关键在于：Bitcoin 被程序设定成每一笔交易都“清空你的钱包”。

不是的，通常每笔交易并不会清空你的钱包。它会选用能找到的、加起来最接近金额的最小币集合。不幸的是，这一次他的钱包里只有一张 9000 BTC 的“钞票”，只好把它破开，拿出 1 BTC，剩下 8999 BTC 作为找零。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: sirius-m on August 11, 2010, 02:01:53 AM](https://bitcointalk.org/index.php?topic=782.msg8657#msg8657)**

> I added to the FAQ the warning to back up after each transaction. Is it necessary btw to stop the client before making a backup? That's a bit inconvenient. Automatic backups would be useful indeed.

You can get away with backing up without stopping the client if you don't do anything or receive a payment within a few seconds before the backup.  (like 5 seconds)

**[Quote from: gridecon on August 11, 2010, 08:46:08 PM](https://bitcointalk.org/index.php?topic=782.msg8795#msg8795)**

> Wait, I'm confused again. I thought the essence of the surprise was that Bitcoin is programmed to "empty your wallet" for EACH transaction.

No, it doesn't usually empty your wallet with each transaction.  It uses the smallest set of coins it can find to add up to near the amount.  In this case, unfortunately, his wallet had a single 9000 BTC bill in it, and it had to break it to get 1 BTC and 8999 BTC change.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=782.msg8803#msg8803>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/343/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Lost large number of bitcoins", BitcoinTalk, August 11, 2010. <https://bitcointalk.org/index.php?topic=782.msg8803#msg8803>
- **引用译文**：中本聪：《回复：丢失大量比特币》，BitcoinTalk 论坛，2010 年 8 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/343-re-lost-large-number-of-bitcoins.md>

---

[← 上一帖](342-re-not-a-suggestion.md) · [返回帖文索引](README.md) · [下一帖 →](344-re-where-is-the-separate-discussion-devoted-to.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
