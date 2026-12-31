# 回复：tcatm 的 Linux 32/64 位 4 路 SSE2 已进入 0.3.10

> **原文标题**：Re: tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-19 19:07 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=820.msg10281#msg10281> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/402/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/#44> |
| 主题帖 | tcatm 的 4 路 SSE2（Linux 32/64 位）已进入 0.3.10（topic 820）· [本项目中该主题帖的首帖](363-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in-0-3.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=820.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/184/) |

---

## 译文

**[引用 Ground Loop 的发言（August 18, 2010, 11:14:26 PM）](https://bitcointalk.org/index.php?topic=820.msg10167#msg10167)**

> 有非 Mac 的 i5 用户吗？
>
> 我这里的 Windows i5 64 位反而变慢了。

我还是头一回听有人说 i5 反而更慢。其他人都说 4way 在 i5 上更快，开了超线程后更是如此。

**[引用 nelisky 的发言（August 18, 2010, 11:02:25 PM）](https://bitcointalk.org/index.php?topic=820.msg10164#msg10164)**

> 还有 i5，至少在我的 macbookpro 上是这样

好，那我就当这是确认它在 Mac 上也能正常运行了？

Laszlo 告诉我，他已经在 Mac 上把 -4way 那部分代码编译进去了，所以 -4way 开关在 Mac 上也可以试。我觉得 SVN 上的 makefile.osx 还没有包含它，只有编译好的版本里才有。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Ground Loop on August 18, 2010, 11:14:26 PM](https://bitcointalk.org/index.php?topic=820.msg10167#msg10167)**

> Any non-Mac i5 love?
>
> Windows i5 64-bit got slower here.

That's the first I've heard anyone say i5 was slower.  Everyone else has said 4way was faster on i5.  Moreso with hyperthreading enabled.

**[Quote from: nelisky on August 18, 2010, 11:02:25 PM](https://bitcointalk.org/index.php?topic=820.msg10164#msg10164)**

> And i5, at least on my macbookpro

Good, so I take it that's a confirmation that it's working on Mac as well?

Laszlo told me he did compile in the -4way stuff on Mac, so the -4way switch is also available to try on Mac.  I don't think makefile.osx on SVN has it yet, just the built version.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=820.msg10281#msg10281>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/402/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: tcatm's 4-way SSE2 for Linux 32/64-bit is in 0.3.10", BitcoinTalk, August 19, 2010. <https://bitcointalk.org/index.php?topic=820.msg10281#msg10281>
- **引用译文**：中本聪：《回复：tcatm 的 Linux 32/64 位 4 路 SSE2 已进入 0.3.10》，BitcoinTalk 论坛，2010 年 8 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/402-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in.md>

---

[← 上一帖](401-re-howto-compiling-bitcoin-on-ubuntu-10-04.md) · [返回帖文索引](README.md) · [下一帖 →](403-re-28-days-without-generation-i-have-4200khash-s.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
