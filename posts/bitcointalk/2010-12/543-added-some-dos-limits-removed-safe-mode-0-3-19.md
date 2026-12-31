# 增加了一些 DoS 限制，移除了安全模式（0.3.19）

> **原文标题**：Added some DoS limits, removed safe mode (0.3.19)  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-12 18:22 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2228.msg29479#msg29479> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/543/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/260/#1> |
| 主题帖 | 增加了一些 DoS 限制，移除了安全模式（0.3.19）（topic 2228）· [本项目中该主题帖的首帖](543-added-some-dos-limits-removed-safe-mode-0-3-19.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2228.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/260/) |

---

## 译文

在 DoS 方面还有更多工作要做，但我先把手头已有的东西快速构建出一版，以备需要，然后再去尝试更复杂的思路。这次的构建版本是 0.3.19。

- 增加了一些 DoS 控制措施

正如 Gavin 和我此前明确说过的，这个软件对 DoS 攻击毫无抵抗力。这只是其中一项改进，但能发起攻击的途径仍然多得数不过来。

-limitfreerelay 这部分我暂时留作一个开关，如果你需要，它就在那里。

- 移除了“安全模式”警报

“安全模式”警报是 0.3.9 溢出 bug 之后的一项临时措施。我们尽可以说，用户直接带上 "-disablesafemode" 运行就行了；但为了体面起见，最好干脆没有这个东西。它从来就没打算作为一个长期功能。安全模式仍可能在看到一条更长（累计工作量证明更多）的无效区块链时被触发。

构建版本：

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.19/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.19/)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

There's more work to do on DoS, but I'm doing a quick build of what I have so far in case it's needed, before venturing into more complex ideas.  The build for this is version 0.3.19.

- Added some DoS controls

As Gavin and I have said clearly before, the software is not at all resistant to DoS attack.  This is one improvement, but there are still more ways to attack than I can count.

I'm leaving the -limitfreerelay part as a switch for now and it's there if you need it.

- Removed "safe mode" alerts

"safe mode" alerts was a temporary measure after the 0.3.9 overflow bug.  We can say all we want that users can just run with "-disablesafemode", but it's better just not to have it for the sake of appearances.  It was never intended as a long term feature.  Safe mode can still be triggered by seeing a longer (greater total PoW) invalid block chain.

Builds:

[http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.19/](http://sourceforge.net/projects/bitcoin/files/Bitcoin/bitcoin-0.3.19/)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2228.msg29479#msg29479>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/543/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Added some DoS limits, removed safe mode (0.3.19)", BitcoinTalk, December 12, 2010. <https://bitcointalk.org/index.php?topic=2228.msg29479#msg29479>
- **引用译文**：中本聪：《增加了一些 DoS 限制，移除了安全模式（0.3.19）》，BitcoinTalk 论坛，2010 年 12 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/543-added-some-dos-limits-removed-safe-mode-0-3-19.md>

---

[← 上一帖](542-re-pc-world-article-on-bitcoin.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
