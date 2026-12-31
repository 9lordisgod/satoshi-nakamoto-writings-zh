# 回复：为 libcrypto 出问题的人准备的 Linux x86_64 静态二进制文件

> **原文标题**：Re: Static Linux x86_64 bins for those having libcrypto troubles  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-15 14:33 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=326.msg3157#msg3157> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/191/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/97/#6> |
| 主题帖 | 为 libcrypto 出问题的人准备的 Linux x86_64 静态二进制文件（topic 326）· [本项目中该主题帖的首帖](191-re-static-linux-x86-64-bins-for-those-having.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=326.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/97/) |

---

## 译文

我们甚至没有指定要链接 glibcxx\_3.4.11，所以一定是 gcc 在幕后自动链接了它。应该有某个编译器开关，能让它把这个库静态链接（static link）进去。我不确定这样会有什么许可证方面的问题。一般来说，编译器相关的东西都是完全可以再分发的。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

We don't even specify linking glibcxx\_3.4.11, so gcc must automatically link it behind the scenes.  There's probably a compiler switch that would tell it to static link it.  I'm not sure what the licensing issues would be.  Typically, compiler stuff is fully redistributable.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=326.msg3157#msg3157>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/191/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Static Linux x86_64 bins for those having libcrypto troubles", BitcoinTalk, July 15, 2010. <https://bitcointalk.org/index.php?topic=326.msg3157#msg3157>
- **引用译文**：中本聪：《回复：为 libcrypto 出问题的人准备的 Linux x86_64 静态二进制文件》，BitcoinTalk 论坛，2010 年 7 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/191-re-static-linux-x86-64-bins-for-those-having.md>

---

[← 上一帖](190-re-runtime-error.md) · [返回帖文索引](README.md) · [下一帖 →](192-re-resource-hog.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
