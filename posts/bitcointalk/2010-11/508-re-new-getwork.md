# 回复：新的 getwork

> **原文标题**：Re: New getwork  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-23 20:55 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1901.msg23891#msg23891> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/508/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/246/#5> |
| 主题帖 | 新的 getwork（topic 1901）· [本项目中该主题帖的首帖](507-new-getwork.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1901.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/246/) |

---

## 译文

它并不是能直接拿来替换的版本。我想把接口稍微清理一下。要适配它只需要几处改动。

ScanHash_ 函数不会被去掉。顺便说一句，这个接口的设计就是为了对应那个函数的参数（midstate、data、hash1）。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's not an exact drop-in replacement.  I wanted to clean up the interface a little.  It only requires a few changes.

ScanHash_ functions aren't going away.  BTW, the interface of this is designed to mirror the parameters of that (midstate, data, hash1).

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1901.msg23891#msg23891>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/508/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: New getwork", BitcoinTalk, November 23, 2010. <https://bitcointalk.org/index.php?topic=1901.msg23891#msg23891>
- **引用译文**：中本聪：《回复：新的 getwork》，BitcoinTalk 论坛，2010 年 11 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/508-re-new-getwork.md>

---

[← 上一帖](507-new-getwork.md) · [返回帖文索引](README.md) · [下一帖 →](509-re-new-getwork.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
