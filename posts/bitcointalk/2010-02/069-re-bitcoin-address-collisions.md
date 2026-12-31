# 回复：比特币地址碰撞

> **原文标题**：Re: Bitcoin Address Collisions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-23 16:26 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=62.msg443#msg443> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/69/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/36/#5> |
| 主题帖 | 比特币地址碰撞（topic 62）· [本项目中该主题帖的首帖](069-re-bitcoin-address-collisions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=62.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/36/) |

---

## 译文

每个比特币地址都有一对独立的公钥 / 私钥。你并没有一把能解锁一切的私钥。比特币地址是公钥的 160 位哈希，系统里的其他东西都是 256 位的。

如果真的发生碰撞，能碰出相同地址的人就可以花掉发到那个地址的任何钱。只是发到那个地址的钱而已，并非整个钱包。

如果你要故意制造一次碰撞，目前生成一个碰撞的比特币地址所需的时间是生成一个区块的 2^126 倍。你靠生成区块能赚到的钱要多得多。

随机种子的来源非常充分。在 Windows 上，它使用性能监视器（performance monitor）记录的全部数据，涵盖从你的电脑启动以来的每一项磁盘性能、网卡指标、CPU 时间、分页等。Linux 自带熵（entropy）收集器。除此之外，每次你在 Bitcoin 窗口里移动鼠标，你都在产生熵，而且还会从磁盘操作的计时中采集熵。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

There's a separate public/private keypair for every bitcoin address.  You don't have a single private key that unlocks everything.  Bitcoin addresses are a 160-bit hash of the public key, everything else in the system is 256-bit.

If there was a collision, the collider could spend any money sent to that address.  Just money sent to that address, not the whole wallet.

If you were to intentionally try to make a collision, it would currently take 2^126 times longer to generate a colliding bitcoin address than to generate a block.  You could have got a lot more money by generating blocks.

The random seed is very thorough.  On Windows, it uses all the performance monitor data that measures every bit of disk performance, network card metrics, cpu time, paging etc. since your computer started.  Linux has a built-in entropy collector.  Adding to that, every time you move your mouse inside the Bitcoin window you're generating entropy, and entropy is captured from the timing of disk ops.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=62.msg443#msg443>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/69/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin Address Collisions", BitcoinTalk, February 23, 2010. <https://bitcointalk.org/index.php?topic=62.msg443#msg443>
- **引用译文**：中本聪：《回复：比特币地址碰撞》，BitcoinTalk 论坛，2010 年 2 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/069-re-bitcoin-address-collisions.md>

---

[← 上一帖](068-re-ui-improvements.md) · [返回帖文索引](README.md) · [下一帖 →](070-re-ui-improvements.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
