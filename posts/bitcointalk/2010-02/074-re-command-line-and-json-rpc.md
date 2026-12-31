# 回复：命令行与 JSON-RPC

> **原文标题**：Re: Command Line and JSON-RPC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-24 06:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=63.msg482#msg482> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/74/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/#6> |
| 主题帖 | 命令行与 JSON-RPC（topic 63）· [本项目中该主题帖的首帖](071-command-line-and-json-rpc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=63.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/) |

---

## 译文

**[引用 theymos 的发言（February 24, 2010, 03:07:37 AM）](https://bitcointalk.org/index.php?topic=63.msg467#msg467)**

> **[引用 satoshi 的发言（February 23, 2010, 10:15:41 PM）](https://bitcointalk.org/index.php?topic=63.msg452#msg452)**
>
> > 在 Linux 上需要安装 libgtk2.0-0
>
> 这个依赖以后会去掉吗？我宁愿不用跟 GTK 打交道。

GTK 实际上需要多少“打交道”？不就是把 “sudo apt-get install libgtk2.0-0” 装上、让几个额外的库待在那儿就行了吗？GTK 什么都不用做，只要待在那儿供 Bitcoin 加载时去链接，让 gtk-init-check 调用因为没有 GUI 而失败，然后就完事了。

它省得我们为了尽量避免链接 GTK，把所有代码都用 ifdef 切得支离破碎，还得为用 wxBase 而单独编译、单独出一个二进制文件。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: theymos on February 24, 2010, 03:07:37 AM](https://bitcointalk.org/index.php?topic=63.msg467#msg467)**

> **[Quote from: satoshi on February 23, 2010, 10:15:41 PM](https://bitcointalk.org/index.php?topic=63.msg452#msg452)**
>
> > On Linux it needs libgtk2.0-0 installed
>
> Will this requirement be removed sometime? I'd rather not have to deal with GTK.

How much "dealing with" does GTK actually require?  Is it just a matter of "sudo apt-get install libgtk2.0-0" and having some extra libraries sitting around?  GTK doesn't have to do anything, just be there for bitcoin to link to when it loads up, have the gtk-init-check call fail because no GUI present, then it's done.

It saves us butchering everything with ifdefs and a separate compile and binary to use wxBase just to try to avoid linking GTK.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=63.msg482#msg482>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/74/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Command Line and JSON-RPC", BitcoinTalk, February 24, 2010. <https://bitcointalk.org/index.php?topic=63.msg482#msg482>
- **引用译文**：中本聪：《回复：命令行与 JSON-RPC》，BitcoinTalk 论坛，2010 年 2 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/074-re-command-line-and-json-rpc.md>

---

[← 上一帖](073-re-uri-scheme-for-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](075-new-icon-logo.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
