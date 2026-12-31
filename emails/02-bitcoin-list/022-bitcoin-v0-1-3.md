# [bitcoin-list] Bitcoin v0.1.3

> **原文标题**：[bitcoin-list] Bitcoin v0.1.3  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：bitcoin-list 邮件列表  
> **发表时间**：2009-01-12 22:48 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://sourceforge.net/p/bitcoin/mailman/message/21313152/> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/22/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/7/#21313152> |

---

## 译文

看来互联网连接问题最糟糕的阶段我们已经熬过去了。0.1.3 修复了一个问题：你的节点的通信可能过一段时间后就失灵。用了这个版本，网络的运行顺畅多了。

如果你成功生成过区块，就会看到在能花费它之前有一个成熟期倒计时。一旦成熟，Credit（入账）列就会从 0.00 变成 50.00。一个区块要生效，必须被广播到网络并进入区块链，这就是为什么在未连接的状态下 Generate 不会运行。如果你在未连接时生成了区块，网络不会知道它，会继续在没有它的情况下构建链，把它甩在后面；当你的节点看到它没有被采用时，成熟期倒计时就会变成 “(not accepted)”。状态列的数字减去 1，就是在你的区块之后又被串进链里的区块数。

Satoshi Nakamoto

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It looks like we're through with the worst of the Internet connection issues.  0.1.3 fixed a problem where your node's communications could go dead after a while.  The network is running much more smoothly now with this version.

If you've successfully generated a block, you've seen it has a maturation countdown before you can spend it.  Once it matures, the Credit column will change from 0.00 to 50.00.  For a block to be valid, it has to be broadcasted to the network and get into the block chain, which is why Generate does not run if you're not connected.  If you generated a block without being connected, the network wouldn't know about it and would continue building the chain without it, leaving it behind, and the maturation countdown would change to "(not accepted)" when your node sees that it wasn't used.  If you subtract 1 from the status column, that's how many blocks have been chained after yours.

Satoshi Nakamoto

</details>

---

## 来源与引用

- **原始出处**：<https://sourceforge.net/p/bitcoin/mailman/message/21313152/>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/22/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[bitcoin-list] Bitcoin v0.1.3", bitcoin-list, January 12, 2009. <https://sourceforge.net/p/bitcoin/mailman/message/21313152/>
- **引用译文**：中本聪：《[bitcoin-list] Bitcoin v0.1.3》，bitcoin-list 邮件列表，2009 年 1 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/02-bitcoin-list/022-bitcoin-v0-1-3.md>

---

[← 上一封](021-bitcoin-v0-1-alpha-release-notes.md) · [返回邮件索引](README.md) · [下一封 →](023-re-bitcoin-v0-1-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
