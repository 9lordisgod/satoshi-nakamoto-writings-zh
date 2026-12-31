# 回复：源代码文档

> **原文标题**：Re: Source code documentation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-16 17:15 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=393.msg3534#msg3534> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/219/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/108/#6> |
| 主题帖 | 源代码文档（topic 393）· [本项目中该主题帖的首帖](215-re-source-code-documentation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=393.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/108/) |

---

## 译文

它在 init.cpp 里。

这是一个 wxWidgets 应用，所以它没有 main() 函数。过不了多久可能就有了，因为我已经很接近让 bitcoind 在不依赖 wxBase 的情况下构建了。（到时候会在 init.cpp 里）

抱歉我把文件名选成了 "main.cpp"，当时另一个可能的名字是 "core.cpp"。现在再改已经太晚了。不过我还是更喜欢 main.cpp。

我们仍然非常需要一些示例代码，来展示使用 JSON-RPC 函数的推荐方式，比如在典型的店面网站上实现一个基本的账户系统：用 getreceivedbylabel、以用户名作为标签，当账户已保存的比特币地址被用过之后，就换用一个新地址。我在论坛的某个地方贴过一段示例代码片段。（搜索 getreceivedbylabel 或 getnewaddress）示例代码可以做成一个再普通不过的银行网站，可以存款、可以付款。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's in init.cpp.

It's a wxWidgets app, so it doesn't have a main() function.  It may in a little while, since I'm pretty close to making bitcoind build w/o wxBase.  (it'll be in init.cpp)

Sorry about my choice of the filename "main.cpp", another possible name would have been "core.cpp".  It's much too late to change.  I still prefer main.cpp.

We're still in great need of sample code showing the recommended way to use the JSON-RPC functions, like for a basic account system on a typical storefront website.  Using getreceivedbylabel using the username as the label, changing to a new bitcoin address once the stored one for that account gets used.  I posted a sample code fragment on the forum somewhere.  (search on getreceivedbylabel or getnewaddress)  The sample code could be a plain vanilla bank site where you can deposit and send payments.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=393.msg3534#msg3534>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/219/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Source code documentation", BitcoinTalk, July 16, 2010. <https://bitcointalk.org/index.php?topic=393.msg3534#msg3534>
- **引用译文**：中本聪：《回复：源代码文档》，BitcoinTalk 论坛，2010 年 7 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/219-re-source-code-documentation.md>

---

[← 上一帖](218-re-proof-of-work-difficulty-increasing.md) · [返回帖文索引](README.md) · [下一帖 →](220-re-0-3-1-release-candidate-please-test.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
