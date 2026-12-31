# 回复：我把钱包搞坏了，现在发出去的交易永远不被确认

> **原文标题**：Re: I broke my wallet, sends never confirm now.  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-06 16:54 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1306.msg15672#msg15672> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/487/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/227/#24> |
| 主题帖 | 我把钱包搞坏了，现在发出去的交易永远不被确认（topic 1306）· [本项目中该主题帖的首帖](../2010-09/464-re-i-broke-my-wallet-sends-never-confirm-now.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1306.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/227/) |

---

## 译文

那更多是 SelectCoins（选币）的事。

SVN rev 161 做了一个改进：递归地判断你自己的未确认交易能不能花费。这是必需的，因为你理应能立刻花掉自己的找零。

新的递归判定是：一笔 0/未确认交易，只要是你的，而且它依赖的交易要么已经在区块里、要么也是你的，就可以花费。

这是一个 Windows 构建版：

[http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe)

如果你已经有一笔 0/未确认交易、而且可能已经把它花掉了，这个版本是个改进。而如果那笔 0/未确认交易原本就是你创建的，你仍然得改用 theymos 的补丁。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That's going to be more of a SelectCoins thing.

SVN rev 161 has a refinement to recursively determine if your own unconfirmed transactions can be spent.  This is needed because you should be able to spend your own change right away.

The new recursive determination is: 0/unconfirmed can be spent if it's yours and all its dependencies are either in a block or also yours.

Here's a Windows build:

[http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe](http://www.bitcoin.org/download/bitcoin-0.3.13.2-win32-setup.exe)

This version is an improvement if you already had a 0/unconfirmed transaction and might have already spent it.  If you were the original creator of a 0/unconfirmed transaction, you still need theymos' patch instead.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1306.msg15672#msg15672>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/487/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: I broke my wallet, sends never confirm now.", BitcoinTalk, October 6, 2010. <https://bitcointalk.org/index.php?topic=1306.msg15672#msg15672>
- **引用译文**：中本聪：《回复：我把钱包搞坏了，现在发出去的交易永远不被确认》，BitcoinTalk 论坛，2010 年 10 月 6 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/487-re-i-broke-my-wallet-sends-never-confirm-now.md>

---

[← 上一帖](486-re-website-and-software-translations.md) · [返回帖文索引](README.md) · [下一帖 →](488-re-tor-connections-not-working-reliably-many.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
