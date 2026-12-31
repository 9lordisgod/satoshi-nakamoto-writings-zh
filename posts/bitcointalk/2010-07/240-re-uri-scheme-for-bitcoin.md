# 回复：比特币的 URI 方案

> **原文标题**：Re: URI-scheme for bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-18 16:06 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=55.msg4008#msg4008> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/240/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/30/#18> |
| 主题帖 | 比特币的 URI 方案（topic 55）· [本项目中该主题帖的首帖](../2010-02/073-re-uri-scheme-for-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=55.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/30/) |

---

## 译文

**[引用 lachesis 的发言（June 16, 2010, 06:14:05 AM）](https://bitcointalk.org/index.php?topic=55.msg1597#msg1597)**

> 我觉得你误解了这个问题所在。我的浏览器永远都能访问 127.0.0.1（除非 IE 设置很古怪，或者中了病毒）。我把地址输进 URL 栏或者点一个链接，它都能正常工作。然而，Javascript 是没法完成跨域的 POST 请求的（或者同一域名的不同端口之间）。

我原来也是这么想的。

**[引用 sirius-m 的发言（June 16, 2010, 08:26:14 AM）](https://bitcointalk.org/index.php?topic=55.msg1598#msg1598)**

> 对，我想说的是跨域的 javascript 调用是被禁止的，所以不在 127.0.0.1 上的 javascript 无法调用 127.0.0.1。现在想起来，要是浏览器允许恶意的跨域 javascript 去改别人的 Facebook 页面之类的东西，那还挺滑稽的。

现在我听到有人报告说，javascript 确实有可能向 127.0.0.1 发出跨域 POST 请求。不是向别的域，就是专门针对这一个。真是太“好”了……

如果情况属实，那就不要在用来上网浏览的系统上使用 -server 开关或 bitcoind。

我这就开始动手加密码字段。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: lachesis on June 16, 2010, 06:14:05 AM](https://bitcointalk.org/index.php?topic=55.msg1597#msg1597)**

> I think you're misunderstanding the issue. My browser will always be able to go to 127.0.0.1 (barring some strange IE settings or a virus). If I type the address into the URL bar or click a link, it will work fine. However, it isn't possible to use Javascript to complete POST requests between domains (or ports on the same domain).

That's what I thought too.

**[Quote from: sirius-m on June 16, 2010, 08:26:14 AM](https://bitcointalk.org/index.php?topic=55.msg1598#msg1598)**

> Yeah, I meant to say that cross-domain javascript calls are forbidden, so you can't call 127.0.0.1 from a javascript that doesn't reside in 127.0.0.1. Come to think of it, it would be quite funny if browsers allowed malicious cross-domain javascript to change people's Facebook pages etc.

Now I'm hearing a report that it IS possible for javascript to do a cross-domain POST request to 127.0.0.1.  Not other domains, but just specifically to that one.  Great...

If this is the case, then do not use the -server switch or bitcoind on a system where you do web browsing.

I'll get started on adding the password field.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=55.msg4008#msg4008>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/240/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: URI-scheme for bitcoin", BitcoinTalk, July 18, 2010. <https://bitcointalk.org/index.php?topic=55.msg4008#msg4008>
- **引用译文**：中本聪：《回复：比特币的 URI 方案》，BitcoinTalk 论坛，2010 年 7 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/240-re-uri-scheme-for-bitcoin.md>

---

[← 上一帖](239-re-source-code-documentation.md) · [返回帖文索引](README.md) · [下一帖 →](241-re-bitcoin-0-3-2-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
