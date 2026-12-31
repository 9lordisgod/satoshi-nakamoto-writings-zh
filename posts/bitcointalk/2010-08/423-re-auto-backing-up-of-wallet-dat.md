# 回复：自动备份 wallet.dat

> **原文标题**：Re: auto backing up of wallet.dat  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-27 01:13 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=921.msg11345#msg11345> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/423/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/#6> |
| 主题帖 | 自动备份 wallet.dat（topic 921）· [本项目中该主题帖的首帖](421-re-auto-backing-up-of-wallet-dat.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=921.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/) |

---

## 译文

如果把文件读进内存再写出去，在内存紧张的情况下可能会失败。

我在找类似 copyfile(const char* from, const char* to) 或 copyfile(path from, path to) 的东西，Boost 里有就最好。你要是能帮我找到，我就更有可能动手去实现它。

**[引用 nelisky 的发言（August 26, 2010, 01:21:57 AM）](https://bitcointalk.org/index.php?topic=921.msg11232#msg11232)**

> 至于文件复制，为什么要加重 boost 依赖？我就很想看到一个依赖极少的核心库。

我们需要 Boost 来做 JSON，还有十来件原本要依赖 wxWidgets 的事，现在都靠它来替代。Boost 是好用、可移植的东西，我们不该回避它。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

If you read it into memory and write it out, it could fail in tight memory situations.

I'm looking for something like copyfile(const char* from, const char* to) or copyfile(path from, path to), preferably something in Boost if it has it.  If you find it for me, it's more likely I'll get to implementing it.

**[Quote from: nelisky on August 26, 2010, 01:21:57 AM](https://bitcointalk.org/index.php?topic=921.msg11232#msg11232)**

> As for the file copy, why add to the boost dependency? I for one would love to get a core lib with very little deps.

We require Boost for JSON and a dozen things replacing dependencies on wxWidgets.  Boost is good, portable stuff, we should not shy away from it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=921.msg11345#msg11345>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/423/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: auto backing up of wallet.dat", BitcoinTalk, August 27, 2010. <https://bitcointalk.org/index.php?topic=921.msg11345#msg11345>
- **引用译文**：中本聪：《回复：自动备份 wallet.dat》，BitcoinTalk 论坛，2010 年 8 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/423-re-auto-backing-up-of-wallet-dat.md>

---

[← 上一帖](422-re-gentoo-linux-ebuild.md) · [返回帖文索引](README.md) · [下一帖 →](424-re-auto-backing-up-of-wallet-dat.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
