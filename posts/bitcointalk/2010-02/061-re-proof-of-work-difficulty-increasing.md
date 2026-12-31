# 回复：工作量证明难度在上升

> **原文标题**：Re: Proof-of-work difficulty increasing  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-17 17:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=43.msg388#msg388> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/61/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/#9> |
| 主题帖 | 工作量证明难度在上升（topic 43）· [本项目中该主题帖的首帖](043-proof-of-work-difficulty-increasing.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=43.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/) |

---

## 译文

**[引用 Sabunir 的发言（February 16, 2010, 08:51:51 AM）](https://bitcointalk.org/index.php?topic=43.msg372#msg372)**

> 。也许这跟我连接的延迟非常高有关（平均 2000ms 或更多）

双向各 2 秒的延迟，应该只会让你的生成成功率降低不到 1%。

**[引用 Sabunir 的发言（February 16, 2010, 08:51:51 AM）](https://bitcointalk.org/index.php?topic=43.msg372#msg372)**

> 又或者是我的高丢包率（有时丢包多达 10%）？

可能没问题，但我不确定。协议的设计是会重新同步到下一条消息，而且没收到的消息会向你连接着的所有其他节点重新请求，直到收到为止。如果你漏掉了一个区块，之后每当有别的区块进来、它发现中间缺了一块，也会继续去请求它。在最初发布之前，我做过一个测试：在高负载下每 4 条消息随机丢 1 条，直到能整夜运行而没有任何节点卡住。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Sabunir on February 16, 2010, 08:51:51 AM](https://bitcointalk.org/index.php?topic=43.msg372#msg372)**

> . Perhaps it has to do with my connection's very high latency (2000ms or more on average)

2 seconds of latency in both directions should reduce your generation success by less than 1%.

**[Quote from: Sabunir on February 16, 2010, 08:51:51 AM](https://bitcointalk.org/index.php?topic=43.msg372#msg372)**

> and/or my high packet loss (sometimes up to 10% loss)?

Probably OK, but I'm not sure.  The protocol is designed to resync to the next message, and messages get re-requested from all the other nodes you're connected to until received.  If you miss a block, it'll also keep requesting it every time another blocks comes in and it sees there's a gap.  Before the original release I did a test dropping 1 out of 4 random messages under heavy load until I could run it overnight without any nodes getting stuck.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=43.msg388#msg388>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/61/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Proof-of-work difficulty increasing", BitcoinTalk, February 17, 2010. <https://bitcointalk.org/index.php?topic=43.msg388#msg388>
- **引用译文**：中本聪：《回复：工作量证明难度在上升》，BitcoinTalk 论坛，2010 年 2 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/061-re-proof-of-work-difficulty-increasing.md>

---

[← 上一帖](060-re-proof-of-work-difficulty-increasing.md) · [返回帖文索引](README.md) · [下一帖 →](062-re-bitcoin-client-and-website-translation.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
