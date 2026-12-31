# 回复：发送比特币时 Bitcoin 崩溃

> **原文标题**：Re: Bitcoin crash when sending coins  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-01-28 23:08 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=27.msg170#msg170> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/35/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/16/#4> |
| 主题帖 | 发送比特币时 Bitcoin 崩溃（topic 27）· [本项目中该主题帖的首帖](032-re-bitcoin-crash-when-sending-coins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=27.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/16/) |

---

## 译文

重新同步（resync）这个思路是：遍历你的钱包，把它与区块索引核对，找出当前这台电脑还不知道已被花掉的交易。如果那些币是在另一台持有钱包文件副本的电脑上花掉的，或者你不得不把钱包恢复到它们被花掉之前的某个备份，就会出现这种情况。目前，软件只是想当然地认为自己始终知道它的交易是否已被花掉，因为它在花掉它们时会在 wallet.dat 里把它们标记为已花。

钱包合并工具是可以实现的，但一旦重新同步解决了大部分问题，对它的需求就小得多了。有了重新同步，你也可以把一个钱包里的所有钱都发给另一个钱包，来做差不多同样的事。接收方会重新同步，发现自己所有重叠的币都已被花掉，然后在这笔新交易里把它们收下。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The resync idea would go through your wallet and check it against the block index to find any transactions that your current computer doesn't realize are already spent.  That could happen if they were spent on another computer with a copy of the wallet file, or you had to restore the wallet to a backup from before they were spent.  Currently, the software just assumes it always knows whether its transactions are spent because it marks them spent in wallet.dat when it spends them.

A wallet merge tool is possible to implement but much less in demand once resync solves most of the problem.  With resync, you could do about the same thing by sending all the money from one wallet to the other.  The receiver would resync and discover all its overlapping coins were spent, then receive them in the new transaction.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=27.msg170#msg170>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/35/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin crash when sending coins", BitcoinTalk, January 28, 2010. <https://bitcointalk.org/index.php?topic=27.msg170#msg170>
- **引用译文**：中本聪：《回复：发送比特币时 Bitcoin 崩溃》，BitcoinTalk 论坛，2010 年 1 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-01/035-re-bitcoin-crash-when-sending-coins.md>

---

[← 上一帖](034-re-blocks-never-stop-generating.md) · [返回帖文索引](README.md) · [下一帖 →](036-re-payment-server.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
