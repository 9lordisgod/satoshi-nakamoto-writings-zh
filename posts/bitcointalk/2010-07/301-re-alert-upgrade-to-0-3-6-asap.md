# 回复：*** 警报 *** 请尽快升级到 0.3.6！

> **原文标题**：Re: *** ALERT *** Upgrade to 0.3.6 ASAP!  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-30 21:44 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=626.msg6728#msg6728> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/301/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/#51> |
| 主题帖 | *** 警报 *** 请升级到 0.3.6（topic 626）· [本项目中该主题帖的首帖](289-alert-upgrade-to-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=626.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/) |

---

## 译文

**[引用 knightmb 的发言（July 30, 2010, 08:04:19 PM）](https://bitcointalk.org/index.php?topic=626.msg6713#msg6713)**

> 那么最后那条命令就直接是
>
> **sudo apt-get install libboost1.37-dev**

只不过，那样在 boost 1.40+（Ubuntu 10.04）上就行不通了，那种情况下得装 libboost-all-dev。

看来 Boost 最近把东西全改了一遍，什么 "-mt" 之类的，搞得人很头疼。

顺便说一句，我试过 Boost 1.34，但它没有 boost.interprocess 那些东西。

Mac OSX 版现在可以下载了。见 bitcoin.org 或 SourceForge 的链接。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: knightmb on July 30, 2010, 08:04:19 PM](https://bitcointalk.org/index.php?topic=626.msg6713#msg6713)**

> So that last command should simply be
>
> **sudo apt-get install libboost1.37-dev**

Except that wouldn't work for boost 1.40+ (on Ubuntu 10.04), where you need to get libboost-all-dev.

Seems they changed everything around in Boost recently, "-mt" and all that, makes it hard.

BTW, I tried Boost 1.34 but it didn't have the boost.interprocess stuff.

Mac OSX version is available now.  See bitcoin.org or the SourceForge link.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=626.msg6728#msg6728>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/301/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: *** ALERT *** Upgrade to 0.3.6 ASAP!", BitcoinTalk, July 30, 2010. <https://bitcointalk.org/index.php?topic=626.msg6728#msg6728>
- **引用译文**：中本聪：《回复：*** 警报 *** 请尽快升级到 0.3.6！》，BitcoinTalk 论坛，2010 年 7 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/301-re-alert-upgrade-to-0-3-6-asap.md>

---

[← 上一帖](300-re-alert-upgrade-to-0-3-6-asap.md) · [返回帖文索引](README.md) · [下一帖 →](302-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
