# 回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）

> **原文标题**：Re: 4 hashes parallel on SSE2 CPUs for 0.3.6  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-15 03:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=648.msg9359#msg9359> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/362/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/#87> |
| 主题帖 | 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希（topic 648）· [本项目中该主题帖的首帖](../2010-07/302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=648.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/) |

---

## 译文

在 MinGW GCC 4.4.1 和 4.5.0 上，它都能在 test.cpp 里跑通，但被 BitcoinMiner 调用时都会 SIGSEGV。所以现在看来问题不在于 GCC 的版本，而在于别的东西——也许纯粹是栈对齐方式上的运气。

在 Ubuntu 32 位系统的 GCC 4.3.3 上，它运行得很好。

我找到了 MinGW 4.5.0 上 Crypto++ 的问题。对应的补丁如下：

`代码：`
```
--- \old\sha.cpp	Mon Jul 26 13:31:11 2010
+++ \new\sha.cpp	Sat Aug 14 20:21:08 2010
@@ -336,7 +336,7 @@
 	ROUND(14, 0, eax, ecx, edi, edx)
 	ROUND(15, 0, ecx, eax, edx, edi)
 
-	ASL(1)
+    ASL(label1)   // Bitcoin: fix for MinGW GCC 4.5
 	AS2(add WORD_REG(si), 4*16)
 	ROUND(0, 1, eax, ecx, edi, edx)
 	ROUND(1, 1, ecx, eax, edx, edi)
@@ -355,7 +355,7 @@
 	ROUND(14, 1, eax, ecx, edi, edx)
 	ROUND(15, 1, ecx, eax, edx, edi)
 	AS2(	cmp		WORD_REG(si), K_END)
-	ASJ(	jne,	1, b)
+    ASJ(    jne,    label1,  )   // Bitcoin: fix for MinGW GCC 4.5
 
 	AS2(	mov		WORD_REG(dx), DATA_SAVE)
 	AS2(	add		WORD_REG(dx), 64)
```

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

On both MinGW GCC 4.4.1 and 4.5.0 I have it working with test.cpp but SIGSEGV when called by BitcoinMiner.  So now it doesn't look like it's the version of GCC, it's something else, maybe just the luck of how the stack is aligned.

I have it working fine on GCC 4.3.3 on Ubuntu 32-bit.

I found the problem with Crypto++ on MinGW 4.5.0.  Here's the patch for that:

`Code:`
```
--- \old\sha.cpp	Mon Jul 26 13:31:11 2010
+++ \new\sha.cpp	Sat Aug 14 20:21:08 2010
@@ -336,7 +336,7 @@
 	ROUND(14, 0, eax, ecx, edi, edx)
 	ROUND(15, 0, ecx, eax, edx, edi)
 
-	ASL(1)
+    ASL(label1)   // Bitcoin: fix for MinGW GCC 4.5
 	AS2(add WORD_REG(si), 4*16)
 	ROUND(0, 1, eax, ecx, edi, edx)
 	ROUND(1, 1, ecx, eax, edx, edi)
@@ -355,7 +355,7 @@
 	ROUND(14, 1, eax, ecx, edi, edx)
 	ROUND(15, 1, ecx, eax, edx, edi)
 	AS2(	cmp		WORD_REG(si), K_END)
-	ASJ(	jne,	1, b)
+    ASJ(    jne,    label1,  )   // Bitcoin: fix for MinGW GCC 4.5
 
 	AS2(	mov		WORD_REG(dx), DATA_SAVE)
 	AS2(	add		WORD_REG(dx), 64)
```

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=648.msg9359#msg9359>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/362/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 4 hashes parallel on SSE2 CPUs for 0.3.6", BitcoinTalk, August 15, 2010. <https://bitcointalk.org/index.php?topic=648.msg9359#msg9359>
- **引用译文**：中本聪：《回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）》，BitcoinTalk 论坛，2010 年 8 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/362-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md>

---

[← 上一帖](361-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](363-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in-0-3.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
