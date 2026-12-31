# 回复：总是要付交易费吗？

> **原文标题**：Re: Always pay transaction fee?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-23 16:08 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=994.msg13829#msg13829> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/457/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/213/#10> |
| 主题帖 | 总是要付交易费吗？（topic 994）· [本项目中该主题帖的首帖](439-re-always-pay-transaction-fee.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=994.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/213/) |

---

## 译文

**[引用 satoshi 的发言（September 08, 2010, 05:30:14 PM）](https://bitcointalk.org/index.php?topic=994.msg12237#msg12237)**

> 目前的阈值是每区块 200KB，约合每区块 1000 笔交易。我认为应该降到每区块 50KB。即便如此，也还是平均每区块交易数的 100 倍以上。

我已在 SVN rev 157 中实现了这个改动。

我之前把阈值定得这么高，是为了让非常大的交易也能不触发交易费。对由 50 BTC 生成币构成的交易来说，当时的阈值大约是 26,000 BTC。尽管那时生成容易 100 倍，在那个水平上真正碰到过交易费的人也寥寥无几。新阈值把发送生成币的值放到了大约 11,000 BTC。基本只有用生成的比特币时才会触及它。如果你的比特币是买来的，它们会以更大的交易为单位，离交易费上限远得很，除非你是分几百笔单独的交易买进来的。就算真的触及交易费水平，你也只需付一次，就能把自己的小额交易打包到一起。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: satoshi on September 08, 2010, 05:30:14 PM](https://bitcointalk.org/index.php?topic=994.msg12237#msg12237)**

> The current threshold is 200KB per block, or about 1000 transactions per block.  I think it should be lowered to 50KB per block.  That would still be more than 100 times the average transactions per block.

I implemented this change in SVN rev 157.

The reason I previously made it so high was to allow very large transactions without hitting the transaction fee.  The threshold was around 26,000 BTC for transactions made of 50 BTC generated coins.  Even though it was 100 times easier to generate back then, only a few people ever encountered the fee at that level.  The new threshold puts it at around 11,000 BTC for sending generated coins.  It would mostly only be reached with generated bitcoins.  If you bought your bitcoins, they'll be denominated in larger transactions and won't be anywhere near the fee limit, unless you bought them in several hundred separate transactions.  Even if you do reach the fee level, you only have to pay it once to bundle your little transactions together.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=994.msg13829#msg13829>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/457/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Always pay transaction fee?", BitcoinTalk, September 23, 2010. <https://bitcointalk.org/index.php?topic=994.msg13829#msg13829>
- **引用译文**：中本聪：《回复：总是要付交易费吗？》，BitcoinTalk 论坛，2010 年 9 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/457-re-always-pay-transaction-fee.md>

---

[← 上一帖](456-re-message-encryption-as-a-built-in-feature.md) · [返回帖文索引](README.md) · [下一帖 →](458-internal-version-number.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
