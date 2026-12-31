# 回复：大崩溃

> **原文标题**：Re: Major Meltdown  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-27 19:06 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=202.msg1838#msg1838> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/160/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/73/#9> |
| 主题帖 | 大崩溃（topic 202）· [本项目中该主题帖的首帖](160-re-major-meltdown.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=202.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/73/) |

---

## 译文

下面是对一个类似问题的回答——关于如何从一次大崩溃中恢复。

[https://www.bitcoin.org/smf/index.php?topic=191.msg1585#msg1585](https://www.bitcoin.org/smf/index.php?topic=191.msg1585#msg1585)

**[引用 satoshi 的发言（June 14, 2010, 08:39:50 PM）](https://bitcointalk.org/index.php?topic=191.msg1585#msg1585)**

> 如果 SHA-256 彻底被攻破，我想我们可以就“麻烦开始之前哪一条才是诚实的区块链”达成共识，把它锁定，然后用一个新的哈希函数从那里继续。

>

> 如果哈希函数是逐渐失效的，我们可以有条不紊地过渡到新的哈希函数。软件会被编写成在某个区块编号之后开始使用新哈希，所有人都必须在那之前完成升级。软件可以把所有旧区块的新哈希保存下来，确保无法使用另一个具有相同旧哈希的区块。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Here's an answer to a similar question about how to recover from a major meltdown.

[https://www.bitcoin.org/smf/index.php?topic=191.msg1585#msg1585](https://www.bitcoin.org/smf/index.php?topic=191.msg1585#msg1585)

**[Quote from: satoshi on June 14, 2010, 08:39:50 PM](https://bitcointalk.org/index.php?topic=191.msg1585#msg1585)**

> If SHA-256 became completely broken, I think we could come to some agreement about what the honest block chain was before the trouble started, lock that in and continue from there with a new hash function.
>
> If the hash breakdown came gradually, we could transition to a new hash in an orderly way.  The software would be programmed to start using a new hash after a certain block number.  Everyone would have to upgrade by that time.  The software could save the new hash of all the old blocks to make sure a different block with the same old hash can't be used.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=202.msg1838#msg1838>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/160/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Major Meltdown", BitcoinTalk, June 27, 2010. <https://bitcointalk.org/index.php?topic=202.msg1838#msg1838>
- **引用译文**：中本聪：《回复：大崩溃》，BitcoinTalk 论坛，2010 年 6 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/160-re-major-meltdown.md>

---

[← 上一帖](159-re-1-3-almost-ready.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
