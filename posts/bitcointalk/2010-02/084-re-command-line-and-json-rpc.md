# 回复：命令行与 JSON-RPC

> **原文标题**：Re: Command Line and JSON-RPC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-26 23:48 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=63.msg562#msg562> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/84/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/#18> |
| 主题帖 | 命令行与 JSON-RPC（topic 63）· [本项目中该主题帖的首帖](071-command-line-and-json-rpc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=63.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/) |

---

## 译文

你用的是 wxWidgets 2.9.0 吗？我建议不要用 2.9.0 以外的任何版本。

看来是 wx 的头文件（arrstr.h）里引用到了 wxBase 之外的某个东西。

从 bitcoin 的 makefile 里去掉 -D\_\_WXDEBUG\__ 应该就能解决。

如果这样不行、而你只是想让它跑起来，可以编辑 wxWidgets 的 include/wx/arrstr.h 第 167 行，把 wxASSERT\_MSG 注释掉。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Are you using wxWidgets 2.9.0?  I don't recommend using anything other than 2.9.0.

It looks like they've got a reference in the wx headers (arrstr.h) to something outside of wxBase.

Removing -D\_\_WXDEBUG\__ from bitcoin's makefile would probably solve it.

If that doesn't work and you just want to get it working, you could edit wxWidgets include/wx/arrstr.h, line 167 and comment out the wxASSERT\_MSG.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=63.msg562#msg562>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/84/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Command Line and JSON-RPC", BitcoinTalk, February 26, 2010. <https://bitcointalk.org/index.php?topic=63.msg562#msg562>
- **引用译文**：中本聪：《回复：命令行与 JSON-RPC》，BitcoinTalk 论坛，2010 年 2 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/084-re-command-line-and-json-rpc.md>

---

[← 上一帖](083-re-new-icon-logo.md) · [返回帖文索引](README.md) · [下一帖 →](085-re-new-icon-logo.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
