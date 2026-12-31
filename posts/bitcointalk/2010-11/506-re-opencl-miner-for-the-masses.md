# 回复：面向大众的 OpenCL 矿工

> **原文标题**：Re: OpenCL miner for the masses  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-20 17:24 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1334.msg23097#msg23097> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/506/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/232/#213> |
| 主题帖 | 面向大众的 OpenCL 矿工（topic 1334）· [本项目中该主题帖的首帖](506-re-opencl-miner-for-the-masses.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1334.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/232/) |

---

## 译文

**[引用 m0mchil 的发言（November 20, 2010, 10:16:19 AM）](https://bitcointalk.org/index.php?topic=1334.msg23018#msg23018)**

> 已更新到 SVN 186

感谢 m0mchil 一直跟进更新！

各位 GPU 矿工，请尽快升级，遏制免费交易被滥用的问题！这个版本带有新的基于优先级的免费交易垃圾限制。

**[引用 m0mchil 的发言（November 16, 2010, 10:30:41 AM）](https://bitcointalk.org/index.php?topic=1334.msg22251#msg22251)**

> 刚刚更新到 SVN 181，修正了 getwork 补丁：在用新交易重建区块之间要等待 60 秒。这其实是原版客户端本来就有的行为，是补丁里不小心漏掉的。修复了每次 getwork 请求都占用大量 CPU 的问题（最近的交易垃圾泛滥让这个问题暴露了出来）。请升级。

在 SVN 184 之前，把交易组装进区块用的是 n^2 算法。新的高效单遍算法要快上几个数量级。（O(n) 对比 O(n^2)/2 算法，n=200 时可能快 10 到 100 倍）

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: m0mchil on November 20, 2010, 10:16:19 AM](https://bitcointalk.org/index.php?topic=1334.msg23018#msg23018)**

> updated to SVN 186

Thanks m0mchil for keeping up on the updates!

GPU miners, please upgrade as soon as possible to shut down the free transaction abuse!  This version has the new priority-based limit on free transaction spam.

**[Quote from: m0mchil on November 16, 2010, 10:30:41 AM](https://bitcointalk.org/index.php?topic=1334.msg22251#msg22251)**

> Just updated to SVN 181 and fixed getwork patch to wait 60 seconds between rebuilding the block with new transactions. This is actually the behavior of the original client, was forgotten in the patch by mistake.  Fixes heavy CPU usage on every getwork request (this became obvious with recent heavy transaction spam). Please upgrade.

Before SVN 184, compiling transactions into a block used an n^2 algorithm.  The new efficient single-pass algorithm is orders of magnitude quicker.  (O(n) vs O(n^2)/2 algorithm, n=200 maybe 10 to 100 times quicker)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1334.msg23097#msg23097>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/506/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: OpenCL miner for the masses", BitcoinTalk, November 20, 2010. <https://bitcointalk.org/index.php?topic=1334.msg23097#msg23097>
- **引用译文**：中本聪：《回复：面向大众的 OpenCL 矿工》，BitcoinTalk 论坛，2010 年 11 月 20 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/506-re-opencl-miner-for-the-masses.md>

---

[← 上一帖](505-re-transaction-spam-flood-attack-currently-under.md) · [返回帖文索引](README.md) · [下一帖 →](507-new-getwork.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
