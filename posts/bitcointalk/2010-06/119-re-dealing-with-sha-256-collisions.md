# 回复：应对 SHA-256 碰撞

> **原文标题**：Re: Dealing with SHA-256 Collisions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-14 20:39 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=191.msg1585#msg1585> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/119/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/68/#6> |
| 主题帖 | 应对 SHA-256 碰撞（topic 191）· [本项目中该主题帖的首帖](119-re-dealing-with-sha-256-collisions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=191.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/68/) |

---

## 译文

SHA-256 非常强。它可不像从 MD5 到 SHA1 那样只是渐进的一小步。除非出现某种重大的突破性攻击，它还能撑上几十年。

如果 SHA-256 被彻底攻破，我想我们可以就“麻烦开始之前诚实的区块链是什么”达成某种共识，把它锁定下来，然后用一个新的哈希函数从那里继续。

如果哈希是逐渐失效的，我们就可以有条不紊地过渡到新哈希。软件可以设定为从某个区块号之后开始改用新哈希。所有人都必须在那之前完成升级。软件还可以把所有旧区块的新哈希保存下来，确保无法用一个具有相同旧哈希的别的区块来顶替。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SHA-256 is very strong.  It's not like the incremental step from MD5 to SHA1.  It can last several decades unless there's some massive breakthrough attack.

If SHA-256 became completely broken, I think we could come to some agreement about what the honest block chain was before the trouble started, lock that in and continue from there with a new hash function.

If the hash breakdown came gradually, we could transition to a new hash in an orderly way.  The software would be programmed to start using a new hash after a certain block number.  Everyone would have to upgrade by that time.  The software could save the new hash of all the old blocks to make sure a different block with the same old hash can't be used.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=191.msg1585#msg1585>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/119/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Dealing with SHA-256 Collisions", BitcoinTalk, June 14, 2010. <https://bitcointalk.org/index.php?topic=191.msg1585#msg1585>
- **引用译文**：中本聪：《回复：应对 SHA-256 碰撞》，BitcoinTalk 论坛，2010 年 6 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/119-re-dealing-with-sha-256-collisions.md>

---

[← 上一帖](118-re-hostnames-instead-of-ip-addresses.md) · [返回帖文索引](README.md) · [下一帖 →](120-re-technical-clarifications.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
