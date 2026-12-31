# 回复：0.3 即将就绪

> **原文标题**：Re: 0.3 almost ready  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-25 14:10 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=199.msg1769#msg1769> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/146/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/#29> |
| 主题帖 | 0.3 即将就绪——请帮忙测试 Mac 版本！（topic 199）· [本项目中该主题帖的首帖](134-0-3-almost-ready-please-test-the-mac-version.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=199.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/) |

---

## 译文

谢谢 virtualcoin，这是一组完美的对比数据。

从 32 位 Windows（2310k）到 32 位 Linux（2500k）的 8% 提速，多半来自 Linux 上更新的 GCC 版本（4.4.3 对 3.4.5）。

从 32 位 Linux 到 64 位 Linux 的 15% 提速就更像个谜了。代码是完全的 32 位。

嗯，我想多半是 x86-64 额外多出的那 8 个寄存器在起作用。如果 SHA 能把 16 个状态变量中的大部分放进寄存器，那确实会带来显著的差别。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Thanks virtualcoin, that's a perfect comparison.

The 8% speedup from 32-bit Windows (2310k) to 32-bit Linux (2500k) is probably from the newer version of GCC on Linux (4.4.3 vs 3.4.5).

The 15% speedup from 32-bit to 64-bit Linux is more of a mystery.  The code is completely 32-bit.

Hmm, I think the 8 extra registers added by x86-64 must be what's helping.  That would make a significant difference to SHA if it could hold most of the 16 state variables in registers.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=199.msg1769#msg1769>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/146/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3 almost ready", BitcoinTalk, June 25, 2010. <https://bitcointalk.org/index.php?topic=199.msg1769#msg1769>
- **引用译文**：中本聪：《回复：0.3 即将就绪》，BitcoinTalk 论坛，2010 年 6 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/146-re-0-3-almost-ready.md>

---

[← 上一帖](145-re-0-3-almost-ready.md) · [返回帖文索引](README.md) · [下一帖 →](147-re-bitcoin-clients-getting-k-lined-from-the-irc.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
