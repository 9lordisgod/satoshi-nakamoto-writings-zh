# 回复：内存泄漏

> **原文标题**：Re: Memory leak  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-19 17:22 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1023.msg13201#msg13201> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/452/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/217/#2> |
| 主题帖 | 内存泄漏（topic 1023）· [本项目中该主题帖的首帖](452-re-memory-leak.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1023.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/217/) |

---

## 译文

连接数在 0 和 2 之间来回跳，可能是它在连接自己。你用的是 "-connect" 开关吗？

是你自己编译的，还是发布的构建版？版本号是多少？

200Kb/秒 的情况我不太明白，因为两次连接尝试之间它至少会等上半秒。它在 0 和 2 个连接之间来回闪烁有多快？比每秒两次还快吗？

linux 上的等待函数是：

inline void Sleep(int64 n)

{

boost::thread::sleep(boost::get\_system\_time() + boost::posix\_time::milliseconds(n));

}

如果这个函数工作不正常，那它就可能以最快速度在循环里空转。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Bouncing between 0 and 2 connections could be if it's connecting to itself.  Are you using the "-connect" switch?

Did you compile it or is this a release build, and what version?

I'm not sure how the 200Kb/sec, since it waits at least a half second between connection attempts.  How fast is it flickering between 0 and 2 connections?  Faster than twice a second?

The wait function on linux is:

inline void Sleep(int64 n)

{

boost::thread::sleep(boost::get\_system\_time() + boost::posix\_time::milliseconds(n));

}

If that doesn't work right, then it would be possible for it to spin through the loop as fast as it can.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1023.msg13201#msg13201>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/452/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Memory leak", BitcoinTalk, September 19, 2010. <https://bitcointalk.org/index.php?topic=1023.msg13201#msg13201>
- **引用译文**：中本聪：《回复：内存泄漏》，BitcoinTalk 论坛，2010 年 9 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/452-re-memory-leak.md>

---

[← 上一帖](451-re-switch-to-gpl.md) · [返回帖文索引](README.md) · [下一帖 →](453-re-issues-building-bitcoin-on-windows-7.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
