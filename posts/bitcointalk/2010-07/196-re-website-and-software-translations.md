# 回复：网站与软件翻译

> **原文标题**：Re: Website and software translations  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-15 18:30 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=151.msg3238#msg3238> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/196/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/56/#37> |
| 主题帖 | 网站翻译（topic 151）· [本项目中该主题帖的首帖](../2010-05/111-re-website-translations.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=151.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/56/) |

---

## 译文

**[引用 aidos 的发言（July 15, 2010, 12:49:11 AM）](https://bitcointalk.org/index.php?topic=151.msg3017#msg3017)**

> 好的，这是法语的 .po 文件。顺便说一下，我注意到几个问题：
>
> 1. "About"（关于）框没有应用翻译，它显示给我的仍然是英文版本，尽管软件的其他部分用的都是翻译后的字符串，而且 .po 文件里也包含 "About" 框那条消息的翻译字符串。设置窗口里的 "Apply"（应用）按钮也有同样的问题。

我需要提供一份更新过的 .po 文件。

**[引用 aidos 的发言（July 15, 2010, 12:49:11 AM）](https://bitcointalk.org/index.php?topic=151.msg3017#msg3017)**

> 2. 如果主窗口的交易列表里某条交易的描述含有带变音符号的字符（比如 "éàèç"），它就显示不出来。我猜是某个地方没有把这个字符串按 UTF8 正确处理。

好的，这肯定是哪里出了问题，我得看一看，或者让其他开发者来看看。

**[引用 aidos 的发言（July 15, 2010, 12:49:11 AM）](https://bitcointalk.org/index.php?topic=151.msg3017#msg3017)**

> 4. 关于 .po 文件：
>
> - .po 文件里有几个字符串不需要翻译（比如 "Bitcoin"）。这些也许不该放进 _("...") 里？
>
> - 另一些字符串则不该被拆开。我记得有一条关于交易费的消息，字符串被拆成两段来插入费用数值，其实放一个 %s 就行了。这让消息变得更难翻译，我不得不钻进源代码才能搞清楚到底是怎么回事。
>
> - 有些字符串的开头或结尾带有空白字符，这么做的必要性很值得怀疑，而且在 PoEdit 里很容易漏看。

很多字符串位于由 uiproject.fbp 自动生成的代码里，在那里这些问题无从解决。我有一个自己用的程序，可以找出 .po 文件里所有字符串开头和结尾的空格不一致问题，我会在把它们上传到 SVN 之前手动修好。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: aidos on July 15, 2010, 12:49:11 AM](https://bitcointalk.org/index.php?topic=151.msg3017#msg3017)**

> Ok here is the .po file for French. While I'm at it, I noted a couple of issues:
>
> 1. The "About" box didn't take the translation into account, it still displays the english version to me, even though the rest of the software is using the translated strings, and the .po file contains the translation string of the "About" box message. Same problem with the "Apply" button in the Settings window.

I need to give an updated .po file.

**[Quote from: aidos on July 15, 2010, 12:49:11 AM](https://bitcointalk.org/index.php?topic=151.msg3017#msg3017)**

> 2. If an transaction's description in the list of transaction in the main window contains a diacritical character (such as "éàèç"), it's not displayed. I suppose the string is not being properly handled as UTF8 somewhere.

OK, this must be a problem somewhere, I'll have to take a look at it or one of the other devs can.

**[Quote from: aidos on July 15, 2010, 12:49:11 AM](https://bitcointalk.org/index.php?topic=151.msg3017#msg3017)**

> 4. About the .po file :
>
> - There are a few strings in the .po file that don't needs translation (ie: "Bitcoin"). Maybe those shouldn't be inside _("...") ?
>
> - Others shouldn't be split. I can remember one message about transaction fee where the string is split in two to insert the fee value, where you could simply have put a %s. It makes the message harder to translate as I had to go in the source to find exactly what was going on.
>
> - Some strings have whitespace at the end or start, which necessity is very debatable, and it's easy to miss in PoEdit.

Many of the strings are in code automatically generated from uiproject.fbp where nothing can be done about these things.  I have a program I use to find all the spacing inconsistencies at the beginning and ending of strings in your .po file and manually fix them up before I upload them to SVN.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=151.msg3238#msg3238>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/196/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Website and software translations", BitcoinTalk, July 15, 2010. <https://bitcointalk.org/index.php?topic=151.msg3238#msg3238>
- **引用译文**：中本聪：《回复：网站与软件翻译》，BitcoinTalk 论坛，2010 年 7 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/196-re-website-and-software-translations.md>

---

[← 上一帖](195-re-0-3-1-release-candidate-please-test.md) · [返回帖文索引](README.md) · [下一帖 →](197-re-website-and-software-translations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
