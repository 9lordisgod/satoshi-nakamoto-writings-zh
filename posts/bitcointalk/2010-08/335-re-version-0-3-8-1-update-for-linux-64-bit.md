# 回复：0.3.8.1 版 Linux 64 位更新

> **原文标题**：Re: Version 0.3.8.1 update for Linux 64-bit  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-09 20:55 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=765.msg8422#msg8422> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/335/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/172/#4> |
| 主题帖 | 0.3.8.1 版 Linux 64 位更新（topic 765）· [本项目中该主题帖的首帖](332-version-0-3-8-1-update-for-linux-64-bit.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=765.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/172/) |

---

## 译文

说得有道理。我相信，如果没有 SSE2，你可以在关闭生成功能的情况下运行。

要不在 cryptopp/config.h 顶部加上：

#if !defined(_M\_X64) && !defined(_\_x86\_64\__)

#define CRYPTOPP\_DISABLE\_SSE2  1

#endif

这样就能在 32 位构建中禁用 SSE2。（至少在 GCC 或 MSVC 下有效）

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That's a good point, I believe you could run with generation off if you don't have SSE2.

How about add to the top of cryptopp/config.h:

#if !defined(_M\_X64) && !defined(_\_x86\_64\__)

#define CRYPTOPP\_DISABLE\_SSE2  1

#endif

that would disable SSE2 for 32-bit builds.  (at least with GCC or MSVC)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=765.msg8422#msg8422>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/335/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Version 0.3.8.1 update for Linux 64-bit", BitcoinTalk, August 9, 2010. <https://bitcointalk.org/index.php?topic=765.msg8422#msg8422>
- **引用译文**：中本聪：《回复：0.3.8.1 版 Linux 64 位更新》，BitcoinTalk 论坛，2010 年 8 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/335-re-version-0-3-8-1-update-for-linux-64-bit.md>

---

[← 上一帖](334-re-bitcoin-generation-broken-in-0-3-8-64-bit.md) · [返回帖文索引](README.md) · [下一帖 →](336-connection-limits.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
