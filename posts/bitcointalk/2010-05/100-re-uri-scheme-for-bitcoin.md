# 回复：比特币的 URI 方案

> **原文标题**：Re: URI-scheme for bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-16 22:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=55.msg1132#msg1132> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/100/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/30/#11> |
| 主题帖 | 比特币的 URI 方案（topic 55）· [本项目中该主题帖的首帖](../2010-02/073-re-uri-scheme-for-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=55.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/30/) |

---

## 译文

**[引用 Karmicads 的发言（May 01, 2010, 06:06:53 AM）](https://bitcointalk.org/index.php?topic=55.msg1038#msg1038)**

> freenet 的 URI 是这样的：
>
> [http://127.0.0.1:8888/USK@oshw3DxmJUt7q4ThF4dCez5IXbc9hCGcv0VuwLRCmeQ,ckeXv20F1gBzkqssB4RXHZ2nB1YRT8Pb8KYZk8wj-bs,AQACAAE/occamsrazor/6/f.pdf](http://127.0.0.1:8888/USK@oshw3DxmJUt7q4ThF4dCez5IXbc9hCGcv0VuwLRCmeQ,ckeXv20F1gBzkqssB4RXHZ2nB1YRT8Pb8KYZk8wj-bs,AQACAAE/occamsrazor/6/f.pdf)

你看，我们完全可以轻松照搬同样的方式，比如：

[http://127.0.0.1:8330/?to=](http://127.0.0.1:8330/?to=)&lt;bitcoinaddress>;amount=&lt;amount>

Bitcoin 可以在本地回环上应答 8330 端口，就像它在 8332 端口上应答 JSON-RPC 一样。它会给出一个 HTTP 应答。

**[引用 DataWraith 的发言（May 02, 2010, 11:13:09 AM）](https://bitcointalk.org/index.php?topic=55.msg1045#msg1045)**

> 依我之见，比特币链接更应该类似 mailto:，而不是 magnet:。

我觉得可以做到。

虽然让 Bitcoin 在 HTTP 应答里直接把事情办完——向用户呈现 HTML 界面——是可行的，但作为用户，我会怀疑是不是有网站想骗我，还是我真的在与自己的 Bitcoin 服务器对话。

HTTP 应答可以只是一段 HTML，带上等效于后退按钮的 JavaScript，把用户送回原来的页面。然后 Bitcoin 会弹出发送比特币（Send Bitcoins）对话框，目标比特币地址和金额都已填好。用起来就和 mailto: 链接一样——弹出一封已填好地址的新邮件。

127.0.0.1 回环对这台机器上的任何用户都可访问，没有按用户隔离，但这不要紧，因为它只提供在对话框里预填各字段这个便利功能。你仍然得按发送按钮。我们得确保发送按钮不处于选中状态，这样它就不会在你正敲入空格或回车时跳到前台来。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Karmicads on May 01, 2010, 06:06:53 AM](https://bitcointalk.org/index.php?topic=55.msg1038#msg1038)**

> A freenet URI is like this:
>
> [http://127.0.0.1:8888/USK@oshw3DxmJUt7q4ThF4dCez5IXbc9hCGcv0VuwLRCmeQ,ckeXv20F1gBzkqssB4RXHZ2nB1YRT8Pb8KYZk8wj-bs,AQACAAE/occamsrazor/6/f.pdf](http://127.0.0.1:8888/USK@oshw3DxmJUt7q4ThF4dCez5IXbc9hCGcv0VuwLRCmeQ,ckeXv20F1gBzkqssB4RXHZ2nB1YRT8Pb8KYZk8wj-bs,AQACAAE/occamsrazor/6/f.pdf)

There you go, we could easily do it the same way, like:

[http://127.0.0.1:8330/?to=](http://127.0.0.1:8330/?to=)&lt;bitcoinaddress>;amount=&lt;amount>

Bitcoin can answer port 8330 on local loopback just as it does for JSON-RPC on 8332.  It would give an HTTP answer.

**[Quote from: DataWraith on May 02, 2010, 11:13:09 AM](https://bitcointalk.org/index.php?topic=55.msg1045#msg1045)**

> A bitcoin-link should be more like mailto: than magnet: IMHO.

I think we can do that.

Although it would be possible for Bitcoin to take care of business in the HTTP response by presenting HTML UI to the user, as a user I would wonder if some website is trying to trick me or if I'm really talking to my own Bitcoin server.

The HTTP response could simply be HTML with the JavaScript equivalent of the back button, sending it back to the page.  Bitcoin then pops up the Send Bitcoins dialog with the destination bitcoin address and amount already filled in.  It would work just like a mailto: link that pops up a new email with the address filled in.

127.0.0.1 loopback is accessible by any user on the machine, it doesn't have per-user separation, but it's OK because it would only serve the convenience function of pre-filling the fields in a dialog.  You'd still have to press Send.  We'd have to make sure the Send button is not selected so it couldn't jump into the foreground while you're typing a space or enter.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=55.msg1132#msg1132>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/100/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: URI-scheme for bitcoin", BitcoinTalk, May 16, 2010. <https://bitcointalk.org/index.php?topic=55.msg1132#msg1132>
- **引用译文**：中本聪：《回复：比特币的 URI 方案》，BitcoinTalk 论坛，2010 年 5 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/100-re-uri-scheme-for-bitcoin.md>

---

[← 上一帖](099-re-for-a-website-taking-payments-with-bitcoins.md) · [返回帖文索引](README.md) · [下一帖 →](101-re-exception-9key-error-error.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
