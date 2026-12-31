# 回复：钱包格式与最新 bitcoin-git 不兼容？

> **原文标题**：Re: Incompatible wallet format with latest bitcoin-git ?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-30 19:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2007.msg25799#msg25799> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/521/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/252/#6> |
| 主题帖 | 钱包格式与最新 bitcoin-git 不兼容？（topic 2007）· [本项目中该主题帖的首帖](521-re-incompatible-wallet-format-with-latest.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2007.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/252/) |

---

## 译文

这个钱包之前是用来配合什么运行的？是早期某个账户功能的补丁，还是用 git 构建的版本？

它是发生在加载钱包的时候。我猜测问题一定是出在下面这段代码里：

else if (strType == "acentry")

{

string strAccount;

ssKey >> strAccount;

uint64 nNumber;

ssKey >> nNumber;

if (nNumber > nAccountingEntryNumber)

nAccountingEntryNumber = nNumber;

}

你可以用下面这段代码来检查一下这种情况：

else if (strType == "acentry")

{

string strAccount;

assert(!ssKey.empty());

ssKey >> strAccount;

uint64 nNumber;

if (ssKey.size() != 8 )

printf("***** %s %d

", strAccount.c\_str(), ssKey.size());

assert(ssKey.empty() == false);

ssKey >> nNumber;

if (nNumber > nAccountingEntryNumber)

nAccountingEntryNumber = nNumber;

}

git 上的账户功能是否在某个时期曾经存在过一个过渡版本，它的键只是由 ("acentry", "account") 组成的？

如果你有 gdb，可以把它放到 gdb 里运行，然后做一次回溯（backtrace）。

gdb --args bitcoin ...

run

（在这里等待异常出现）

bt

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

What was this wallet used with?  An early accounts patch or git build?

It's while loading the wallet.  I assume it must be in this:

else if (strType == "acentry")

{

string strAccount;

ssKey >> strAccount;

uint64 nNumber;

ssKey >> nNumber;

if (nNumber > nAccountingEntryNumber)

nAccountingEntryNumber = nNumber;

}

You could check that with this:

else if (strType == "acentry")

{

string strAccount;

assert(!ssKey.empty());

ssKey >> strAccount;

uint64 nNumber;

if (ssKey.size() != 8 )

printf("***** %s %d

", strAccount.c\_str(), ssKey.size());

assert(ssKey.empty() == false);

ssKey >> nNumber;

if (nNumber > nAccountingEntryNumber)

nAccountingEntryNumber = nNumber;

}

Was there an interim version of accounts on git at some point that had just ("acentry", "account") for the key?

If you have gdb, you could run it in gdb and do a backtrace.

gdb --args bitcoin ...

run

(wait for exception)

bt

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2007.msg25799#msg25799>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/521/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Incompatible wallet format with latest bitcoin-git ?", BitcoinTalk, November 30, 2010. <https://bitcointalk.org/index.php?topic=2007.msg25799#msg25799>
- **引用译文**：中本聪：《回复：钱包格式与最新 bitcoin-git 不兼容？》，BitcoinTalk 论坛，2010 年 11 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/521-re-incompatible-wallet-format-with-latest.md>

---

[← 上一帖](520-re-rfc-ship-block-chain-1-74000-with-release.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
