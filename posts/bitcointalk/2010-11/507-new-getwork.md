# 新的 getwork

> **原文标题**：New getwork  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-23 19:50 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1901.msg23876#msg23876> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/507/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/246/#1> |
| 主题帖 | 新的 getwork（topic 1901）· [本项目中该主题帖的首帖](507-new-getwork.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1901.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/246/) |

---

## 译文

我把 m0mchil 的 getwork 重新设计后上传到了 SVN rev 189（版本 31601）

m0mchil 的外置比特币矿工思路已经解决了很多问题。GPU 编程还不成熟、编译起来也麻烦，而我并不想给构建增加额外的依赖。getwork 让这些问题可以分开解决：不同的硬件和操作系统可以使用不同的程序。还有一个便利之处：服务器集群可以只运行一个 Bitcoin 节点，其余机器只运行 getwork 客户端。

接口有几处变化：

getwork [data]

如果未指定 [data]，返回供计算的已格式化哈希数据：

"midstate" : 对数据前半部分进行哈希后得到的预计算哈希状态

"data" : 区块数据

"hash1" : 用于第二次哈希的已格式化哈希缓冲区

"target" : 小端序（little endian）的哈希目标值

如果指定了 [data]，就尝试求解该区块，成功则返回 true。[data] 与之前在 "data" 字段里返回的那 128 字节区块数据相同，只是其中的 nonce 被改过。

注意：

- 当你提交一个可能命中的结果时，它不会返回工作数据；只有在不带参数调用时才会返回。

- block 字段被拆分成了 data 和 hash1。

- data 为 128 字节，其中包含已由 midstate 哈希过的前半部分。

- hash1 每次都相同，但为了方便仍然一并返回。

- "ThreadRPCServer method=getwork" 的日志记录已被禁用，否则日志里会有太多垃圾信息。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I uploaded a redesign of m0mchil's getwork to SVN rev 189 (version 31601)

m0mchil's external bitcoin miner idea has solved a lot of problems.  GPU programming is immature and hard to compile, and I didn't want to add additional dependencies to the build.  getwork allows these problems to be solved separately, with different programs for different hardware and OSes.  It's also convenient that server farms can run a single Bitcoin node and the rest only run getwork clients.

The interface has a few changes:

getwork [data]

If [data] is not specified, returns formatted hash data to work on:

"midstate" : precomputed hash state after hashing the first half of the data

"data" : block data

"hash1" : formatted hash buffer for second hash

"target" : little endian hash target

If [data] is specified, tries to solve the block and returns true if it was successful.  [data] is the same 128 byte block data that was returned in the "data" field, but with the nonce changed.

Notes:

- It does not return work when you submit a possible hit, only when called without parameter.

- The block field has been separated into data and hash1.

- data is 128 bytes, which includes the first half that's already hashed by midstate.

- hash1 is always the same, but included for convenience.

- Logging of "ThreadRPCServer method=getwork" is disabled, it would be too much junk in the log.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1901.msg23876#msg23876>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/507/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "New getwork", BitcoinTalk, November 23, 2010. <https://bitcointalk.org/index.php?topic=1901.msg23876#msg23876>
- **引用译文**：中本聪：《新的 getwork》，BitcoinTalk 论坛，2010 年 11 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/507-new-getwork.md>

---

[← 上一帖](506-re-opencl-miner-for-the-masses.md) · [返回帖文索引](README.md) · [下一帖 →](508-re-new-getwork.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
