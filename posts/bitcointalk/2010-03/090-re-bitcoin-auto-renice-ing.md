# 回复：bitcoin 自动 renice

> **原文标题**：Re: bitcoin auto-renice-ing  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-03-15 18:44 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=72.msg717#msg717> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/90/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/41/#2> |
| 主题帖 | bitcoin 自动 renice（topic 72）· [本项目中该主题帖的首帖](090-re-bitcoin-auto-renice-ing.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=72.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/41/) |

---

## 译文

它会为每个线程设置不同的优先级。生成线程以 PRIO\_MIN 运行。其他线程几乎不占用 CPU，以普通优先级运行。

#define THREAD\_PRIORITY\_LOWEST          PRIO\_MIN

#define THREAD\_PRIORITY\_BELOW\_NORMAL    2

#define THREAD\_PRIORITY\_NORMAL          0

那些从 Windows 优先级转换而来的优先级，可能是出自这样一张表：

“下表给出了 nice 值与 Win32 优先级之间的映射。关于 Win32 优先级问题的更多信息，请参阅 SetThreadPriority() 的 Win32 文档。

nice 值    Win32 优先级

-20 到 -16    THREAD\_PRIORITY\_HIGHEST

-15 到 -6    THREAD\_PRIORITY\_ABOVE\_NORMAL

-5 到 +4    THREAD\_PRIORITY\_NORMAL

+5 到 +14    THREAD\_PRIORITY\_BELOW\_NORMAL

+15 到 +19    THREAD\_PRIORITY\_LOWEST”

如果你有更好的取值，欢迎提建议。

另外，网上有些建议说，因为 Linux 上线程就是进程，所以要用 PRIO\_PROCESS。如果这种说法不对，那这也许正好解释了为什么会意外地把整个应用程序的优先级都改掉。

// linux 上线程就是进程，所以 PRIO\_PROCESS 只影响单独一个线程

setpriority(PRIO\_PROCESS, getpid(), nPriority);

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It sets different priorities for each thread.  The generate threads run at PRIO\_MIN.  The other threads rarely take any CPU and run at normal.

#define THREAD\_PRIORITY\_LOWEST          PRIO\_MIN

#define THREAD\_PRIORITY\_BELOW\_NORMAL    2

#define THREAD\_PRIORITY\_NORMAL          0

The priorities converted from Windows priorities were probably from a table like this:

"The following table shows the mapping between nice values and Win32 priorities. Refer to the Win32 documentation for SetThreadPriority() for more information on Win32 priority issues.

nice value    Win32 Priority

-20 to -16    THREAD\_PRIORITY\_HIGHEST

-15 to -6    THREAD\_PRIORITY\_ABOVE\_NORMAL

-5 to +4    THREAD\_PRIORITY\_NORMAL

+5 to +14    THREAD\_PRIORITY\_BELOW\_NORMAL

+15 to +19    THREAD\_PRIORITY\_LOWEST"

If you have better values, suggestions welcome.

Also, there was some advice on the web that PRIO\_PROCESS is used on Linux because threads are processes.  If that's not true, maybe it accounts for unexpectedly setting the priority of the whole app.

// threads are processes on linux, so PRIO\_PROCESS affects just the one thread

setpriority(PRIO\_PROCESS, getpid(), nPriority);

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=72.msg717#msg717>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/90/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoin auto-renice-ing", BitcoinTalk, March 15, 2010. <https://bitcointalk.org/index.php?topic=72.msg717#msg717>
- **引用译文**：中本聪：《回复：bitcoin 自动 renice》，BitcoinTalk 论坛，2010 年 3 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-03/090-re-bitcoin-auto-renice-ing.md>

---

[← 上一帖](089-re-command-line-and-json-rpc.md) · [返回帖文索引](README.md) · [下一帖 →](091-idea-for-file-hosting-and-proxy-services.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
