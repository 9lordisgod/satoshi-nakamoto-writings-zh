# 回复：Bitcoin Blogger：买比特币好，还是生成比特币好？

> **原文标题**：Re: Bitcoin Blogger: Is It Better To Buy Or Generate Bitcoins?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-08 20:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=955.msg12248#msg12248> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/443/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/207/#27> |
| 主题帖 | Bitcoin Blogger：买比特币好，还是生成比特币好？（topic 955）· [本项目中该主题帖的首帖](443-re-bitcoin-blogger-is-it-better-to-buy-or.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=955.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/207/) |

---

## 译文

**[引用 BitLex 的发言（September 07, 2010, 08:10:54 PM）](https://bitcointalk.org/index.php?topic=955.msg12189#msg12189)**

> AMD X3 @2.8ghz
>
> ->原版客户端
>
> ~3800khs ~150Watt

你试过 -4way 吗？

**引用**

> 用一台 24 核的机器，我能期望多少哈希？我有一台四核机器在生成每秒 4,300 个哈希，所以我估计 24 核机器挖比特币能达到每秒 25,000 个哈希。

AMD Phenom（我记得是 4 核）CPU 用 -4way 能跑到大约 11,000khps，提速约 100%。24 核应该能达到 66,000khps。AMD 是最好的选择，因为它的 SSE2 实现最好。（也可能只是因为 tcatm 手头是 AMD，代码是针对它优化的）

其他事情实在太多，我一直没时间把 -4way 做成自动启用。目前你还是得手动开启。

[http://bitcointalk.org/index.php?topic=820.0](http://bitcointalk.org/index.php?topic=820.0)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: BitLex on September 07, 2010, 08:10:54 PM](https://bitcointalk.org/index.php?topic=955.msg12189#msg12189)**

> AMD X3 @2.8ghz
>
> ->stock client
>
> ~3800khs ~150Watt

Did you try -4way?

**Quote**

> How many hashes can I expect with a 24 core machine? I have a quad-core generating 4,300 hashes-per-second, so I am estimating a 24-core machine could mine bitcoins at 25,000 hashes-per-second.

AMD Phenom (I think 4-core) CPUs are doing about 11,000khps with -4way, about 100% speedup.  24 cores should get 66,000khps.  AMD is the best choice because it has the best SSE2 implementation. (or maybe because tcatm had an AMD and optimised his code for that)

There's been so much else to do that I haven't had time to make -4way automatic.  For now you still have to do it manually.

[http://bitcointalk.org/index.php?topic=820.0](http://bitcointalk.org/index.php?topic=820.0)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=955.msg12248#msg12248>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/443/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin Blogger: Is It Better To Buy Or Generate Bitcoins?", BitcoinTalk, September 8, 2010. <https://bitcointalk.org/index.php?topic=955.msg12248#msg12248>
- **引用译文**：中本聪：《回复：Bitcoin Blogger：买比特币好，还是生成比特币好？》，BitcoinTalk 论坛，2010 年 9 月 8 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/443-re-bitcoin-blogger-is-it-better-to-buy-or.md>

---

[← 上一帖](442-re-version-0-3-12.md) · [返回帖文索引](README.md) · [下一帖 →](444-auto-detect-for-128-bit-4-way-sse2.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
