# 回复：0.00000001 BC 的泛洪攻击

> **原文标题**：Re: Flood attack 0.00000001 BC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-05 17:49 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=287.msg7710#msg7710> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/324/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/#49> |
| 主题帖 | 0.00000001 BC 的泛洪攻击（topic 287）· [本项目中该主题帖的首帖](317-re-flood-attack-0-00000001-bc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=287.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/) |

---

## 译文

**[引用 bytemaster 的发言（August 05, 2010, 04:46:52 PM）](https://bitcointalk.org/index.php?topic=287.msg7699#msg7699)**

> 现在交易费（transaction fee）的地址是留“空”的，由区块生成者来填写。
>
> 而按你说的，要把它填成你请求其构建区块的那个人的地址。

如果你只打算让一个人去构建区块，那可能要花上好几天。哦，你是说要给每个节点发送一个不同的变体，把交易费写成付给那个节点的？

现在的机制是：谁把这个区块构建出来，交易费就归谁。

如果真有需要，我们可以为交易广播搞一套类似 BitTorrent 的“以牙还牙”机制：把付费交易中继给我，不然我也不给你中继。不过这多半不会成为真正的问题。只要有一个节点照常中继，就能抵消另外 7 个因贪婪而拒绝中继的节点。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: bytemaster on August 05, 2010, 04:46:52 PM](https://bitcointalk.org/index.php?topic=287.msg7699#msg7699)**

> Right now the transaction fee address is left "blank" and the block generator fills it out.
>
> Now you would fill it in with the address of the person you are asking to build the block.

If you're only going to have one person work on building the block, that could take days.  Oh, do you mean send a different variation to each node with the tx fee written to them?

The way it is now, it's whoever builds this gets it.

If we needed to, we could have a BitTorrent-esque tit-for-tat for transaction broadcast.  Relay paying transactions to me, or I won't relay them to you.  It probably won't be an actual problem though.  It only takes one node relaying like it should to cancel out 7 others greedily not relaying.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=287.msg7710#msg7710>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/324/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Flood attack 0.00000001 BC", BitcoinTalk, August 5, 2010. <https://bitcointalk.org/index.php?topic=287.msg7710#msg7710>
- **引用译文**：中本聪：《回复：0.00000001 BC 的泛洪攻击》，BitcoinTalk 论坛，2010 年 8 月 5 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/324-re-flood-attack-0-00000001-bc.md>

---

[← 上一帖](323-re-transaction-overload-solution.md) · [返回帖文索引](README.md) · [下一帖 →](325-re-a-proposal-for-a-semi-automated-escrow.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
