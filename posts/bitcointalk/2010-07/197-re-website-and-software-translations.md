# 回复：网站与软件翻译

> **原文标题**：Re: Website and software translations  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-15 18:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=151.msg3242#msg3242> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/197/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/56/#38> |
| 主题帖 | 网站翻译（topic 151）· [本项目中该主题帖的首帖](../2010-05/111-re-website-translations.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=151.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/56/) |

---

## 译文

我上传了一份针对 0.3.1 的更新版 bitcoin.po，附在这条消息里：

[http://bitcointalk.org/index.php?topic=151.msg1259#msg1259](http://bitcointalk.org/index.php?topic=151.msg1259#msg1259)

如果你要开始一个新的翻译，请使用这份文件。

如果你已经有 po 文件，poedit 可以更新它。

- 从开发论坛帖出的 0.3.1 候选版本里拿到 src 目录，用哪个版本都行：

[http://bitcointalk.org/index.php?topic=383.0](http://bitcointalk.org/index.php?topic=383.0)

- 在 src 下面建一个子目录：locale/??/LC\_MESSAGES

（?? 其实可以随便取，"en" 或你的语言的两位字母代码）

- 把你的 .po 文件放进去

- 用 poedit 打开它

- 在 poedit 里，Catalog->Update from sources（从源文件更新）

关键是，包含源文件的 src 目录必须正好位于 .po 文件上方 3 级目录处。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I uploaded an updated bitcoin.po for 0.3.1 attached to this message:

[http://bitcointalk.org/index.php?topic=151.msg1259#msg1259](http://bitcointalk.org/index.php?topic=151.msg1259#msg1259)

please use it if you're starting a new translation.

If you already have a po file, poedit can update it.

- Get the src directory from the 0.3.1 release candidate posted in the development forum, any version will do:

[http://bitcointalk.org/index.php?topic=383.0](http://bitcointalk.org/index.php?topic=383.0)

- Make a subdirectory under src: locale/??/LC\_MESSAGES

(?? could be anything really, "en" or your language 2-letter code)

- Put your .po file there

- Open it with poedit

- In poedit, Catalog->Update from sources

The key is that the src directory with the sourcefiles needs to be 3 directories up from the .po file.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=151.msg3242#msg3242>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/197/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Website and software translations", BitcoinTalk, July 15, 2010. <https://bitcointalk.org/index.php?topic=151.msg3242#msg3242>
- **引用译文**：中本聪：《回复：网站与软件翻译》，BitcoinTalk 论坛，2010 年 7 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/197-re-website-and-software-translations.md>

---

[← 上一帖](196-re-website-and-software-translations.md) · [返回帖文索引](README.md) · [下一帖 →](198-re-website-and-software-translations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
