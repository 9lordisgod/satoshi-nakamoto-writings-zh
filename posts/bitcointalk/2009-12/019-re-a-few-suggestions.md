# 回复：几点建议

> **原文标题**：Re: A few suggestions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-12-11 19:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=12.msg50#msg50> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/19/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/#7> |
| 主题帖 | 几点建议（topic 12）· [本项目中该主题帖的首帖](015-re-a-few-suggestions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=12.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/) |

---

## 译文

对，SVN 里已经有了接近发布候选版的 0.2 源代码，也可以在 Linux 上构建和运行。还没有在 FreeBSD 上测试过。

**[引用 madhatter2 的发言（December 11, 2009, 04:59:19 AM）](https://bitcointalk.org/index.php?topic=12.msg47#msg47)**

> 如果我们能走到那一步，有一个能在 FreeBSD 上运行的可用的后端进程，我就可以运行全天候在线的种子节点（seed）。

那会帮上大忙。TOR 用户就不用操心怎么接入种子节点了，我们也不必再依赖 IRC。

只要你不介意桌面上留一个最小化的窗口，它就能以几种简单的模式在没有 UI 的情况下运行。（0.1.5 还没有 -min 参数，所以那会是一个打开的窗口）

只运行种子节点：

bitcoin -min -gen=0

你可以看看 debug.log 来大致监控它。要停掉它，直接把进程杀掉就行，数据库不会介意的。

生成比特币：

bitcoin -min -gen

要拿到生成的比特币，你得把 wallet.dat（0.2 版本）复制到一台有 UI 的机器上，把 wallet.dat 换进去，运行 bitcoin，再把币转到你的主账户。（如果是 0.1.5 版本，你就得复制整个 "%appdata%/Bitcoin" 目录。）复制 wallet.dat 有一个注意事项：如果你恰好在它生成一个币或收到一笔付款的那一刻把程序杀掉，wallet.dat 可能就无法独立工作，那时你就得复制整个目录。

**引用**

> 我真觉得，如果下载包里附带一份每日种子节点快照，会改善引导启动。我在这里的新测试安装上见过几次这种情况：程序停在 0 个连接 / 1 个区块的状态不动。查看 debug.log 后我发现，IRC 服务器（我记得是 freenode）声称我已经连接上了，拒绝让我为程序做种子。（只是举个例子。）

明白了。多个节点使用同一个 NAT 或 VPN，或者某个 ISP 把所有人都经少数几个代理服务器汇聚出去，就会出现这种情况。我刚针对这个问题向 SVN 提交了一个修复。如果收到 "433" 名字已被使用（是 433 错误，对吧？），它就会改用一个与地址无关的随机用户名重试。

**引用**

> 无论如何，我都想帮忙。我有很多时间，而且这样的项目让人非常兴奋。

太好了，非常感谢任何帮助！

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Right, the SVN has the almost-release-candidate 0.2 source, which can also be built and run on Linux.   It hasn't been tested on FreeBSD.

**[Quote from: madhatter2 on December 11, 2009, 04:59:19 AM](https://bitcointalk.org/index.php?topic=12.msg47#msg47)**

> If we can get to the point where we have a working backend process that will run on FreeBSD I can run always-on seeds.

That would be a big help.  TOR users wouldn't have to worry about how to get seeded, and we wouldn't depend on IRC.

It can be run in a few simple modes without access to the UI if you don't mind a minimized window on the desktop.  (0.1.5 doesn't have -min so it would be an open window)

To only run a seed:

bitcoin -min -gen=0

You could sort of monitor it by looking at debug.log.  To stop it, kill the process, the database won't mind.

To generate:

bitcoin -min -gen

To get the generated bitcoins, you'd have to copy wallet.dat (with version 0.2) to a machine with a UI, swap in the wallet.dat, run bitcoin and transfer the coins to your main account.  (With version 0.1.5 you'd have to copy the whole "%appdata%/Bitcoin" directory.)  There is one caveat about copying wallet.dat: if you happened to kill the program at the exact moment that it generated a coin or received a payment, wallet.dat might not work by itself and you'd have to copy the whole directory.

**Quote**

> I really think that having the download package contain a daily seed snapshot will improve the bootstrapping. I have seen instances on new test installs here where the application will sit with 0 connections / 1 block. Upon inspecting the debug.log I find that the IRC server (freenode, I believe) claims I am already connected and refuses to let me seed the application. (Just an example).

I see, that would happen with multiple nodes using the same NAT or VPN or some ISP that funnels everyone through a few proxy servers.  I just committed a fix to SVN for this.  If it gets "433" name already in use (it was error 433, right?), it'll retry with a non-address random username.

**Quote**

> In any event, I would like to help. I have a lot of time and a project like this one is very exciting.

That's great, any help is really appreciated!

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=12.msg50#msg50>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/19/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A few suggestions", BitcoinTalk, December 11, 2009. <https://bitcointalk.org/index.php?topic=12.msg50#msg50>
- **引用译文**：中本聪：《回复：几点建议》，BitcoinTalk 论坛，2009 年 12 月 11 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-12/019-re-a-few-suggestions.md>

---

[← 上一帖](018-re-questions-about-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](020-re-a-few-suggestions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
