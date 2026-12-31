# 回复：0.3.18 版本

> **原文标题**：Re: Version 0.3.18  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-09 15:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2162.msg28549#msg28549> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/529/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/254/#39> |
| 主题帖 | 0.3.18 版本（topic 2162）· [本项目中该主题帖的首帖](526-version-0-3-18.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2162.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/254/) |

---

## 译文

当我意识到新增交易类型可以有多快之后，我在白名单这件事上也转而同意 Gavin 的看法了。

**[引用 nanotube 的发言（December 09, 2010, 06:19:05 AM）](https://bitcointalk.org/index.php?topic=2162.msg28434#msg28434)**

> 为什么不让大家都省省事，直接允许在交易里带上比如说 64 或 128 字节的随机数据呢？

这已经可以做到了。&lt;pubkey> OP\_CHECKSIG。&lt;pubkey> 可以是 33 到 120 字节。

我也支持增加第三种交易类型，用于时间戳哈希大小的任意数据。反正现在也已经能做到，不提供这种类型没有意义。它可以让节点知道不必费心去为它建立索引。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I came to agree with Gavin about whitelisting when I realized how quickly new transaction types can be added.

**[Quote from: nanotube on December 09, 2010, 06:19:05 AM](https://bitcointalk.org/index.php?topic=2162.msg28434#msg28434)**

> why not make it easier on everyone and just allow say, 64 or 128 bytes of random data in a transaction?

That's already possible.  &lt;pubkey> OP\_CHECKSIG.  &lt;pubkey> can be 33 to 120 bytes.

I also support a third transaction type for timestamp hash sized arbitrary data.  There's no point not having one since you can already do it anyway.  It would tell nodes they don't need to bother to index it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2162.msg28549#msg28549>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/529/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Version 0.3.18", BitcoinTalk, December 9, 2010. <https://bitcointalk.org/index.php?topic=2162.msg28549#msg28549>
- **引用译文**：中本聪：《回复：0.3.18 版本》，BitcoinTalk 论坛，2010 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/529-re-version-0-3-18.md>

---

[← 上一帖](528-re-version-0-3-18.md) · [返回帖文索引](README.md) · [下一帖 →](530-re-json-rpc-method-idea-list-transactions-newer.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
