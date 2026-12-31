# 请升级到 0.3.8！

> **原文标题**：Please upgrade to 0.3.8!  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-03 23:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=696.msg7364#msg7364> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/313/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/163/#1> |
| 主题帖 | 请升级到 0.3.8！（topic 696）· [本项目中该主题帖的首帖](313-please-upgrade-to-0-3-8.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=696.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/163/) |

---

## 译文

0.3.8 版本加入了一项重要的安全性改进。所有人都应该升级，以获取这一变更。

新的安全特性会在检测到可能需要升级的问题时，在状态栏显示警告消息并锁定 RPC。

如果它看到一条更长的链，却无法处理它，它就知道有问题了。它会显示 "WARNING: Displayed transactions may not be correct!  You may need to upgrade."，并让大多数 RPC 命令返回错误。它仍会照常继续生成，这对网络的稳定性是必要的。

在此之前的几个版本里也有重要的安全更新，所以如果你最近一直没有升级，现在就升级是极其重要的！

另外，别忘了：得益于 tcatm 的中间状态（mid-state）缓存优化，以及 BlackEye 帮忙把 ASM SHA-256 跑通，我们最近把生成速度提升了 2.4 倍。

下载：

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.8/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.8/)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Version 0.3.8 adds an important security improvement.  Everyone should upgrade to get this change.

The new safety feature displays a warning message in the status bar and locks down RPC if it detects a problem that may require an upgrade.

If it sees a longer chain, but it can't process it, then it knows something is wrong.  It displays "WARNING: Displayed transactions may not be correct!  You may need to upgrade." and makes most RPC commands return an error.  It still keeps generating as normal, which is necessary for the stability of the network.

There were important security updates in the versions before this too, so if you haven't upgraded recently, it's extremely important that you upgrade now!

Also, don't forget, we recently added 2.4x faster generating thanks to tcatm's mid-state caching optimisation and BlackEye's help getting ASM SHA-256 working.

Download:

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.8/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.8/)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=696.msg7364#msg7364>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/313/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Please upgrade to 0.3.8!", BitcoinTalk, August 3, 2010. <https://bitcointalk.org/index.php?topic=696.msg7364#msg7364>
- **引用译文**：中本聪：《请升级到 0.3.8！》，BitcoinTalk 论坛，2010 年 8 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/313-please-upgrade-to-0-3-8.md>

---

[← 上一帖](312-re-what-happens-when-network-is-split-for.md) · [返回帖文索引](README.md) · [下一帖 →](314-re-bitcoind-x86-binary-for-centos.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
