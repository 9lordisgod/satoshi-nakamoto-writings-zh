# 回复：比特币与缓冲区溢出攻击

> **原文标题**：Re: Bitcoin and buffer overflow attacks  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-11 13:32 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2208.msg29165#msg29165> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/540/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/258/#5> |
| 主题帖 | 比特币与缓冲区溢出攻击（topic 2208）· [本项目中该主题帖的首帖](540-re-bitcoin-and-buffer-overflow-attacks.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2208.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/258/) |

---

## 译文

**[引用 da2ce7 的发言（December 11, 2010, 05:49:22 AM）](https://bitcointalk.org/index.php?topic=2208.msg29095#msg29095)**

> 直接按 IP 地址转账，看起来是一个显而易见的攻击面。

前提是你能找到开了这个功能的人。它默认是禁用的。

**[引用 witchspace 的发言（December 11, 2010, 09:59:40 AM）](https://bitcointalk.org/index.php?topic=2208.msg29124#msg29124)**

> 没有办法绝对确定不存在缓冲区溢出攻击。不过，如果用一种因为会检查数组下标从而没有缓冲区溢出问题的语言（Python、Java、C# 等）来实现客户端，会有所帮助。

整个客户端用的都是 STL，几乎没有缓冲区。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: da2ce7 on December 11, 2010, 05:49:22 AM](https://bitcointalk.org/index.php?topic=2208.msg29095#msg29095)**

> direct to IP address transfers seems like a obvious surface area to attack.

If you ever find anyone who turned it on.  It's disabled by default.

**[Quote from: witchspace on December 11, 2010, 09:59:40 AM](https://bitcointalk.org/index.php?topic=2208.msg29124#msg29124)**

> There is no way to be absolutely sure that there are no buffer overflow attacks. Although it would help to implement the client in a language that doesn't have buffer overflows because it checks array indices (Python, Java, C#, ...).

It's all STL.  There are almost no buffers.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2208.msg29165#msg29165>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/540/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin and buffer overflow attacks", BitcoinTalk, December 11, 2010. <https://bitcointalk.org/index.php?topic=2208.msg29165#msg29165>
- **引用译文**：中本聪：《回复：比特币与缓冲区溢出攻击》，BitcoinTalk 论坛，2010 年 12 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/540-re-bitcoin-and-buffer-overflow-attacks.md>

---

[← 上一帖](539-re-bitdns-and-generalizing-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](541-re-minimalistic-bitcoin-client-on-d-language.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
