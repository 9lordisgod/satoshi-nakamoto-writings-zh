# 回复：0.3.8.1 版 Linux 64 位更新

> **原文标题**：Re: Version 0.3.8.1 update for Linux 64-bit  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-10 23:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=765.msg8628#msg8628> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/338/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/172/#14> |
| 主题帖 | 0.3.8.1 版 Linux 64 位更新（topic 765）· [本项目中该主题帖的首帖](332-version-0-3-8-1-update-for-linux-64-bit.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=765.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/172/) |

---

## 译文

SVN rev 128：在 32 位上禁用 SSE2。这可能只对 MSVC 和 GCC 生效。其他编译器可能使用不同的 64 位宏定义。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SVN rev 128: disable SSE2 on 32-bit.  This may only disable it for MSVC and GCC.  Other compilers might have different 64-bit defines.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=765.msg8628#msg8628>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/338/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Version 0.3.8.1 update for Linux 64-bit", BitcoinTalk, August 10, 2010. <https://bitcointalk.org/index.php?topic=765.msg8628#msg8628>
- **引用译文**：中本聪：《回复：0.3.8.1 版 Linux 64 位更新》，BitcoinTalk 论坛，2010 年 8 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/338-re-version-0-3-8-1-update-for-linux-64-bit.md>

---

[← 上一帖](337-re-bitcoin-minting-is-thermodynamically-perverse.md) · [返回帖文索引](README.md) · [下一帖 →](339-re-not-a-suggestion.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
