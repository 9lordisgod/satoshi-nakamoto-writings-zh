# 回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）

> **原文标题**：Re: 4 hashes parallel on SSE2 CPUs for 0.3.6  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-14 00:49 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=648.msg9145#msg9145> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/358/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/#80> |
| 主题帖 | 0.3.6 在 SSE2 CPU 上并行计算 4 个哈希（topic 648）· [本项目中该主题帖的首帖](../2010-07/302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=648.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/152/) |

---

## 译文

在 Windows 上用 MinGW 编译它会出问题：

g++ -c -mthreads -O2 -w -Wno-invalid-offsetof -Wformat -g -D\_\_WXDEBUG\__ -DWIN32 -D\_\_WXMSW\__ -D\_WINDOWS -DNOPCH -I"/boost" -I"/db/build\_unix" -I"/openssl/include" -I"/wxwidgets/lib/gcc\_lib/mswud" -I"/wxwidgets/include" -msse2 -O3 -o obj/sha256.o sha256.cpp

sha256.cpp: In function `long long int _\_vector\__ Ch(long long int _\_vector\__, long long int _\_vector\__, long long int _\_vector\__)':

sha256.cpp:31: internal compiler error: in perform\_integral\_promotions, at cp/typeck.c:1454

Please submit a full bug report,

with preprocessed source if appropriate.

See &lt;URL:http://www.mingw.org/bugs.shtml> for instructions.

make: *** [obj/sha256.o] Error 1

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

MinGW on Windows has trouble compiling it:

g++ -c -mthreads -O2 -w -Wno-invalid-offsetof -Wformat -g -D\_\_WXDEBUG\__ -DWIN32 -D\_\_WXMSW\__ -D\_WINDOWS -DNOPCH -I"/boost" -I"/db/build\_unix" -I"/openssl/include" -I"/wxwidgets/lib/gcc\_lib/mswud" -I"/wxwidgets/include" -msse2 -O3 -o obj/sha256.o sha256.cpp

sha256.cpp: In function `long long int _\_vector\__ Ch(long long int _\_vector\__, long long int _\_vector\__, long long int _\_vector\__)':

sha256.cpp:31: internal compiler error: in perform\_integral\_promotions, at cp/typeck.c:1454

Please submit a full bug report,

with preprocessed source if appropriate.

See &lt;URL:http://www.mingw.org/bugs.shtml> for instructions.

make: *** [obj/sha256.o] Error 1

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=648.msg9145#msg9145>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/358/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 4 hashes parallel on SSE2 CPUs for 0.3.6", BitcoinTalk, August 14, 2010. <https://bitcointalk.org/index.php?topic=648.msg9145#msg9145>
- **引用译文**：中本聪：《回复：SSE2 CPU 上的 4 路并行哈希（用于 0.3.6）》，BitcoinTalk 论坛，2010 年 8 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/358-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md>

---

[← 上一帖](357-re-proposed-change-to-sendtoaddress-api-call.md) · [返回帖文索引](README.md) · [下一帖 →](359-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
