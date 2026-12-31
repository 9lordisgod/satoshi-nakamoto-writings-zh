# 回复：隐私与安全：找零的处理

> **原文标题**：Re: Privacy versus Safety: handling change  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-17 16:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=434.msg3770#msg3770> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/230/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/117/#3> |
| 主题帖 | 隐私与安全：找零的处理（topic 434）· [本项目中该主题帖的首帖](230-re-privacy-versus-safety-handling-change.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=434.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/117/) |

---

## 译文

我们应该在钱包里预先备好一批地址，等到需要新地址时取用。这些地址占不了多大地方，多备一些也无妨。这还能更普遍地覆盖另一种情形：有人先做了备份，之后请求了一个新地址，并用它收到一大笔付款。或许应该设几条单独的队列，免得某一种对地址的需求把其他用途的储备耗光。

这些地址照常创建、存放在通常的位置，但同时也会列进一份单独的“已创建但从未使用”地址清单。当有人请求地址时，就把“从未使用”队列最前面的那个地址发出去，然后再创建一个新地址排到队尾。

区块加载代码里有一种重新扫描（rescan）的逻辑，当初是为了修复有人复制过 wallet.dat 的情形而做的。我需要核实一下，这个重扫能否应对这种情况：在那些早已收到过的区块里重新发现收款记录，而这些记录因为钱包被恢复过已经被忘掉了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

We should queue up a supply of pre-made addresses in the wallet to use when a new address is needed.  They aren't very big, so it wouldn't hurt to have a lot of them.  This would more generally cover the case also where someone backs up, then requests a new address and receives a big payment with it.  Maybe there should be separate queues so one type of demand on addresses doesn't deplete it for the others.

The addresses would be created and stored in the normal place, but also listed on a separate list of created-but-never-used addresses.  When an address is requested, the address at the front of the never-used queue is handed out, and a new address is created and added to the back.

There's some kind of rescan in the block loading code that was made to repair the case where someone copied their wallet.dat.  I would need to check that the rescan handles the case of rediscovering received payments in blocks that were already received, but are forgotten because the wallet was restored.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=434.msg3770#msg3770>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/230/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Privacy versus Safety: handling change", BitcoinTalk, July 17, 2010. <https://bitcointalk.org/index.php?topic=434.msg3770#msg3770>
- **引用译文**：中本聪：《回复：隐私与安全：找零的处理》，BitcoinTalk 论坛，2010 年 7 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/230-re-privacy-versus-safety-handling-change.md>

---

[← 上一帖](229-re-bug-report-rounding-glitch.md) · [返回帖文索引](README.md) · [下一帖 →](231-re-nenolod-the-guy-that-wants-to-prove-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
