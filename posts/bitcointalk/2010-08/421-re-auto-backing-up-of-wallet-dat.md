# 回复：自动备份 wallet.dat

> **原文标题**：Re: auto backing up of wallet.dat  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-26 00:57 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=921.msg11228#msg11228> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/421/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/#3> |
| 主题帖 | 自动备份 wallet.dat（topic 921）· [本项目中该主题帖的首帖](421-re-auto-backing-up-of-wallet-dat.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=921.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/) |

---

## 译文

我开始是在另一个主题里发帖，不过在这里再说一遍，这个帖子看起来更切题。

备份方面最主要的改进会是预先生成的密钥池，再加上加载时重新扫描、从区块历史里找回遗漏的交易。这样，一次备份就能管用很长时间。

我正要发的想法和你说的那个一样，nelisky。

加一个 json-rpc 命令怎么样：锁定钱包、把它刷盘、把 wallet.dat 复制到你指定的位置，然后再解锁？这个工程量比密钥池小，也许可以先做。

复制文件最简单的可移植办法是什么？Boost 里有现成的吗？

该叫什么名字？比如：

backupwallet &lt;destination>

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I started posting in the other topic but I'll repeat here, this thread seems more specific to the topic.

The main backup improvement will be a pre-generated pool of keys and a rescan at load to scrape missed transactions from the block history.  Then a backup will last forward for a long time.

I was starting to post the same idea you said nelisky.

How about a json-rpc command that locks the wallet, flushes it, copies wallet.dat to a location you specified, then unlocks it?  That would be a smaller project than the pooled keys, so maybe it could be done first.

What's the simplest portable way to copy a file?  Is there something in Boost?

What should it be named?  maybe:

backupwallet &lt;destination>

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=921.msg11228#msg11228>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/421/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: auto backing up of wallet.dat", BitcoinTalk, August 26, 2010. <https://bitcointalk.org/index.php?topic=921.msg11228#msg11228>
- **引用译文**：中本聪：《回复：自动备份 wallet.dat》，BitcoinTalk 论坛，2010 年 8 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/421-re-auto-backing-up-of-wallet-dat.md>

---

[← 上一帖](420-re-need-a-post-writing-up-some-things-users.md) · [返回帖文索引](README.md) · [下一帖 →](422-re-gentoo-linux-ebuild.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
