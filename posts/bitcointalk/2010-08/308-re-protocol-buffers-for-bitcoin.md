# 回复：为 Bitcoin 采用 Protocol Buffers

> **原文标题**：Re: Protocol Buffers for Bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-02 20:22 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=632.msg7090#msg7090> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/308/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/147/#14> |
| 主题帖 | 为 Bitcoin 采用 Protocol Buffers（topic 632）· [本项目中该主题帖的首帖](308-re-protocol-buffers-for-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=632.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/147/) |

---

## 译文

我之所以不用 protocol buffers 或者 boost 的序列化，是因为它们看起来太复杂，没法做到绝对滴水不漏、安全可靠。它们的代码规模太大，没法通读一遍就确信不可能构造出某种会导致意外行为的输入。

我很讨厌重复造轮子，是不得已才自己写了序列化例程。我们现有的序列化格式尽量做到极简、扁平。输入流的构成方式没有任何多余的自由度。在任何一个位置，期望的都是数据结构里的下一个字段。仅有的选择空间，就是接收方所期望的那些。还有版本机制，所以升级是可能的。

CAddress 差不多是唯一一个预留了大量空间的对象。（大约 7 个字节用于标志位，另外 12 个字节留给将来可能的 IPv6 扩展）

我们已有的那些较大的东西，比如区块和交易，在体积上已经优化不出多少了。它们的数据主体是哈希、密钥和签名，这些都不可压缩。序列化本身的开销非常小，长度字段通常只有 1 个字节。

至于 Gavin 说的现成的 P2P 广播基础设施，我怀疑根本不存在这种东西。只需要广播功能的 P2P 系统很少。有一些库（比如 Chord）试图提供分布式哈希表基础设施，但那是一个庞大又困难的难题，我们既不需要也不想要。而且那些库装起来也比我们自己的麻烦得多。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The reason I didn't use protocol buffers or boost serialization is because they looked too complex to make absolutely airtight and secure.  Their code is too large to read and be sure that there's no way to form an input that would do something unexpected.

I hate reinventing the wheel and only resorted to writing my own serialization routines reluctantly.  The serialization format we have is as dead simple and flat as possible.  There is no extra freedom in the way the input stream is formed.  At each point, the next field in the data structure is expected.  The only choices given are those that the receiver is expecting.  There is versioning so upgrades are possible.

CAddress is about the only object with significant reserved space in it.  (about 7 bytes for flags and 12 bytes for possible future IPv6 expansion)

The larger things we have like blocks and transactions can't be optimized much more for size.  The bulk of their data is hashes and keys and signatures, which are uncompressible.  The serialization overhead is very small, usually 1 byte for size fields.

On Gavin's idea about an existing P2P broadcast infrastructure, I doubt one exists.  There are few P2P systems that only need broadcast.  There are some libraries like Chord that try to provide a distributed hash table infrastructure, but that's a huge difficult problem that we don't need or want.  Those libraries are also much harder to install than ourselves.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=632.msg7090#msg7090>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/308/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Protocol Buffers for Bitcoin", BitcoinTalk, August 2, 2010. <https://bitcointalk.org/index.php?topic=632.msg7090#msg7090>
- **引用译文**：中本聪：《回复：为 Bitcoin 采用 Protocol Buffers》，BitcoinTalk 论坛，2010 年 8 月 2 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/308-re-protocol-buffers-for-bitcoin.md>

---

[← 上一帖](307-re-4-hashes-parallel-on-sse2-cpus-for-0-3-6.md) · [返回帖文索引](README.md) · [下一帖 →](309-re-builds-for-ubuntu.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
