# 回复：CryptoPP 断言错误

> **原文标题**：Re: CryptoPP Assertion Error  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-05 23:25 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=967.msg12062#msg12062> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/433/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/209/#4> |
| 主题帖 | CryptoPP 断言错误（topic 967）· [本项目中该主题帖的首帖](433-re-cryptopp-assertion-error.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=967.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/209/) |

---

## 译文

你大概可以直接把这一行注释掉

cryptopp/secblock.h:187

//assert(false);

如果可行请告诉我，并留意是否会出现内存泄漏。

它看起来是一个模板类，用来确保派生类定义自己的 allocate 和 deallocate 版本。如果问题真的出在这里，那它居然能一路撑到正式发布版才发作，就太奇怪了。多半是误报。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

You can probably just comment out the line

cryptopp/secblock.h:187

//assert(false);

Let me know if it works, and watch if it memory leaks.

It looks like a template class to make sure the derived class defines its own version of allocate and deallocate.  It would be weird if that was the actual problem and it made it all the way to release.  Probably a false alarm.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=967.msg12062#msg12062>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/433/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: CryptoPP Assertion Error", BitcoinTalk, September 5, 2010. <https://bitcointalk.org/index.php?topic=967.msg12062#msg12062>
- **引用译文**：中本聪：《回复：CryptoPP 断言错误》，BitcoinTalk 论坛，2010 年 9 月 5 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/433-re-cryptopp-assertion-error.md>

---

（已是第一帖） · [返回帖文索引](README.md) · [下一帖 →](434-re-warning-check-your-system-help-me.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
