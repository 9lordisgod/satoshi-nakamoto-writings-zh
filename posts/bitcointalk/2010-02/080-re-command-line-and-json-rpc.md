# 回复：命令行与 JSON-RPC

> **原文标题**：Re: Command Line and JSON-RPC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-25 22:54 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=63.msg539#msg539> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/80/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/#13> |
| 主题帖 | 命令行与 JSON-RPC（topic 63）· [本项目中该主题帖的首帖](071-command-line-and-json-rpc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=63.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/) |

---

## 译文

好的，我做好了一个名为 bitcoind 的构建目标，它只链接 wxBase，不链接 GTK。SVN 上是 0.2.7 版本。

我把初始化和关闭相关的代码从 ui.cpp 拆出来放进了 init.cpp，现在 ui.cpp 是纯 UI 代码了。当 wxUSE\_GUI=0 时，由 ui.h 提供内联桩函数。从节点连到 UI 的接口函数只有四个。bitcoind 构建不链接 ui.o 和 uibase.o。

**[引用 sirius-m 的发言（February 25, 2010, 04:32:17 PM）](https://bitcointalk.org/index.php?topic=63.msg538#msg538)**

> 内存占用立刻就开始增加了。我看看 valgrind 能不能帮上忙。

感觉确实很像 wxWidgets 里有什么东西在无休止地重试，因为某个 UI 相关的东西失败了，或者有什么没有被正确初始化。我们那个“无视初始化失败、照常运行”的 hack 意味着我们正走在没人走过的地方。我们是靠“这种模式下几乎用不到 wx”这个事实撑着的。不过确实还有几处要用到，比如 wxGetTranslation 和 wxMutex。

另一种调试办法是放到 gdb 里运行，等一切安静下来、所有线程都应该空闲的时候，把程序中断，看看哪个线程还在忙着做什么、究竟在做什么。

我猜 bitcoind 大概率没事，但我还是希望你能把这个问题调试清楚。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

OK, I made a build target bitcoind that only links wxBase and does not link GTK.  Version 0.2.7 on SVN.

I split out the init and shutdown stuff from ui.cpp into init.cpp, so now ui.cpp is pure UI.  ui.h provides inline stubs if wxUSE\_GUI=0.  We only have four functions that interface from the node to the UI.  In the bitcoind build, we don't link ui.o or uibase.o.

**[Quote from: sirius-m on February 25, 2010, 04:32:17 PM](https://bitcointalk.org/index.php?topic=63.msg538#msg538)**

> It started increasing right away. I'll see if valgrind can help me.

Sure feels like it could be something in wxWidgets retrying endlessly because some UI thing failed or something wasn't inited correctly.  Our hack to ignore the initialize failure and run anyway means we're in uncharted territory.  We're relying on the fact that we hardly use wx in this mode.  We do still use a few things like wxGetTranslation and wxMutex.

Another way to debug would be to run in gdb, wait until everything is quiet and all threads should be idle, and break it and see which thread is busily doing something and what it's doing.

I suspect bitcoind will probably work fine, but I hope you can still debug the problem.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=63.msg539#msg539>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/80/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Command Line and JSON-RPC", BitcoinTalk, February 25, 2010. <https://bitcointalk.org/index.php?topic=63.msg539#msg539>
- **引用译文**：中本聪：《回复：命令行与 JSON-RPC》，BitcoinTalk 论坛，2010 年 2 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/080-re-command-line-and-json-rpc.md>

---

[← 上一帖](079-re-new-icon-logo.md) · [返回帖文索引](README.md) · [下一帖 →](081-re-proof-of-work-difficulty-increasing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
