# 回复：Bitcoin 客户端与网站翻译

> **原文标题**：Re: Bitcoin client and website translation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-17 19:19 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=47.msg389#msg389> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/62/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/26/#12> |
| 主题帖 | Bitcoin 客户端与网站翻译（topic 47）· [本项目中该主题帖的首帖](048-bitcoin-client-and-website-translation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=47.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/26/) |

---

## 译文

我更新了 SVN，加入了对翻译的支持。所有可翻译的字符串都用 _("") 包起来，而且在所有平台上都使用 UTF-8。

程序运行时，它会在 EXE 所在的目录里查找这个文件：locale\&lt;langcode>\LC\_MESSAGES\bitcoin.mo

&lt;langcode> 是你的操作系统所设置语言的两位字母代码，比如 “de” 或 “nl”。

在 Linux 上，它还会查找：

/usr/share/locale/&lt;langcode>/LC\_MESSAGES/bitcoin.mo

/usr/local/share/locale/&lt;langcode>/LC\_MESSAGES/bitcoin.mo

（在 Linux 上还有其他它应该查找的标准位置吗？）

下面是一个用 poedit 制作 .po 和 .mo 文件的快速流程：

- 从 SVN 下载 Bitcoin 源代码

- 在 trunk 目录下，mkdir locale\&lt;lang>\LC\_MESSAGES

- 在 poedit 中，File->New catalog->Paths 标签页

- 点击 “New item”（新建条目）那个虚线矩形按钮

- 填入 “../../..”，务必按下回车键才能添加该路径

- 点击 OK

- 把文件保存为你刚创建的 LC\_MESSAGES 目录下的 “bitcoin.po”

- 然后它会扫描源代码，找出大约 170 个字符串

- 如果什么都没找到，检查 Catalog->Settings->Path 标签页，确认 “../../..” 已经添加

翻译完成后，请把 bitcoin.po（可编辑的目录文件）和 bitcoin.mo（程序使用的已编译数据）一起提交。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I updated the SVN with changes to support translation.  Translatable strings are all enclosed in _(""), and we're using UTF-8 on all platforms.

When the program runs, it looks in the directory of the EXE for the file: locale\&lt;langcode>\LC\_MESSAGES\bitcoin.mo

&lt;langcode> is the two letter code of the language your OS is set to, like "de" or "nl".

On Linux, it also looks for:

/usr/share/locale/&lt;langcode>/LC\_MESSAGES/bitcoin.mo

/usr/local/share/locale/&lt;langcode>/LC\_MESSAGES/bitcoin.mo

(are there other standard places it should look on linux?)

Here's a quick walkthrough using poedit to make a .po and .mo file:

- Download the bitcoin sourcecode from SVN

- In the trunk directory, mkdir locale\&lt;lang>\LC\_MESSAGES

- In poedit, File->New catalog->Paths tab

- Click the "New item" dotted rectangle button

- Put "../../.." and MAKE SURE TO PRESS ENTER to add the path

- Click OK

- Save the file as "bitcoin.po" in the LC\_MESSAGES directory you made

- It should then scan the sourcecode and find about 170 strings

- If it didn't find anything, check Catalog->Settings->Path tab, make sure the "../../.." was added

When you're done translating, commit both bitcoin.po (the editable catalog file) and bitcoin.mo (compiled data used by the program).

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=47.msg389#msg389>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/62/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin client and website translation", BitcoinTalk, February 17, 2010. <https://bitcointalk.org/index.php?topic=47.msg389#msg389>
- **引用译文**：中本聪：《回复：Bitcoin 客户端与网站翻译》，BitcoinTalk 论坛，2010 年 2 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/062-re-bitcoin-client-and-website-translation.md>

---

[← 上一帖](061-re-proof-of-work-difficulty-increasing.md) · [返回帖文索引](README.md) · [下一帖 →](063-re-number-of-connections.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
