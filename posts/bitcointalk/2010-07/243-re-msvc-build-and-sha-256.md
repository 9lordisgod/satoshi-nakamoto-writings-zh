# 回复：MSVC 构建与 SHA-256

> **原文标题**：Re: MSVC build & SHA-256  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-18 21:24 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=453.msg4068#msg4068> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/243/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/120/#2> |
| 主题帖 | MSVC 构建与 SHA-256（topic 453）· [本项目中该主题帖的首帖](243-re-msvc-build-and-sha-256.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=453.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/120/) |

---

## 译文

OpenSSL 没有任何接口可以只做 SHA256 里底层原始区块哈希那一步。SHA256 一开始就要把你的数据包装进一个特殊格式的缓冲区。如果像我们这样只哈希一两个区块，架设缓冲区所花的时间会比实际哈希慢上一个数量级。它的设计意图是在你哈希几 KB 或几 MB 数据时把这份时间摊薄掉。在 BitcoinMiner 里，我们把缓冲区格式化一次，然后一直重复使用。

如果你能找到比我们现有的更快的 SHA256 代码（在 MinGW/GCC 下），那就再好不过了！（不过，要记着许可证的事）我们现在用的这个是我试过的唯一一个，所以改进的空间还很大。

我两年多前写它的时候，SHA1 的实现正热火朝天，SHA256 却几乎没人关注。这么长的时间，足够他们搞出更好的东西了。当时 SHA256 比最快的 SHA1 慢的程度，超出了我认为应有的水平。SHA256 显然就该比 SHA1 慢一定的幅度，但不该慢到我看到的那个地步。

（希望你不介意我改了你的帖子标题，SHA-256 优化是件重要的事，我却老是忘记去管它）

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

OpenSSL doesn't have any interface for doing just the low level raw block hash part of SHA256.  SHA256 begins by wrapping your data in a specially formatted buffer.  Setting up the buffer takes an order of magnitude longer than the actual hashing if you're only hashing one or two blocks like we do.  It's intended that the time is amortised if you were hashing many KB or MB of data.  In BitcoinMiner, we format the buffer once and keep reusing it.

If you can find SHA256 code that's faster (with MinGW/GCC) than what we've got, that would be really great!  (although, keep licensing in mind)  The one we have is the only one I tried, so there's significant chance for improvement.

When I wrote it more than 2 years ago, there were screaming hot SHA1 implementations but minimal attention to SHA256.  That's a lot of time for them to come up with better stuff.  SHA256 was a lot slower than the fastest SHA1 at the time than I thought it should be.  Obviously SHA256 should be slower than SHA1 by a certain amount, but not by as much as I saw.

(hope you don't mind I renamed your thread, SHA-256 optimisation is something important that I keep forgetting about)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=453.msg4068#msg4068>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/243/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: MSVC build & SHA-256", BitcoinTalk, July 18, 2010. <https://bitcointalk.org/index.php?topic=453.msg4068#msg4068>
- **引用译文**：中本聪：《回复：MSVC 构建与 SHA-256》，BitcoinTalk 论坛，2010 年 7 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/243-re-msvc-build-and-sha-256.md>

---

[← 上一帖](242-json-rpc-password.md) · [返回帖文索引](README.md) · [下一帖 →](244-re-nenolod-the-guy-that-wants-to-prove-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
