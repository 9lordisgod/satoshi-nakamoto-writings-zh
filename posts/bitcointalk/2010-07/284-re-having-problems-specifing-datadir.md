# 回复：指定 -datadir 时遇到问题

> **原文标题**：Re: Having problems specifing -datadir  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-28 20:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=601.msg6268#msg6268> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/284/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/140/#3> |
| 主题帖 | 指定 -datadir 时遇到问题（topic 601）· [本项目中该主题帖的首帖](284-re-having-problems-specifing-datadir.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=601.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/140/) |

---

## 译文

我复现了这个问题。数据库不喜欢相对路径。

"bitcoind -datadir=./subdir getinfo" 对一个正在运行的守护进程有效，但试图用 "bitcoind -datadir=./subdir" 启动守护进程时，就会抛出那个异常。

我想我们应该在把它传给数据库之前，先解析出完整路径。

看来你是第一个以相对路径使用 -datadir 的人。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It was able to reproduce this.  The database doesn't like the relative path.

"bitcoind -datadir=./subdir getinfo" works against a running daemon, but trying to start the daemon as "bitcoind -datadir=./subdir" gets that exception.

I guess we should resolve the full path before passing it to the database.

It looks like you were the first one to ever use -datadir with a relative path.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=601.msg6268#msg6268>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/284/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Having problems specifing -datadir", BitcoinTalk, July 28, 2010. <https://bitcointalk.org/index.php?topic=601.msg6268#msg6268>
- **引用译文**：中本聪：《回复：指定 -datadir 时遇到问题》，BitcoinTalk 论坛，2010 年 7 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/284-re-having-problems-specifing-datadir.md>

---

[← 上一帖](283-re-bitcoin-x86-for-windows.md) · [返回帖文索引](README.md) · [下一帖 →](285-re-build-error-svn-r115-on-my-mac-workaround.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
