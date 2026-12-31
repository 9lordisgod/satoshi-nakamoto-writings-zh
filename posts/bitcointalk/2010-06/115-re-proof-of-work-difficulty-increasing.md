# 回复：工作量证明难度在上升

> **原文标题**：Re: Proof-of-work difficulty increasing  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-02 18:45 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=43.msg1323#msg1323> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/115/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/#27> |
| 主题帖 | 工作量证明难度在上升（topic 43）· [本项目中该主题帖的首帖](../2010-02/043-proof-of-work-difficulty-increasing.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=43.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/) |

---

## 译文

这是个好主意。我还不太确定具体该把它放在哪儿，不过它确实可以算出区块生成间隔的预期平均值，这样大家就知道该怎么预期了。

每个节点、每个处理器在自己的区块里都带有一个不同的公钥，所以可以保证它们扫描的是不同的区域。

每当 32 位的 nonce 从 1 重新开始时，bnExtraNonce 就会递增，它是一个任意精度整数。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That's a good idea.  I'm not sure where exactly to fit that in, but it could certainly calculate the expected average time between blocks generated, and then people would know what to expect.

Every node and each processor has a different public key in its block, so they're guaranteed to be scanning different territory.

Whenever the 32-bit nonce starts over at 1, bnExtraNonce gets incremented, which is an arbitrary precision integer.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=43.msg1323#msg1323>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/115/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Proof-of-work difficulty increasing", BitcoinTalk, June 2, 2010. <https://bitcointalk.org/index.php?topic=43.msg1323#msg1323>
- **引用译文**：中本聪：《回复：工作量证明难度在上升》，BitcoinTalk 论坛，2010 年 6 月 2 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/115-re-proof-of-work-difficulty-increasing.md>

---

[← 上一帖](114-re-hostnames-instead-of-ip-addresses.md) · [返回帖文索引](README.md) · [下一帖 →](116-re-website-translations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
