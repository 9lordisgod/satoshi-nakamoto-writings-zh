# 回复：tcatm 的 Linux 32/64 位 4 路 SSE2 已进入 0.3.10

> **原文标题**：Re: tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-24 22:43 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=820.msg11068#msg11068> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/411/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/#50> |
| 主题帖 | tcatm 的 4 路 SSE2（Linux 32/64 位）已进入 0.3.10（topic 820）· [本项目中该主题帖的首帖](363-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in-0-3.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=820.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/) |

---

## 译文

**[引用 ArtForz 的发言（August 21, 2010, 04:56:31 PM）](https://bitcointalk.org/index.php?topic=820.msg10609#msg10609)**

> - AMD K10：2 个 128 位单元
>
> - intel nehalem：3 个 128 位单元

这大概解释了为什么开超线程能提高 -4way 的性能。如果 3 个 SSE2 单元显得过剩，超线程正好能帮它们都保持忙碌。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: ArtForz on August 21, 2010, 04:56:31 PM](https://bitcointalk.org/index.php?topic=820.msg10609#msg10609)**

> - AMD K10: 2 128bit units
>
> - intel nehalem: 3 128bit units

This probably explains why hyperthreading increases performance with -4way.  If three SSE2 units is excessive, then hyperthreading would help keep them all busy.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=820.msg11068#msg11068>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/411/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10", BitcoinTalk, August 24, 2010. <https://bitcointalk.org/index.php?topic=820.msg11068#msg11068>
- **引用译文**：中本聪：《回复：tcatm 的 Linux 32/64 位 4 路 SSE2 已进入 0.3.10》，BitcoinTalk 论坛，2010 年 8 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/411-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in.md>

---

[← 上一帖](410-re-integrating-digital-payments-into-p2p.md) · [返回帖文索引](README.md) · [下一帖 →](412-re-development-of-alert-system.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
