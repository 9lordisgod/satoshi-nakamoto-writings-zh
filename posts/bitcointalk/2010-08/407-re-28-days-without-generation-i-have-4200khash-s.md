# 回复：28 天没有生成比特币，我有 4200khash/s

> **原文标题**：Re: 28 days without generation, i have 4200khash/s  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-22 23:01 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=862.msg10717#msg10717> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/407/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/195/#12> |
| 主题帖 | 28 天没有生成比特币，我有 4200khash/s（topic 862）· [本项目中该主题帖的首帖](403-re-28-days-without-generation-i-have-4200khash-s.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=862.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/195/) |

---

## 译文

在 debug.log 里搜索 "proof-of-work found"。如果有搜到，就检查紧随其后有没有什么错误。

**[引用 davidonpda 的发言（August 19, 2010, 07:43:01 PM）](https://bitcointalk.org/index.php?topic=862.msg10291#msg10291)**

> 时间上允许多大的偏差，一切才能正常工作。

允许的偏差是 2 小时。

这个问题应该在 SVN rev 141 和下一个版本（0.3.11+）中解决。如果你的时钟偏差超过一小时，它会弹出消息框提醒你。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Search debug.log for "proof-of-work found".  If you find any, then check for any errors right after that.

**[Quote from: davidonpda on August 19, 2010, 07:43:01 PM](https://bitcointalk.org/index.php?topic=862.msg10291#msg10291)**

> How big of a margin on the time is allowed for things to work right.

The margin is 2 hours.

This should be solved in SVN rev 141 and the next release (0.3.11+).  It'll pop up a message box alerting you if your clock is off by more than an hour.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=862.msg10717#msg10717>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/407/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 28 days without generation, i have 4200khash/s", BitcoinTalk, August 22, 2010. <https://bitcointalk.org/index.php?topic=862.msg10717#msg10717>
- **引用译文**：中本聪：《回复：28 天没有生成比特币，我有 4200khash/s》，BitcoinTalk 论坛，2010 年 8 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/407-re-28-days-without-generation-i-have-4200khash-s.md>

---

[← 上一帖](406-re-need-a-post-writing-up-some-things-users.md) · [返回帖文索引](README.md) · [下一帖 →](408-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
