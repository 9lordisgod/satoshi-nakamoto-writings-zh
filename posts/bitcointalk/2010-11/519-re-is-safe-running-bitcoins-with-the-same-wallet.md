# 回复：在多台电脑上同时用同一个钱包运行比特币安全吗？

> **原文标题**：Re: Is safe running bitcoins with the same wallet on more computers simultaneously?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-28 18:06 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1986.msg25154#msg25154> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/519/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/251/#5> |
| 主题帖 | 在多台电脑上同时用同一个钱包运行比特币安全吗？（topic 1986）· [本项目中该主题帖的首帖](519-re-is-safe-running-bitcoins-with-the-same-wallet.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1986.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/251/) |

---

## 译文

**引用**

> 会自动同步吗？

绝对不会。不建议也不支持使用多份 wallet.dat 副本，事实上 Bitcoin 的整体设计就是为了防止这种用法。两份副本都会被搞坏。

如果你想把生成的比特币归拢进一个钱包，现在更好的办法是在其余那几台机器上运行 getwork 矿工程序。jgarzik 有一个 CPU 矿工，支持 tcatm 的 4 路 SSE2，所以在 Windows 上，如果你的 CPU 是 AMD 或较新的 Intel（core 3、5 或 7），速度最高可达内置 SHA 实现的两倍。

新的演示版 CPU 矿工已可用：

[http://bitcointalk.org/index.php?topic=1925.0](http://bitcointalk.org/index.php?topic=1925.0)

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**Quote**

> Will it be synchronized automatically?

Very much not.  Using multiple copies of wallet.dat is not recommended or supported, in fact all of Bitcoin is designed to defeat that.  Both copies will get screwed up.

If you're trying to consolidate your generated coins into one wallet, a better solution now is to run getwork miners on the additional systems.  jgarzik has a CPU miner, and it supports tcatm's 4-way SSE2, so on Windows it's up to twice as fast as the built-in SHA if you have an AMD or recent Intel (core 3, 5 or 7).

New demonstration CPU miner available:

[http://bitcointalk.org/index.php?topic=1925.0](http://bitcointalk.org/index.php?topic=1925.0)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1986.msg25154#msg25154>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/519/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Is safe running bitcoins with the same wallet on more computers simultaneously?", BitcoinTalk, November 28, 2010. <https://bitcointalk.org/index.php?topic=1986.msg25154#msg25154>
- **引用译文**：中本聪：《回复：在多台电脑上同时用同一个钱包运行比特币安全吗？》，BitcoinTalk 论坛，2010 年 11 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/519-re-is-safe-running-bitcoins-with-the-same-wallet.md>

---

[← 上一帖](518-re-rfc-ship-block-chain-1-74000-with-release.md) · [返回帖文索引](README.md) · [下一帖 →](520-re-rfc-ship-block-chain-1-74000-with-release.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
