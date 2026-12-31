# 回复：JSON-RPC 密码

> **原文标题**：Re: JSON-RPC password  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-19 16:20 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=461.msg4268#msg4268> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/248/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/#8> |
| 主题帖 | JSON-RPC 密码（topic 461）· [本项目中该主题帖的首帖](242-json-rpc-password.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=461.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/) |

---

## 译文

就是把一个设置文件放进 ~/.bitcoin 目录，这听起来更好。在“未设置密码”的警告里，可以告诉你文件在哪里、该怎么做。

现在最流行、最常见的设置文件格式是什么？

HTTP 基本认证（HTTP basic authentication）也值得考虑。不过实际用起来，对 Web 开发者来说，琢磨怎么通过 HTTP 或 JSON-RPC 封装层里的某个额外参数来指定密码，比直接往参数列表开头塞一个额外参数要更费事。你觉得呢？HTTP 基本认证能给我们带来什么额外好处吗？把它从参数列表挪走，结果却还是得在一个更晦涩的地方指定它，我不确定这是不是净收益。

**[引用 gavinandresen 的发言（July 19, 2010, 12:02:39 PM）](https://bitcointalk.org/index.php?topic=461.msg4215#msg4215)**

> 我有一阵子没搞明白，因为密码在命令行里放在“最后”，但在 JSON-RPC 参数列表里却放在“最前”。我同意从文件里读取命令行密码会更方便、也更安全。

你这么一说把我也给搞糊涂了，你是什么意思？我是不是无意中做了什么？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

So you drop a settings file in the ~/.bitcoin directory, that sounds better.  In the "no password is set" warning, it could tell you where the file is and what to do.

What is the most popular and common settings file format?

HTTP basic authentication should be considered.  In actual practice though, it's more work for web developers to figure out how to specify the password through some extra parameter in the HTTP or JSON-RPC wrapper than to just stick an extra parameter at the beginning of the parameter list.  What do you think?  Does HTTP basic authentication get us any additional benefits?  Moving it off the parameter list but then you still have to specific it in a more esoteric place I'm not sure is a net win.

**[Quote from: gavinandresen on July 19, 2010, 12:02:39 PM](https://bitcointalk.org/index.php?topic=461.msg4215#msg4215)**

> I was confused for a bit because the password is given LAST on the command line, but FIRST in the JSON-RPC params list.  I agree that reading the command-line password from a file would be more convenient and more secure.

You're also confusing me, what do you mean?  Did I do something unintended?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=461.msg4268#msg4268>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/248/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC password", BitcoinTalk, July 19, 2010. <https://bitcointalk.org/index.php?topic=461.msg4268#msg4268>
- **引用译文**：中本聪：《回复：JSON-RPC 密码》，BitcoinTalk 论坛，2010 年 7 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/248-re-json-rpc-password.md>

---

[← 上一帖](247-warning-don-t-use-server-or-bitcoind-where-you.md) · [返回帖文索引](README.md) · [下一帖 →](249-re-they-want-to-delete-the-wikipedia-article.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
