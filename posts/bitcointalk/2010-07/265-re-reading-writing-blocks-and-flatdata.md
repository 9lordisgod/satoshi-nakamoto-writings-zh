# 回复：区块的读写与 FLATDATA

> **原文标题**：Re: Reading/Writing Blocks and FLATDATA  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-24 04:04 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=555.msg5450#msg5450> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/265/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/130/#4> |
| 主题帖 | 区块的读写与 FLATDATA（topic 555）· [本项目中该主题帖的首帖](265-re-reading-writing-blocks-and-flatdata.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=555.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/130/) |

---

## 译文

FLATDATA 是为了序列化定长字段数组而做的一个变通方案。本来有一种更干净的做法，能让它直接懂得如何序列化数组，但 MSVC6 做不到，而我当时想保持与 MSVC6 的兼容性。我们现在已经不再支持 MSVC6 了，因为我们用到了 Boost 里某个不支持它的功能。0.2.0 之后我们就失去了对它的支持。也许将来某天，我会换成那种干净的做法，直接支持序列化定长数组，不再需要用 FLATDATA 包裹。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

FLATDATA was a workaround to serialize a fixed field length array.  There was a cleaner way to make it understand how to serialize arrays directly, but MSVC6 couldn't do it and I wanted to keep compatibility with MSVC6 at that time.  We don't support MSVC6 anymore because we use something in Boost that doesn't.  We lost support for it after 0.2.0.  Maybe someday I'll swap in the clean way that just knows how to serialize fixed length arrays without wrapping them in FLATDATA.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=555.msg5450#msg5450>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/265/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Reading/Writing Blocks and FLATDATA", BitcoinTalk, July 24, 2010. <https://bitcointalk.org/index.php?topic=555.msg5450#msg5450>
- **引用译文**：中本聪：《回复：区块的读写与 FLATDATA》，BitcoinTalk 论坛，2010 年 7 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/265-re-reading-writing-blocks-and-flatdata.md>

---

[← 上一帖](264-version-0-3-2-5-please-test.md) · [返回帖文索引](README.md) · [下一帖 →](266-re-a-simple-traffic-load-test-run.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
