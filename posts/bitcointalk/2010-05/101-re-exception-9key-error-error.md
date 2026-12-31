# 回复：Exception: 9key_error 错误

> **原文标题**：Re: Exception: 9key_error error  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-16 22:53 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=135.msg1133#msg1133> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/101/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/52/#2> |
| 主题帖 | Exception: 9key_error 错误（topic 135）· [本项目中该主题帖的首帖](101-re-exception-9key-error-error.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=135.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/52/) |

---

## 译文

是每次运行都会发生，还是只在某个随机时刻发生过一次？

我以前从没见过它失败。这是对 OpenSSL 的一次调用，我原以为它绝不会失败，但还是在那里加了错误检查以防万一。我想象不出它怎么会失败。也许是内存耗尽吧。

代码是这样的：

key.h 中的代码：

EC\_KEY* pkey;

pkey = EC\_KEY\_new\_by\_curve\_name(NID\_secp256k1);

if (pkey == NULL)

throw key\_error("CKey::CKey() : EC\_KEY\_new\_by\_curve\_name failed");

NID\_secp256k1 是一个常量。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Does it happen every time you run it, or just happened once at some random time?

I've never seen that fail before.  It's a call to OpenSSL that I assumed would never fail, but I put an error check there just in case.  I can't imagine how it would fail.  Out of memory maybe.

The code is:

key.h:

EC\_KEY* pkey;

pkey = EC\_KEY\_new\_by\_curve\_name(NID\_secp256k1);

if (pkey == NULL)

throw key\_error("CKey::CKey() : EC\_KEY\_new\_by\_curve\_name failed");

NID\_secp256k1 is a constant.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=135.msg1133#msg1133>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/101/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Exception: 9key_error error", BitcoinTalk, May 16, 2010. <https://bitcointalk.org/index.php?topic=135.msg1133#msg1133>
- **引用译文**：中本聪：《回复：Exception: 9key_error 错误》，BitcoinTalk 论坛，2010 年 5 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/101-re-exception-9key-error-error.md>

---

[← 上一帖](100-re-uri-scheme-for-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](102-re-removing-bitcoin-addresses.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
