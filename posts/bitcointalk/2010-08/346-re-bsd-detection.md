# 回复：BSD 检测

> **原文标题**：Re: BSD detection  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-12 00:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=790.msg8814#msg8814> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/346/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/178/#2> |
| 主题帖 | BSD 检测（topic 790）· [本项目中该主题帖的首帖](346-re-bsd-detection.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=790.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/178/) |

---

## 译文

**[引用 dkaparis 的发言（August 11, 2010, 11:00:16 PM）](https://bitcointalk.org/index.php?topic=790.msg8807#msg8807)**

> headers.h 里有这样一段代码：
>
> `
>
> #ifdef _\_WXMAC\_OSX\__
>
> #define _\_WXMAC\__ 1
>
> #define _\_WXOSX\__ 1
>
> #define _\_BSD\__ 1
>
> #endif
>
> #endif
>
> `

那段代码本来就馊，我正把它删掉。Mac 代码只应使用 _\_WXMAC\_OSX\__，不要用 _\_WXMAC\__ 或 _\_WXOSX\__，我们也应该不再使用 _\_BSD\__。

**引用**

> `
>
> #if (defined(_\_unix\__) || defined(unix)) && !defined(USG)
>
> #include &lt;sys/param.h>
>
> #endif
>
> `

用这个办法，能确定在 Mac 上一定会定义 BSD 吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: dkaparis on August 11, 2010, 11:00:16 PM](https://bitcointalk.org/index.php?topic=790.msg8807#msg8807)**

> There is this piece of code in headers.h:
>
> `
>
> #ifdef _\_WXMAC\_OSX\__
>
> #define _\_WXMAC\__ 1
>
> #define _\_WXOSX\__ 1
>
> #define _\_BSD\__ 1
>
> #endif
>
> #endif
>
> `

That code was a bad idea anyway, I'm deleting it.  Any Mac code should only use _\_WXMAC\_OSX\__, not _\_WXMAC\__ or _\_WXOSX\__, and we should stop using _\_BSD\__.

**Quote**

> `
>
> #if (defined(_\_unix\__) || defined(unix)) && !defined(USG)
>
> #include &lt;sys/param.h>
>
> #endif
>
> `

Will that definitely cause BSD to be defined on Mac?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=790.msg8814#msg8814>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/346/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: BSD detection", BitcoinTalk, August 12, 2010. <https://bitcointalk.org/index.php?topic=790.msg8814#msg8814>
- **引用译文**：中本聪：《回复：BSD 检测》，BitcoinTalk 论坛，2010 年 8 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/346-re-bsd-detection.md>

---

[← 上一帖](345-re-flood-attack-0-00000001-bc.md) · [返回帖文索引](README.md) · [下一帖 →](347-re-not-a-suggestion.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
