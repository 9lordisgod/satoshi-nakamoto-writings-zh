# 回复：JSON-RPC 密码

> **原文标题**：Re: JSON-RPC password  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-22 02:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=461.msg4928#msg4928> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/254/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/#23> |
| 主题帖 | JSON-RPC 密码（topic 461）· [本项目中该主题帖的首帖](242-json-rpc-password.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=461.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/) |

---

## 译文

**[引用 gavinandresen 的发言（July 22, 2010, 01:11:26 AM）](https://bitcointalk.org/index.php?topic=461.msg4908#msg4908)**

> 待办事项：如果没有设置 rpc.user/rpc.password，就弹出对话框或者在 debug.log 里给出警告，并在其中说明该如何进行设置。

在这段 RPC 相关代码的许多上下文里，你都可以用 fprintf(stdout, 的方式向控制台打印输出，就像下面这样：

#if defined(_\_WXMSW\__) && wxUSE\_GUI

MyMessageBox("Warning: rpc password is blank, use -rpcpw=&lt;password>

", "Bitcoin", wxOK | wxICON\_EXCLAMATION);

#else

fprintf(stdout, "Warning: rpc password is blank, use -rpcpw=&lt;password>

");

#endif

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: gavinandresen on July 22, 2010, 01:11:26 AM](https://bitcointalk.org/index.php?topic=461.msg4908#msg4908)**

> TODO: dialog box or debug.log warning if no rpc.user/rpc.password is set, explaining how to set.

In many of the contexts of this RPC stuff, you can print to the console with fprintf(stdout, like this:

#if defined(_\_WXMSW\__) && wxUSE\_GUI

MyMessageBox("Warning: rpc password is blank, use -rpcpw=&lt;password>

", "Bitcoin", wxOK | wxICON\_EXCLAMATION);

#else

fprintf(stdout, "Warning: rpc password is blank, use -rpcpw=&lt;password>

");

#endif

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=461.msg4928#msg4928>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/254/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC password", BitcoinTalk, July 22, 2010. <https://bitcointalk.org/index.php?topic=461.msg4928#msg4928>
- **引用译文**：中本聪：《回复：JSON-RPC 密码》，BitcoinTalk 论坛，2010 年 7 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/254-re-json-rpc-password.md>

---

[← 上一帖](253-re-json-rpc-password.md) · [返回帖文索引](README.md) · [下一帖 →](255-re-json-rpc-password.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
