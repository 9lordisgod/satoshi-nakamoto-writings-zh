# 回复：泛洪攻击 0.00000001 BC

> **原文标题**：Re: Flood attack 0.00000001 BC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-11 23:28 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=287.msg8810#msg8810> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/345/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/#58> |
| 主题帖 | 0.00000001 BC 的泛洪攻击（topic 287）· [本项目中该主题帖的首帖](317-re-flood-attack-0-00000001-bc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=287.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/) |

---

## 译文

只要做得到，最好让 blk*.dat 文件保持小巧。

最终的解决办法是不再在乎它会变得多大。

但就目前而言，趁它还小，保持小巧是件好事，这样新用户能更快上手。等我最终实现了纯客户端模式（client-only mode），这就不再那么要紧了。

交易费方面还有更多工作要做。万一发生泛洪攻击，你仍然可以通过支付 0.01 的交易费来插队，让自己的交易进入下一个区块。不过我还没来得及在 UI 里加上这个选项。

无论最终扩不扩容，测试网络都会以同样的方式作出反应，只是浪费的带宽和带来的困扰要少得多。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It would be nice to keep the blk*.dat files small as long as we can.

The eventual solution will be to not care how big it gets.

But for now, while it's still small, it's nice to keep it small so new users can get going faster.  When I eventually implement client-only mode, that won't matter much anymore.

There's more work to do on transaction fees.  In the event of a flood, you would still be able to jump the queue and get your transactions into the next block by paying a 0.01 transaction fee.  However, I haven't had time yet to add that option to the UI.

Scale or not, the test network will react in the same ways, but with much less wasted bandwidth and annoyance.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=287.msg8810#msg8810>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/345/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Flood attack 0.00000001 BC", BitcoinTalk, August 11, 2010. <https://bitcointalk.org/index.php?topic=287.msg8810#msg8810>
- **引用译文**：中本聪：《回复：泛洪攻击 0.00000001 BC》，BitcoinTalk 论坛，2010 年 8 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/345-re-flood-attack-0-00000001-bc.md>

---

[← 上一帖](344-re-where-is-the-separate-discussion-devoted-to.md) · [返回帖文索引](README.md) · [下一帖 →](346-re-bsd-detection.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
