# 回复：建议：允许在发送比特币时附带短消息？

> **原文标题**：Re: Suggestion: Allow short messages to be sent together with bitcoins ?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-23 19:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1545.msg18250#msg18250> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/496/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/239/#10> |
| 主题帖 | 建议：允许在发送比特币时附带短消息？（topic 1545）· [本项目中该主题帖的首帖](496-re-suggestion-allow-short-messages-to-be-sent.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1545.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/239/) |

---

## 译文

ECDSA 不能加密消息，只能用来签名。

把永久记录下来的明文消息放在那里让所有人都能看到，是不明智的。那样早晚会出事。

如果要做消息系统，它应该是与比特币网络并行的一个独立系统。消息不应被记录在区块链里。消息可以用比特币地址的密钥对来签名，以证明它们来自谁。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

ECDSA can't encrypt messages, only sign signatures.

It would be unwise to have permanently recorded plaintext messages for everyone to see.  It would be an accident waiting to happen.

If there's going to be a message system, it should be a separate system parallel to the bitcoin network.  Messages should not be recorded in the block chain.  The messages could be signed with the bitcoin address keypairs to prove who they're from.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1545.msg18250#msg18250>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/496/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Suggestion: Allow short messages to be sent together with bitcoins ?", BitcoinTalk, October 23, 2010. <https://bitcointalk.org/index.php?topic=1545.msg18250#msg18250>
- **引用译文**：中本聪：《回复：建议：允许在发送比特币时附带短消息？》，BitcoinTalk 论坛，2010 年 10 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/496-re-suggestion-allow-short-messages-to-be-sent.md>

---

[← 上一帖](495-re-win7-64bit-since-last-patch-tues-now-crashes.md) · [返回帖文索引](README.md) · [下一帖 →](497-re-multiple-wallets-one-computer.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
