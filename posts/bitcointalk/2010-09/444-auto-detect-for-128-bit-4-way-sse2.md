# 自动检测 128 位 4 路 SSE2

> **原文标题**：Auto-detect for 128-bit 4-way SSE2  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-09 01:04 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1007.msg12262#msg12262> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/444/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/215/#1> |
| 主题帖 | 自动检测 128 位 4 路 SSE2（topic 1007）· [本项目中该主题帖的首帖](444-auto-detect-for-128-bit-4-way-sse2.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1007.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/215/) |

---

## 译文

SVN rev 150 加入了一些代码，尝试自动检测是否使用 4 路 SSE2。我们需要它，因为它只在某些带 128 位 SSE2 的较新 CPU 上更快，带 64 位 SSE2 的则不行。

它用 CPUID 指令获取 CPU 的品牌、家族（family）、型号（model）和步进（stepping）。这部分容易。难的是知道拿到型号之后该怎么处理。我找不到任何列出 CPU 家族、型号、步进编号的对照表，只能根据看到的各类零散报告来判断。

最后我写出来的是下面这样：

`代码：`
```
  // We need Intel Nehalem or AMD K10 or better for 128bit SSE2
  // Nehalem = i3/i5/i7 and some Xeon
  // K10 = Opterons with 4 or more cores, Phenom, Phenom II, Athlon II
  //  Intel Core i5  family 6, model 26 or 30
  //  Intel Core i7  family 6, model 26 or 30
  //  Intel Core i3  family 6, model 37
  //  AMD Phenom    family 16, model 10
  bool fUseSSE2 = ((fIntel && nFamily * 10000 + nModel >=  60026) ||
                   (fAMD   && nFamily * 10000 + nModel >= 160010));
```

我见过一些 AMD CPU 的型号编号偶有不一致的情况，所以不确定这能否覆盖所有支持的 AMD。

如果它判断错了，你仍然可以用 -4way 或 -4way=0 来覆盖。

它会把它探测到的结果打印到 debug.log 里，搜索 CPUID 就能看到。

只有用 GCC 构建时才会启用。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SVN rev 150 has some code to try to auto-detect whether to use 4-way SSE2.  We need this because it's only faster on certain newer CPUs that have 128-bit SSE2 and not ones with 64-bit SSE2.

It uses the CPUID instruction to get the CPU brand, family, model number and stepping.  That's the easy part.  Knowing what to do with the model number is the hard part.  I was not able to find any table of family, model and stepping numbers for CPUs.  I had to go by various random reports I saw.

Here's what I ended up with:

`Code:`
```
  // We need Intel Nehalem or AMD K10 or better for 128bit SSE2
  // Nehalem = i3/i5/i7 and some Xeon
  // K10 = Opterons with 4 or more cores, Phenom, Phenom II, Athlon II
  //  Intel Core i5  family 6, model 26 or 30
  //  Intel Core i7  family 6, model 26 or 30
  //  Intel Core i3  family 6, model 37
  //  AMD Phenom    family 16, model 10
  bool fUseSSE2 = ((fIntel && nFamily * 10000 + nModel >=  60026) ||
                   (fAMD   && nFamily * 10000 + nModel >= 160010));
```

I saw some sporadic inconsistent model numbers for AMD CPUs, so I'm not sure if this will catch all capable AMDs.

If it's wrong, you can still override it with -4way or -4way=0.

It prints what it finds in debug.log.  Search on CPUID.

This is only enabled if built with GCC.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1007.msg12262#msg12262>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/444/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Auto-detect for 128-bit 4-way SSE2", BitcoinTalk, September 9, 2010. <https://bitcointalk.org/index.php?topic=1007.msg12262#msg12262>
- **引用译文**：中本聪：《自动检测 128 位 4 路 SSE2》，BitcoinTalk 论坛，2010 年 9 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/444-auto-detect-for-128-bit-4-way-sse2.md>

---

[← 上一帖](443-re-bitcoin-blogger-is-it-better-to-buy-or.md) · [返回帖文索引](README.md) · [下一帖 →](445-re-won-t-let-me-send-coins-because-it-requires-a.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
