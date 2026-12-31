# 回复：共享数据库区块？

> **原文标题**：Re: Share database blocks ?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-26 20:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=153.msg1258#msg1258> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/110/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/57/#10> |
| 主题帖 | 共享数据库区块？（topic 153）· [本项目中该主题帖的首帖](110-re-share-database-blocks.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=153.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/57/) |

---

## 译文

实际上它确实是一次下载 500 个区块，然后一边验证区块，计数器一边一个一个地增加。

让 bitcoin 自己下载并验证区块的好处是：你不必信任你从谁手里下载。如果你从某个网站下载 blk*.dat 文件，你就得信任那个网站，因为你是在自己不做验证的情况下接受这些数据。如果你是从自己的另一台电脑上复制 blk*.dat，那应该没问题。

你那边的初始区块下载用了多长时间？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It does in fact download 500 blocks at a time, then the counter counts one at a time as it verifies the blocks.

The advantage of letting bitcoin download and verify the blocks is that you do not have to trust the person you're downloading them from.  If you downloaded the blk*.dat files from some site, you would have to trust that site, since you would be accepting the data without verifying it yourself.  If you're copying blk*.dat from another computer of yours, that should be fine.

How long is the initial block download taking for you?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=153.msg1258#msg1258>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/110/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Share database blocks ?", BitcoinTalk, May 26, 2010. <https://bitcointalk.org/index.php?topic=153.msg1258#msg1258>
- **引用译文**：中本聪：《回复：共享数据库区块？》，BitcoinTalk 论坛，2010 年 5 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/110-re-share-database-blocks.md>

---

[← 上一帖](109-re-cli-bitcoin-generation.md) · [返回帖文索引](README.md) · [下一帖 →](111-re-website-translations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
