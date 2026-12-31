# 回复：卡在 513 个区块

> **原文标题**：Re: Stuck on 513 blocks  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-14 18:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=305.msg2895#msg2895> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/183/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/93/#5> |
| 主题帖 | 卡在 513 个区块（topic 305）· [本项目中该主题帖的首帖](183-re-stuck-on-513-blocks.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=305.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/93/) |

---

## 译文

这已经是我第二次看到有人报告这个"Live Protection"问题了。

它一定是在拦截程序的网络通信。听起来像是允许建立连接——所以才会显示 10 个连接——却不允许在这些连接上收发任何数据。

我们需要更透彻地了解这个问题。

能不能请哪位在 wiki 上写一份说明，讲讲怎样关闭 Live Protection——不管它的完整正式名称叫什么——或者怎样把它加进排除列表。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

This is the second time I've seen this "Live Protection" problem reported.

It must be blocking the program's network communication.  It sounds like it's allowing connections to be made, hence the 10 connections shown, but not allowing any data to be sent or received on them.

We need to understand this problem better.

Can someone write some instructions on the wiki explaining how to turn off or add an exclusion to Live Protection or whatever its full proper name is.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=305.msg2895#msg2895>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/183/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Stuck on 513 blocks", BitcoinTalk, July 14, 2010. <https://bitcointalk.org/index.php?topic=305.msg2895#msg2895>
- **引用译文**：中本聪：《回复：卡在 513 个区块》，BitcoinTalk 论坛，2010 年 7 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/183-re-stuck-on-513-blocks.md>

---

[← 上一帖](182-re-bitcoin-auto-renice-ing.md) · [返回帖文索引](README.md) · [下一帖 →](184-re-error-on-ubuntu-10-04.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
