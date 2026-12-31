# 回复：0.3 即将就绪

> **原文标题**：Re: 0.3 almost ready  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-22 19:46 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=199.msg1679#msg1679> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/142/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/#15> |
| 主题帖 | 0.3 即将就绪——请帮忙测试 Mac 版本！（topic 199）· [本项目中该主题帖的首帖](134-0-3-almost-ready-please-test-the-mac-version.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=199.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/) |

---

## 译文

你把它搞清楚的速度比我发出一条回复还快。 :-)

看起来 laszlo 构建的 Berkeley DB 所带的 database/log.* 文件与我们的不兼容。.dat 文件没问题，它们的格式不应该会变。所有数据都存储在 .dat 文件里，你自己的所有数据都存储在 `wallet.dat` 里。如果你当时等它重新下载区块链，那么随着区块链推进到记录那些交易的位置，你缺失的交易和生成的币就会重新出现。

你复制目录时把 log.0000000002 排除在外，这是最好的处理办法。现在你应该没问题了。

database/log.* 文件里只有数据库的临时数据。如果你上次是正常退出 bitcoin 的，而不是被强制终止或者崩溃退出，那么 database/log.* 文件通常可以安全删除。它们的用途只有一个：万一电脑在数据库执行某个事务的中途崩溃，或程序被杀掉或崩溃，数据库可以借此在不丢失数据的情况下恢复。

请尽可能继续使用 v0.3，不要退回 v0.2.10。

其他碰到这个问题的人，把 database\log.000000000* 文件移到别处即可。（如果之后一切正常，可以之后再删掉它们）

我不太愿意让安装程序去删除或移动这些文件。如果上一次运行是因为崩溃或被杀而中止的，那样做就是错的。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

You figured it out faster than I could post a reply.  :-)

It looks like laszlo's build of Berkeley DB has database/log.* files that are not compatible with ours.  The .dat files are fine, their format shouldn't ever change.  All data is stored in the .dat files.  All your own data is stored in wallet.dat.  If you had waited for it to redownload the block chain, your missing transactions and generateds would have appeared as the block chain reached the point where those transactions were recorded.

When you copied the directory except log.0000000002, that's the best solution.  You should be good now.

The database/log.* files only contain temporary database data.  If you exited bitcoin normally the last time, not exited by forced terminating it or crashing, then the database/log.* files can normally be deleted safely.  They're only used so that if the database is in the middle of a transaction when the computer crashes or the program is killed or crashes, then it could recover without losing data.

Please keep running v0.3 if at all possible, don't go back to v0.2.10.

Anyone else who hits this problem, move the database\log.000000000* files somewhere else.  (if it works fine after that, you can delete them later)

I'm reluctant to make the installer delete or move those files.  If the previous run was stopped by crashing or killed, that would be the wrong thing to do.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=199.msg1679#msg1679>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/142/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3 almost ready", BitcoinTalk, June 22, 2010. <https://bitcointalk.org/index.php?topic=199.msg1679#msg1679>
- **引用译文**：中本聪：《回复：0.3 即将就绪》，BitcoinTalk 论坛，2010 年 6 月 22 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/142-re-0-3-almost-ready.md>

---

[← 上一帖](141-re-0-3-almost-ready.md) · [返回帖文索引](README.md) · [下一帖 →](143-re-0-3-almost-ready.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
