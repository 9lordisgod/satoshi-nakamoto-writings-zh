# 回复：0.3.8 里比特币生成坏了吗？

> **原文标题**：Re: bitcoin generation broken in 0.3.8?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-09 18:50 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=753.msg8388#msg8388> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/331/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/170/#29> |
| 主题帖 | 0.3.8 里比特币生成坏了吗？（topic 753）· [本项目中该主题帖的首帖](331-re-bitcoin-generation-broken-in-0-3-8.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=753.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/170/) |

---

## 译文

我发现 SSE2 只带来了 2% 的轻微提速，似乎不值得为此牺牲兼容性。我当时想采取更稳妥的方案。

在我看来，Crypto++ 不像是在运行时决定是否使用 SSE2。有一处它检测 SSE2 是为了决定某个块数参数，但 SSE2 相关的东西在编译期全是 #ifdef，我看不出它怎么会在运行时切换。也许我没找对地方。

我们是不是该在所有 makefile 里都启用 SSE2？看来必须如此，以防有人用 64 位编译。

我会重新编译 Linux 0.3.8 发布版中的 64 位部分。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I found that SSE2 only added a slight 2% speedup, which didn't seem worth the incompatibility.  I was trying to take the safer option.

It doesn't look to me like Crypto++ could be deciding whether to use SSE2 at runtime.  There's one place where it detects SSE2 for deciding some block count parameter, but the SSE2 stuff is all #ifdef at compile time and I can't see how that would switch at runtime.  Maybe I'm not looking in the right place.

Should we enable SSE2 in all the makefiles?  It seems like we must in case someone compiles with 64-bit.

I will recompile the 64-bit part of the Linux 0.3.8 release.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=753.msg8388#msg8388>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/331/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoin generation broken in 0.3.8?", BitcoinTalk, August 9, 2010. <https://bitcointalk.org/index.php?topic=753.msg8388#msg8388>
- **引用译文**：中本聪：《回复：0.3.8 里比特币生成坏了吗？》，BitcoinTalk 论坛，2010 年 8 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/331-re-bitcoin-generation-broken-in-0-3-8.md>

---

[← 上一帖](330-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](332-version-0-3-8-1-update-for-linux-64-bit.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
