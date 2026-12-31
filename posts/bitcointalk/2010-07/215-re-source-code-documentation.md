# 回复：源代码文档

> **原文标题**：Re: Source code documentation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-16 15:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=393.msg3510#msg3510> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/215/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/108/#4> |
| 主题帖 | 源代码文档（topic 393）· [本项目中该主题帖的首帖](215-re-source-code-documentation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=393.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/108/) |

---

## 译文

对于库中对外的 API，我喜欢这种做法，但从代码里你大概能看出来，我不喜欢给内部函数也来这一套。每个函数头上都必须顶着一大段注释，会把代码撑得很开，让你想写一个小函数时都会犹豫——因为注释头会比函数本身还长。这对维护也是种麻烦：函数一改，注释头就得跟着重复改一遍。我喜欢让代码保持紧凑，这样一屏能同时看到更多代码。

事到如今再补写注释，能写出来的也只是看一眼函数就能明白的东西。

我们仅有的对外 API 在 rpc.cpp 里，用法文档就写在帮助字符串中。

抱歉，扫大家的兴了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I like that in libraries for the external API's, but you can probably tell from the code that I'm not a fan of it for interior functions.  Big obligatory comment headers for each function space out the code and make you hesitate about creating a small little function where the comment header would be bigger than the function.  They're some trouble for maintenance, as changes to the function then require duplicate changes in the comment header.  I like to keep code compact so you can see more code on the screen at once.

To add them now at this point, what would be written would just be what's obvious from looking at the function.

The external API we have, in rpc.cpp, the usage documentation is in the help string.

Sorry to be a wet blanket.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=393.msg3510#msg3510>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/215/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Source code documentation", BitcoinTalk, July 16, 2010. <https://bitcointalk.org/index.php?topic=393.msg3510#msg3510>
- **引用译文**：中本聪：《回复：源代码文档》，BitcoinTalk 论坛，2010 年 7 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/215-re-source-code-documentation.md>

---

[← 上一帖](214-re-0-3-1-release-candidate-please-test.md) · [返回帖文索引](README.md) · [下一帖 →](216-re-hash-function-not-secure.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
