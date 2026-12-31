# 回复：我在 testnet 上做的一些测试与发现

> **原文标题**：Re: Some testing that I did on the testnetwork, my findings.  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-13 23:25 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1668.msg21896#msg21896> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/501/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/240/#9> |
| 主题帖 | 我在 testnet 上做的一些测试与发现（topic 1668）· [本项目中该主题帖的首帖](501-re-some-testing-that-i-did-on-the-testnetwork-my.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1668.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/240/) |

---

## 译文

感谢你把泛洪测试限制在 testnet 上。

0.3.15 版本组合了几项特性，帮助正常交易在泛洪攻击期间插队。关键在于 Gavin 的想法：按交易依赖项存在时间的长短来排定交易优先级。每一枚币都有权按一定频率周转。等待得越久，积累的优先级就越高。优先级 = sum(valuein * age) / txsize。交易费仍然优先于优先级，而优先级决定同一费用层级内的处理顺序。

为配合优先级特性，SelectCoins 只有在你只剩下 0 确认交易可用的万不得已之时，才会使用你自己的 0 确认交易。这有助于避免你过快地周转币，除非你是强行把所有币都真的快速周转了一遍。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Thank you for limiting flood tests to the testnet.

Version 0.3.15 combines several features to help legitimate transactions jump the queue during a flood attack.  The key was Gavin's idea for prioritising transactions based on the age of their dependencies.  Every coin is entitled to turn over so often.  The longer waited, the more priority accumulates.  Priority is sum(valuein * age) / txsize.  Transaction fee still takes precedence over priority, and priority determines the order of processing within a fee strata.

In support of the priority feature, SelectCoins only uses your own 0 conf transactions only as a last resort if that's all you have left.  This helps keep you from turning your coins over rapidly unless you're forcing it by actually turning all your coins over rapidly.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1668.msg21896#msg21896>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/501/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Some testing that I did on the testnetwork, my findings.", BitcoinTalk, November 13, 2010. <https://bitcointalk.org/index.php?topic=1668.msg21896#msg21896>
- **引用译文**：中本聪：《回复：我在 testnet 上做的一些测试与发现》，BitcoinTalk 论坛，2010 年 11 月 13 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/501-re-some-testing-that-i-did-on-the-testnetwork-my.md>

---

[← 上一帖](500-re-new-icon-logo.md) · [返回帖文索引](README.md) · [下一帖 →](502-version-0-3-15.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
