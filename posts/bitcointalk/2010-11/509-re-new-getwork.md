# 回复：新的 getwork

> **原文标题**：Re: New getwork  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-24 17:21 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1901.msg24095#msg24095> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/509/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/246/#11> |
| 主题帖 | 新的 getwork（topic 1901）· [本项目中该主题帖的首帖](507-new-getwork.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1901.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/246/) |

---

## 译文

**[引用 jgarzik 的发言（November 24, 2010, 04:47:42 AM）](https://bitcointalk.org/index.php?topic=1901.msg24008#msg24008)**

> 我怀疑 ByteReverse 有些古怪（或者根本没做）。'data' 和 'nonce' 是否必须做字节反转、以什么方式反转，非常不明确。

字节反转由 getwork 来完成。midstate、data 和 hash1 都已经是大端序（big-endian），你传回的 data 也仍然保持大端序，所以你全程用大端序工作，不需要做任何字节反转。它们与传给 ScanHash_ 函数的数据相同。你可以把 midstate、data 和 hash1 放进按 16 字节对齐的缓冲区，然后传给某个 ScanHash_ 函数，比如 ScanHash(pmidstate, pdata + 64, phash1, nHashesDone)。如果找到了 nonce，就把它补写进 data，然后调用 getwork。

或许我应该把 ScanHash_ 函数改成使用 pdata 而不是 pdata + 64，这样两边就一致了。

target 是小端序（little endian），本意是与 m0mchil 的做法一致。（如果不是，那就应该修正。）那是唯一需要你自己做字节反转的情形。我想你应该这样写：if ByteReverse((unsigned int*)hash[6]) &lt; (unsigned int*)target[6]。

**[引用 DiabloD3 的发言（November 24, 2010, 11:31:11 AM）](https://bitcointalk.org/index.php?topic=1901.msg24050#msg24050)**

> Satoshi，请修复你的 getwork 实现，让它符合 m0mchill 的规范

这就是新的规范。把你的矿工程序更新为使用它应该不难。

具体变化如下：

- 当你提交一个可能命中的结果时，它不会返回工作数据；只有在不带参数调用时才会返回。

- block 字段被拆分成了 data 和 hash1。

- state 更名为 midstate，以保持一致。

- 不再需要 extranonce。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: jgarzik on November 24, 2010, 04:47:42 AM](https://bitcointalk.org/index.php?topic=1901.msg24008#msg24008)**

> I suspect something weird going on with ByteReverse (or lack thereof).  It's quite unclear whether or not 'data' and 'nonce' must be byte-reversed, and in what way.

getwork does the byte-reversing.  midstate, data and hash1 are already big-endian, and you pass data back still big-endian, so you work in big-endian and don't have to do any byte-reversing.  They're the same data that is passed to the ScanHash_ functions.  You can take midstate, data and hash1, put them in 16-byte aligned buffers and pass them to a ScanHash_ function, like ScanHash(pmidstate, pdata + 64, phash1, nHashesDone).  If a nonce is found, patch it into data and call getwork.

I should probably change the ScanHash_ functions to use pdata instead of pdata + 64 so they're consistent.

target is little endian, it's supposed to be the same as how m0mchil's did it.  (if it's not, then it should be fixed)  That's the only case where you would use byte reverse.  I think you do it like: if ByteReverse((unsigned int*)hash[6]) &lt; (unsigned int*)target[6].

**[Quote from: DiabloD3 on November 24, 2010, 11:31:11 AM](https://bitcointalk.org/index.php?topic=1901.msg24050#msg24050)**

> Satoshi, please fix your implementation of getwork so it complies with m0mchill's specification

This is the new spec.  It shouldn't be hard to update your miner to use it.

The changes are:

- It does not return work when you submit a possible hit, only when called without parameter.

- The block field has been split into data and hash1.

- state renamed to midstate for consistency.

- extranonce not needed.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1901.msg24095#msg24095>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/509/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: New getwork", BitcoinTalk, November 24, 2010. <https://bitcointalk.org/index.php?topic=1901.msg24095#msg24095>
- **引用译文**：中本聪：《回复：新的 getwork》，BitcoinTalk 论坛，2010 年 11 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/509-re-new-getwork.md>

---

[← 上一帖](508-re-new-getwork.md) · [返回帖文索引](README.md) · [下一帖 →](510-re-opencl-miner-for-the-masses.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
