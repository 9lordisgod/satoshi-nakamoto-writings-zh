# 回复：[bitcoin-list] Bitcoin 在 Windows 下会崩溃吗？

> **原文标题**：Re: [bitcoin-list] Does Bitcoin Crash in Windows?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：bitcoin-list 邮件列表  
> **发表时间**：2009-10-23 23:57 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://sourceforge.net/p/bitcoin/mailman/message/23824064/> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/28/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/10/#23824064> |
| 回复对象 | Liberty Standard，2009-10-23 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/threads/10/#23818861)） |

---

## 译文

Liberty Standard 写道：

> 你们 Windows 用户会偶尔遇到 Bitcoin 崩溃吗？

> 最近在 wine-1.0.1 下运行的 Bitcoin 频繁崩溃。我只是想弄清楚，这是 Wine 的问题还是 Bitcoin 的问题。

我还没有收到任何关于 v0.1.5 崩溃的报告。它在 Windows 上对我来说一直稳如磐石。我认为这一定是和 Wine 有关。如果你在 Wine 里再遇到崩溃，而且终端上打印出了任何内容，请发邮件给我，我或许能弄清楚发生了什么，说不定还能找到绕开的办法。Martti 和我正在做一个很快就会发布的新版本，最好能把 Wine 方面的修复放进去。

> 我启动 Bitcoin 时，终端会打印出下面这四行。

> fixme:toolhelp:CreateToolhelp32Snapshot Unimplemented: heap list snapshot

> fixme:toolhelp:Heap32ListFirst : stub

> fixme:toolhelp:CreateToolhelp32Snapshot Unimplemented: heap list snapshot

> fixme:toolhelp:Heap32ListFirst : stub

这些看起来没什么可担心的。大概是一些 Wine 没有实现的函数，只是无害地用空壳（stub）顶替了。

> 我之前不是从终端启动 Bitcoin 的，所以不知道它崩溃时会打印出什么，等下次再崩溃时我会把结果回复给你。

> Bitcoin 一开始下载别人已完成的区块时，debug.log 文件会一直长到 17.4 MB，然后就停止增长了。我想，随着更多比特币被生成出来，它还会继续增长。

如果不想让它占用磁盘空间，你可以时不时删掉 debug.log。里面只是一些有助于调试的状态消息。

bitcoin.sourceforge.net 现在看起来正常了。也许 sourceforge 当时正在做一些维护。

Satoshi

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Liberty Standard wrote:

> Do you Windows users experience occasional Bitcoin crashes?
>
> Lately Bitcoin running in wine-1.0.1 has been crashing frequently. I was just wondering whether this is a Wine issue or a Bitcoin issue.

I haven't had any reports of crashes in v0.1.5.  It's been rock solid for me on Windows.  I think it must be Wine related.  If you get another crash in Wine and it prints anything on the terminal, e-mail me and I may be able to figure out what happened, maybe something I can work around.  Martti and I have been working on a new version to release soon and it would be nice to get any Wine fixes in there.

> The following four lines print from the terminal when I start Bitcoin.
>
> fixme:toolhelp:CreateToolhelp32Snapshot Unimplemented: heap list snapshot
>
> fixme:toolhelp:Heap32ListFirst : stub
>
> fixme:toolhelp:CreateToolhelp32Snapshot Unimplemented: heap list snapshot
>
> fixme:toolhelp:Heap32ListFirst : stub

Those don't look like anything to worry about.  Probably functions unimplemented by Wine that are harmlessly stubbed out.

> I previously wasn't starting Bitcoin from the terminal, so I don't know what gets printed out when it crashes, but I'll reply with the results the next time it crashes.
>
> While Bitcoin first downloads previously completed blocks, the file debug.log grows grows to 17.4 MB and then stops growing. I imagine it will continue to grow as more bitcoins are completed.

You can delete debug.log occasionally if you don't want to take the disk space.  It's just status messages that help with debugging.

bitcoin.sourceforge.net looks fine now.  Maybe sourceforge was doing some maintenance.

Satoshi

</details>

---

## 来源与引用

- **原始出处**：<https://sourceforge.net/p/bitcoin/mailman/message/23824064/>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/28/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: [bitcoin-list] Does Bitcoin Crash in Windows?", bitcoin-list, October 23, 2009. <https://sourceforge.net/p/bitcoin/mailman/message/23824064/>
- **引用译文**：中本聪：《回复：[bitcoin-list] Bitcoin 在 Windows 下会崩溃吗？》，bitcoin-list 邮件列表，2009 年 10 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/02-bitcoin-list/028-re-does-bitcoin-crash-in-windows.md>

---

[← 上一封](027-re-bitcoin-v0-1-5-released.md) · [返回邮件索引](README.md) · [下一封 →](029-bitcoin-0-2-released.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
