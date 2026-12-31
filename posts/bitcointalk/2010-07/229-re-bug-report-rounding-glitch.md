# 回复：bug 报告：舍入小故障

> **原文标题**：Re: BUG Report: Rounding glitch  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-17 16:06 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=432.msg3769#msg3769> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/229/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/116/#2> |
| 主题帖 | bug 报告：舍入小故障（topic 432）· [本项目中该主题帖的首帖](229-re-bug-report-rounding-glitch.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=432.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/116/) |

---

## 译文

这一定是 getinfo 转换成浮点数来返回 JSON-RPC 结果时产生的舍入误差。整个程序里唯一用浮点数表示金额的地方，就是在 JSON-RPC 里返回数值的时候。

1.139999999999 的位数超出了 Bitcoin 内部所能表示的范围。

在内部，它只可能是：

1.13999999 或

1.14000000

1.139999999999 离 1.14000000 比离 1.13999999 近得多得多，所以它必定是 1.14000000。

代码是这样的：

(double)GetBalance() / (double)COIN.

（我一时想不出简单的修复办法）

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It must be a rounding error when getinfo converts to floating point to return the JSON-RPC result.  The only place where it uses floating point to represent money is returning a value in JSON-RPC.

1.139999999999 is longer than bitcoin can internally represent.

internally, it could only be:

1.13999999 or

1.14000000

1.139999999999 is much much closer to 1.14000000 than 1.13999999, so it must be 1.14000000.

The code is this:

(double)GetBalance() / (double)COIN.

(I can't think of an easy way to fix it at the moment)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=432.msg3769#msg3769>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/229/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: BUG Report: Rounding glitch", BitcoinTalk, July 17, 2010. <https://bitcointalk.org/index.php?topic=432.msg3769#msg3769>
- **引用译文**：中本聪：《回复：bug 报告：舍入小故障》，BitcoinTalk 论坛，2010 年 7 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/229-re-bug-report-rounding-glitch.md>

---

[← 上一帖](228-re-a-new-currency-system-for-the-world.md) · [返回帖文索引](README.md) · [下一帖 →](230-re-privacy-versus-safety-handling-change.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
