# 回复：*** 警报 *** 请尽快升级到 0.3.6！

> **原文标题**：Re: *** ALERT *** Upgrade to 0.3.6 ASAP!  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-29 23:12 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=626.msg6542#msg6542> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/297/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/#36> |
| 主题帖 | *** 警报 *** 请升级到 0.3.6（topic 626）· [本项目中该主题帖的首帖](289-alert-upgrade-to-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=626.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/) |

---

## 译文

**[引用 lachesis 的发言（July 29, 2010, 10:14:36 PM）](https://bitcointalk.org/index.php?topic=626.msg6515#msg6515)**

> 在 Debian testing 32 位系统上，我遇到了几个编译错误，都类似于：
>
> 代码：
> ```
> script.cpp:114: error: OP_NOP1 was not declared in this scope
> ```
>
> 我是在没有先执行 "make clean" 或 "make" 的情况下直接尝试 "make bitcoind" 时遇到这些错误的。看起来 bitcoind 的构建说明没有先编译头文件，但也没有删除 headers.h.gch，所以只要这个文件还在，用的就是旧的头文件。
>
> 如果有其他人也遇到这个错误，最简单的解决办法就是先 "make clean" 再重新构建。

我们其实并不需要预编译头文件（pre-compiled header）。它只是能让编译稍微快一点。我想干脆把它去掉。不过即便如此，你仍然得记得执行 "make -f makefile.unix clean"，或者再删一次 headers.h.gch，把残留文件清掉。

该死的 GLIBC\_2.11。我还以为自己一直很小心，没有接受过任何更新呢。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: lachesis on July 29, 2010, 10:14:36 PM](https://bitcointalk.org/index.php?topic=626.msg6515#msg6515)**

> On Debian testing 32-bit, I get a few build errors, all resembling:
>
> `Code:`
> ```
> script.cpp:114: error: OP_NOP1 was not declared in this scope
> ```
>
> I got these when attempting to "make bitcoind" without "make clean" or "make" first. It looks like the bitcoind build instructions don't compile the headers first, but they also don't delete the headers.h.gch, so the old headers are used if present.
>
> If anyone else gets this error, the simplest solution is to "make clean" and retry the build.

We don't really need pre-compiled header.  It only makes it compile slightly faster.  I think I'll just get rid of it.  Even still, you'd still need to remember to "make -f makefile.unix clean" or delete headers.h.gch one more time to get rid of the leftover file.

Damn that GLIBC\_2.11.  I thought I'd been careful not to accept any of the updates.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=626.msg6542#msg6542>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/297/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: *** ALERT *** Upgrade to 0.3.6 ASAP!", BitcoinTalk, July 29, 2010. <https://bitcointalk.org/index.php?topic=626.msg6542#msg6542>
- **引用译文**：中本聪：《回复：*** 警报 *** 请尽快升级到 0.3.6！》，BitcoinTalk 论坛，2010 年 7 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/297-re-alert-upgrade-to-0-3-6-asap.md>

---

[← 上一帖](296-re-linux-distribution-download.md) · [返回帖文索引](README.md) · [下一帖 →](298-re-bug-immature-coins-lost-in-wallet-dat-during.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
