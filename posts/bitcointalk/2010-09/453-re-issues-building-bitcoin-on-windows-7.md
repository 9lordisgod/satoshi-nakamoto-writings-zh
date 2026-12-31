# 回复：在 Windows 7 上编译 bitcoin 的问题

> **原文标题**：Re: Issues building bitcoin on Windows 7  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-19 18:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1034.msg13206#msg13206> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/453/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/219/#5> |
| 主题帖 | 在 Windows 7 上编译 bitcoin 的问题（topic 1034）· [本项目中该主题帖的首帖](453-re-issues-building-bitcoin-on-windows-7.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1034.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/219/) |

---

## 译文

它出错的那几行是：

`代码：`
```
ERROR extern map<string, string> mapAddressBook;
ERROR extern CCriticalSection cs_mapAddressBook;
ERROR extern vector<unsigned char> vchDefaultKey;
OK extern bool fClient;
OK extern int nBestHeight;

OK extern unsigned int nWalletDBUpdated;
ERROR extern DbEnv dbenv;
```

所以它的表现就像什么都没定义一样，连 map 和 vector 也是。

可是，db.h 是由 headers.h 包含进来的（而且只有这一处，别无其他），而 headers.h 在包含 db.h 之前就先包含了 vector、map、util.h 等所有东西。

是不是 VC 想用预编译头结果搞砸了？会不会是你目录里还留着以前编译失败时残留的预编译头文件，被它找到并使用了？

现在有个安装包，让 MinGW 的安装变得非常容易。别用最新的 4.5.0 版，往回用几个版本，比如 4.4.1（1.908.0）或 1.812.0。安装程序会把所有东西都装好，不像以前那么麻烦。我记得自己唯一要做的就是把 make*.exe 之类的名字改成 make.exe。

[http://tdm-gcc.tdragon.net/](http://tdm-gcc.tdragon.net/)

说句题外话：要是有人肯下功夫，把 tcatm 的 4 路 128 位 SSE2 代码在 Windows 上弄跑起来就好了。MinGW 的优化有点问题，我不太确定，也许是栈上 16 字节对齐的问题，导致它段错误（segfault）。折腾了一阵之后，我能让他的代码在一个测试程序里跑起来，但不知为什么放进 Bitcoin 本身就不行。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The lines it's tripping on:

`Code:`
```
ERROR extern map<string, string> mapAddressBook;
ERROR extern CCriticalSection cs_mapAddressBook;
ERROR extern vector<unsigned char> vchDefaultKey;
OK extern bool fClient;
OK extern int nBestHeight;

OK extern unsigned int nWalletDBUpdated;
ERROR extern DbEnv dbenv;
```

So it's acting like nothing is defined, not even map and vector.

Yet, db.h is included by headers.h (and only there, nowhere else) which includes vector, map, util.h and everything before db.h.

Is VC trying to use precompiled headers and screwing it up?  Could there be some leftover precompiled header files in your directory from previously failed attempts that it's finding and using?

There's an installer package now that makes it really easy to install MinGW.  Don't use the latest version 4.5.0, use a few versions back like 4.4.1 (1.908.0) or 1.812.0.  A setup program completely installs everything, it's not hard like it used to be.  I think the only thing I had to do was rename make*.exe something to make.exe.

[http://tdm-gcc.tdragon.net/](http://tdm-gcc.tdragon.net/)

Off topic, but: It would be nice if someone would hack on getting tcatm's 4-way 128-bit SSE2 code working on Windows.  There's something with MinGW's optimisation, I'm not sure but maybe a problem with 16-byte alignment on the stack, that makes it segfault.  With some fiddling, I was able to get his code to work in a test program, but not in Bitcoin itself for some reason.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1034.msg13206#msg13206>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/453/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Issues building bitcoin on Windows 7", BitcoinTalk, September 19, 2010. <https://bitcointalk.org/index.php?topic=1034.msg13206#msg13206>
- **引用译文**：中本聪：《回复：在 Windows 7 上编译 bitcoin 的问题》，BitcoinTalk 论坛，2010 年 9 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/453-re-issues-building-bitcoin-on-windows-7.md>

---

[← 上一帖](452-re-memory-leak.md) · [返回帖文索引](README.md) · [下一帖 →](454-re-bug-usr-bin-bitcoind.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
