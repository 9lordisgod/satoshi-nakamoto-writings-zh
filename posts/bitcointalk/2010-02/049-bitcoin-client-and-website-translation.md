# Bitcoin 客户端与网站翻译

> **原文标题**：Bitcoin client and website translation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-08 16:10 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=47.msg283#msg283> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/49/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/26/#3> |
| 主题帖 | Bitcoin 客户端与网站翻译（topic 47）· [本项目中该主题帖的首帖](048-bitcoin-client-and-website-translation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=47.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/26/) |

---

## 译文

让单个二进制文件搭配多个 .mo 文件要容易得多。搞出一大堆构建变体，维护工作量太大了。一旦软件层面的支持实现，任何人都可以贡献翻译。

wxWidgets 采用 gettext 标准。你用 gettext 工具或 poedit 之类的软件，通过扫描源文件提取字符串来创建 .po 文件，把翻译编辑进去，再把它编译成 .mo 文件。程序在运行时加载 .mo 文件，给所有字符串换上一层“皮肤”。给现有程序添加 .mo 文件就能加入更多语言，不需要重新编译程序。

在 Windows 上，.mo 文件放在 EXE 所在目录下的 lang 子目录里。

我现在正在做 JSON-RPC 和命令行支持，等做完这些，我希望接下来就做这件事。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's much easier to have a single binary and multiple .mo files.  It's too much maintenance work to have lots of build variations.  Once the software support is implemented, anyone could contribute translations.

wxWidgets uses the gettext standard.  You use the gettext tools or something like poedit to create a .po file by scanning the sourcefiles for strings and editing the translations into the .po file, then compile it into a .mo file.  The program loads the .mo file at runtime and reskins all the strings.  Additional languages can be added to an existing program by adding .mo files without recompiling the program.

On Windows, the .mo files would go in a lang subdirectory in the directory where the EXE is located.

Right now I'm working on JSON-RPC and command line support, but when I'm finished with that I hope to do this next.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=47.msg283#msg283>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/49/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin client and website translation", BitcoinTalk, February 8, 2010. <https://bitcointalk.org/index.php?topic=47.msg283#msg283>
- **引用译文**：中本聪：《Bitcoin 客户端与网站翻译》，BitcoinTalk 论坛，2010 年 2 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/049-bitcoin-client-and-website-translation.md>

---

[← 上一帖](048-bitcoin-client-and-website-translation.md) · [返回帖文索引](README.md) · [下一帖 →](050-re-simple-to-implement-feature-requests.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
