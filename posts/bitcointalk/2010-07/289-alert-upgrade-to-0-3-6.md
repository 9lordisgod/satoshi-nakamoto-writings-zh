# *** 警报 *** 请升级到 0.3.6

> **原文标题**：*** ALERT *** Upgrade to 0.3.6  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-29 19:13 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=626.msg6451#msg6451> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/289/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/#1> |
| 主题帖 | *** 警报 *** 请升级到 0.3.6（topic 626）· [本项目中该主题帖的首帖](289-alert-upgrade-to-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=626.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/) |

---

## 译文

请尽快升级到 0.3.6！我们修复了一个实现上的 bug：伪造的交易有可能被显示成已接受。在你升级到 0.3.6 版本之前，请不要把 Bitcoin 交易当作付款来接受！

如果你无法马上升级到 0.3.6，最好先把你的 Bitcoin 节点关掉，直到升级完为止。

0.3.6 里还有更快的哈希计算：

- 感谢 tcatm 的 midstate 缓存优化

- 感谢 BlackEye 的 Crypto++ 汇编版 SHA-256

生成速度总共提升 2.4 倍。

下载地址：

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.6/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.6/)

Windows 和 Linux 用户：如果你用的还是 0.3.5，仍然需要升级到 0.3.6。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Please upgrade to 0.3.6 ASAP!  We fixed an implementation bug where it was possible that bogus transactions could be displayed as accepted.  Do not accept Bitcoin transactions as payment until you upgrade to version 0.3.6!

If you can't upgrade to 0.3.6 right away, it's best to shut down your Bitcoin node until you do.

Also in 0.3.6, faster hashing:

- midstate cache optimisation thanks to tcatm

- Crypto++ ASM SHA-256 thanks to BlackEye

Total generating speedup 2.4x faster.

Download:

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.6/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.6/)

Windows and Linux users: if you got 0.3.5 you still need to upgrade to 0.3.6.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=626.msg6451#msg6451>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/289/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "*** ALERT *** Upgrade to 0.3.6", BitcoinTalk, July 29, 2010. <https://bitcointalk.org/index.php?topic=626.msg6451#msg6451>
- **引用译文**：中本聪：《*** 警报 *** 请升级到 0.3.6》，BitcoinTalk 论坛，2010 年 7 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/289-alert-upgrade-to-0-3-6.md>

---

[← 上一帖](288-re-wiki-registration-email.md) · [返回帖文索引](README.md) · [下一帖 →](290-re-alert-version-0-3-6.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
