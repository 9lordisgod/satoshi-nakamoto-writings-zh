# 回复：0.00000001 BC 的泛洪攻击

> **原文标题**：Re: Flood attack 0.00000001 BC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-05 16:39 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=287.msg7696#msg7696> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/320/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/#46> |
| 主题帖 | 0.00000001 BC 的泛洪攻击（topic 287）· [本项目中该主题帖的首帖](317-re-flood-attack-0-00000001-bc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=287.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/) |

---

## 译文

**[引用 bytemaster 的发言（August 05, 2010, 03:39:19 PM）](https://bitcointalk.org/index.php?topic=287.msg7684#msg7684)**

> 解决这个问题的唯一办法是让交易的广播变得“不免费”。也就是说，如果你想让我把这笔交易包含进来，就得付我钱。最终（无意双关）的结果是：每个客户端不仅需要付钱给那个把交易打包进区块的人，还得付钱给它发送交易的每一个其他客户端。这样一来，经济规律就会发挥作用，谁也无法在交易广播系统上白搭便车。

我不知道该怎么实现这个。给区块创建者的交易费（transaction fee）采用了一个特殊的技巧，能在不增加任何额外大小的情况下包含交易费。如果每笔交易费本身也是一笔交易，那这笔交易费交易自己的交易费又怎么办？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: bytemaster on August 05, 2010, 03:39:19 PM](https://bitcointalk.org/index.php?topic=287.msg7684#msg7684)**

> The only solution to this problem is to make broadcasting of a transaction "non free".  Namely, if you want me to include it you have to pay me.  The net (no pun intended) result is that each client would need to pay other clients to whom they even send their transaction, not just the individual who gets it in a block.   In this way the laws of economics take over and no one gets a free ride on the transaction broadcast system.

I don't know a way to implement that.  The transaction fee to the block creator uses a special trick to include the transaction fee without any additional size.  If there was a transaction for each transaction fee, then what about the transactions fees for the transaction fee's transaction?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=287.msg7696#msg7696>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/320/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Flood attack 0.00000001 BC", BitcoinTalk, August 5, 2010. <https://bitcointalk.org/index.php?topic=287.msg7696#msg7696>
- **引用译文**：中本聪：《回复：0.00000001 BC 的泛洪攻击》，BitcoinTalk 论坛，2010 年 8 月 5 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/320-re-flood-attack-0-00000001-bc.md>

---

[← 上一帖](319-re-flood-attack-0-00000001-bc.md) · [返回帖文索引](README.md) · [下一帖 →](321-re-who-s-the-spanish-jerk-draining-the-faucet.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
