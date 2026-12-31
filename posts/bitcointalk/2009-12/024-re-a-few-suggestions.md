# 回复：几点建议

> **原文标题**：Re: A few suggestions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-12-15 20:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=12.msg70#msg70> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/24/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/#24> |
| 主题帖 | 几点建议（topic 12）· [本项目中该主题帖的首帖](015-re-a-few-suggestions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=12.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/) |

---

## 译文

**[引用 madhatter2 的发言（December 15, 2009, 05:21:09 AM）](https://bitcointalk.org/index.php?topic=12.msg68#msg68)**

> 在最新版的 Ubuntu Linux 上也抛出了一样的 std::string 问题。

那一定是你构建或配置 wxWidgets 的方式有什么不一样。

你在 wxWidgets 的 "configure" 脚本上用了哪些选项？我用的选项都写在 build-unix.txt 里。

**引用**

> 有个问题：怎么启用 debug.log？我试过停掉 bitcoin，touch 一下 ~/.bitcoin/debug.log，再启动 bitcoin。它似乎从来不往文件里写东西。我是不是漏掉了什么？

从没听说过这种事。debug.log 里有什么内容吗？既然你 touch 过这个文件，那听起来里面应该有点东西。程序对这个文件有写权限吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: madhatter2 on December 15, 2009, 05:21:09 AM](https://bitcointalk.org/index.php?topic=12.msg68#msg68)**

> It is also throwing the same std::string issue on the latest version of Ubuntu Linux.

Then it must be something you're doing differently with building or configuring wxWidgets.

What options did you use on the wxWidgets "configure" script?  The options I used are in build-unix.txt.

**Quote**

> One question: how do I enable the debug.log? I have tried stopping bitcoin and touching ~/.bitcoin/debug.log and starting bitcoin again. It never seems to write to the file. Am I missing something?

Never heard of that happening.  Is there anything in debug.log?  If you touched the file, that sounds like something is there.  Does the program have write access to the file?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=12.msg70#msg70>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/24/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A few suggestions", BitcoinTalk, December 15, 2009. <https://bitcointalk.org/index.php?topic=12.msg70#msg70>
- **引用译文**：中本聪：《回复：几点建议》，BitcoinTalk 论坛，2009 年 12 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-12/024-re-a-few-suggestions.md>

---

[← 上一帖](023-re-a-few-suggestions.md) · [返回帖文索引](README.md) · [下一帖 →](025-bitcoin-0-2-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
