# 回复：怎样才能过渡到兼容 Y2038 的 Bitcoin？

> **原文标题**：Re: What could be the transition plan to Y2038 compliant Bitcoin?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-09 20:13 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=760.msg8413#msg8413> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/333/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/171/#10> |
| 主题帖 | 怎样才能过渡到兼容 Y2038 的 Bitcoin？（topic 760）· [本项目中该主题帖的首帖](333-re-what-could-be-the-transition-plan-to-y2038.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=760.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/171/) |

---

## 译文

**unsigned** int 到 2106 年都没问题。到那时为止，这个网络肯定至少得彻底翻修一次。

不应该有任何 signed int。如果你在某处发现了 signed int，请告诉我（请在接下来的 25 年内），我会把它改成 unsigned int。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**unsigned** int is good until 2106.  Surely the network will have to be totally revamped at least once by then.

There should not be any signed int.  If you've found a signed int somewhere, please tell me (within the next 25 years please) and I'll change it to unsigned int.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=760.msg8413#msg8413>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/333/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: What could be the transition plan to Y2038 compliant Bitcoin?", BitcoinTalk, August 9, 2010. <https://bitcointalk.org/index.php?topic=760.msg8413#msg8413>
- **引用译文**：中本聪：《回复：怎样才能过渡到兼容 Y2038 的 Bitcoin？》，BitcoinTalk 论坛，2010 年 8 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/333-re-what-could-be-the-transition-plan-to-y2038.md>

---

[← 上一帖](332-version-0-3-8-1-update-for-linux-64-bit.md) · [返回帖文索引](README.md) · [下一帖 →](334-re-bitcoin-generation-broken-in-0-3-8-64-bit.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
