# 回复：几点建议

> **原文标题**：Re: A few suggestions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-12-12 18:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=12.msg55#msg55> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/21/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/#11> |
| 主题帖 | 几点建议（topic 12）· [本项目中该主题帖的首帖](015-re-a-few-suggestions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=12.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/) |

---

## 译文

**[引用 madhatter2 的发言（December 12, 2009, 06:34:21 AM）](https://bitcointalk.org/index.php?topic=12.msg51#msg51)**

> svn 0.2 在 Mac OS X 10.4.11/Intel 上差不多能编译了（我这里还有一台 PPC970 机器，所以 PPC 构建也是可行的）。窗口部分经 wxWidgets 用的也是原生 Carbon！非常快！;-) 我只好新建了一个 makefile（makefile.osx；当然是基于 makefile.unix……有没有想过用 autoconf？），并在 header.h 里加了几个 ifdef。我手上有补丁。我会继续折腾，下一步可能试试 FreeBSD。

支持 Mac 会是件好事。wxWidgets 在跨平台这一点上真是物有所值。

请不要尝试 PPC。PPC 是大端序（big-endian），Bitcoin 是小端序（little-endian），一旦外面存在一个可能在字节交换的节点，就会有没完没了的字节序 bug，让我调试网络变得更难。反正 PPC 也正在被淘汰。

autoconf 考虑过。对那些 makefile 已经成为泥潭的大型项目来说，autoconf 是必需品，但我觉得我们的规模还小，不用它反而更优。我宁愿让 makefile 尽可能久地保持简单。

**引用**

> 我认为把 bitcoin 拆成两个程序才是理想方案。一个 wxWidgets 前端（因为基本上都已经有了），加一个绑定到控制用 TCP 套接字的后端。我一直在通读源代码，想看看拆起来有多难，我觉得应该相当简单。当然，还得开发一个 API。

光是想到这个我的头就疼了。把所有 UI 后端都挤进一条 TCP 连接，会让所有事情的难度翻倍。UI 与内部数据结构之间的数据往来非常密集，要让列表控件保持刷新全靠它，这是列表控件的工作方式决定的。

我更愿意用命令行控制，那样我们既能有远程管理，也能做批量自动化。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: madhatter2 on December 12, 2009, 06:34:21 AM](https://bitcointalk.org/index.php?topic=12.msg51#msg51)**

> I almost have the svn 0.2 compiling on Mac OS X 10.4.11/Intel (I also have a PPC970 machine here as well so a PPC build would be possible as well). The windowing is native carbon too via wxwidgets! It is FAST! ;-) I had to create a new makefile (makefile.osx; based on makefile.unix of course.. given any thought to using autoconf?) and put some ifdef's into header.h. I have patches. I will keep toying around. I might try it on FreeBSD next.

Mac support would be nice.  wxWidgets really pays off for cross platform.

Please don't try PPC.  PPC is big-endian and Bitcoin is little-endian, there would be endless endian bugs making it harder for me to debug the network if there's a potentially byte-swapping node out there.  PPC is on its way out anyway.

Considered autoconf.  Autoconf is a necessity for large projects with a quagmire makefile, but I think we're small enough that it's more optimal without it.  I'd rather keep the makefile simple as long as possible.

**Quote**

> I think that breaking bitcoin into two apps is ideal. A wxwidgets front end (since it is mostly all there) and a backend that binds to a control TCP socket. I have been reading over the source to see how hard it would be to break it apart and I think it should be fairly simple. Of course an API would have to be developed.

My head hurts just thinking about that.  Funnelling all the UI backend through a TCP connection would make everything twice as hard.  There's too much bandwidth between the UI and the internal data structures in order to keep the listview control updated, because of the way the listview control works.

I'd rather have command line control, that would get us remote admin and batch automation.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=12.msg55#msg55>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/21/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A few suggestions", BitcoinTalk, December 12, 2009. <https://bitcointalk.org/index.php?topic=12.msg55#msg55>
- **引用译文**：中本聪：《回复：几点建议》，BitcoinTalk 论坛，2009 年 12 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-12/021-re-a-few-suggestions.md>

---

[← 上一帖](020-re-a-few-suggestions.md) · [返回帖文索引](README.md) · [下一帖 →](022-re-a-few-suggestions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
