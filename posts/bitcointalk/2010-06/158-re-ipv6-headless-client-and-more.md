# 回复：IPv6、无界面客户端等

> **原文标题**：Re: IPv6, headless client, and more  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-27 13:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=218.msg1828#msg1828> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/158/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/77/#5> |
| 主题帖 | IPv6、无界面客户端等（topic 218）· [本项目中该主题帖的首帖](158-re-ipv6-headless-client-and-more.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=218.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/77/) |

---

## 译文

欢迎，Harry。

我倒没想过会有人不先用 bitcoin、一上来就直接用 bitcoind。我想就目前而言，这个主题帖就充当教程吧。

到目前为止，bitcoind 的重点更多是放在为网站提供后端支持上。有人提出需求，希望加上一些便于管理无界面生成节点的功能，比如 listgenerated。眼下你可以在 debug.log 文件里 grep "generated" 和 "hashmeter" 来获得一些反馈。生成的区块要过大约 24 小时才会计入你的余额。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Welcome, Harry.

I hadn't thought about starting out using bitcoind without using bitcoin first.  I guess for now, this thread serves as the tutorial.

The focus for bitcoind so far has been more on backend support for websites.  There's demand for things that would be nice for adminning headless generators like listgenerated.  For the moment, you can grep the debug.log file for "generated" and "hashmeter" for some feedback.  Generated blocks take about 24 hours before they're credited to your balance.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=218.msg1828#msg1828>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/158/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: IPv6, headless client, and more", BitcoinTalk, June 27, 2010. <https://bitcointalk.org/index.php?topic=218.msg1828#msg1828>
- **引用译文**：中本聪：《回复：IPv6、无界面客户端等》，BitcoinTalk 论坛，2010 年 6 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/158-re-ipv6-headless-client-and-more.md>

---

[← 上一帖](157-re-beta.md) · [返回帖文索引](README.md) · [下一帖 →](159-re-1-3-almost-ready.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
