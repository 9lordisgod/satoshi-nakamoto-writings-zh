# 回复：网站与软件翻译

> **原文标题**：Re: Website and software translations  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-04 19:21 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=151.msg15360#msg15360> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/484/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/56/#87> |
| 主题帖 | 网站翻译（topic 151）· [本项目中该主题帖的首帖](../2010-05/111-re-website-translations.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=151.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/56/) |

---

## 译文

**[引用 eurekafag 的发言（October 04, 2010, 10:55:56 AM）](https://bitcointalk.org/index.php?topic=151.msg15248#msg15248)**

> 我在哪里可以找到最新的英文 .po 文件，好让翻译保持最新？

poedit 就能做这件事。你可以从发布包里获取 src 目录，或者用 SVN 下载。把你的 .po 文件放到 src 目录下面第三层的位置。用 poedit 打开它，执行 Catalog->Update from sources（目录->从源码更新）。

举例来说，你的目录结构是这样的：

src

src\base58.h

src\bignum.h

...

src\util.cpp

src\util.h

src\xpm

src\locale

u\LC\_MESSAGES\bitcoin.po

用 poedit 打开 bitcoin.po，执行 Catalog->Update from sources（目录->从源码更新）。它会从 bitcoin.po 所在位置向上 3 层目录（..\..\..）寻找源代码。

这会更新你已经在翻译的那个 .po 文件，并把新增的字符串都加进来。它可能会尝试匹配相近的字符串，所以要检查一遍，确保它没有做出错误的猜测。

务必使用我上传到 SVN 或放进发布包里的那个 .po 文件，因为我总会至少修上几处。你的俄语文件我附在这条消息里。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: eurekafag on October 04, 2010, 10:55:56 AM](https://bitcointalk.org/index.php?topic=151.msg15248#msg15248)**

> Where can I find the latest English .po file to keep the translation up-to-date?

poedit does it.  Either get the src directory from a release, or download it with SVN.  Place your .po file 3 directories deep under the src directory.  Open it with poedit and do Catalog->Update from sources.

So for example, you have:

src

src\base58.h

src\bignum.h

...

src\util.cpp

src\util.h

src\xpm

src\locale

u\LC\_MESSAGES\bitcoin.po

Open bitcoin.po with poedit, do Catalog->Update from sources.  It looks for the sourcecode up 3 directories (..\..\..) from where bitcoin.po is.

This updates your existing .po file you already worked on and adds any news strings.  It may try to match close strings, so check things over and make sure it didn't make any bad guesses.

Make sure you use the .po file I uploaded to SVN or in a release, because I always fix up at least a few things.  I'm attaching your Russian one to this message.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=151.msg15360#msg15360>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/484/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Website and software translations", BitcoinTalk, October 4, 2010. <https://bitcointalk.org/index.php?topic=151.msg15360#msg15360>
- **引用译文**：中本聪：《回复：网站与软件翻译》，BitcoinTalk 论坛，2010 年 10 月 4 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/484-re-website-and-software-translations.md>

---

[← 上一帖](483-re-website-and-software-translations.md) · [返回帖文索引](README.md) · [下一帖 →](485-re-increase-block-size-limit.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
