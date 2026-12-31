# 回复：我们接受比特币

> **原文标题**：Re: We accept Bitcoins  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-20 21:43 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=30.msg1169#msg1169> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/106/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/19/#50> |
| 主题帖 | 我们接受比特币（topic 30）· [本项目中该主题帖的首帖](106-re-we-accept-bitcoins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=30.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/19/) |

---

## 译文

**[引用 DataWraith 的发言（May 19, 2010, 07:52:42 PM）](https://bitcointalk.org/index.php?topic=30.msg1161#msg1161)**

> 我能插一句，问问为什么会是这样吗？在我看来，如果 Bitcoin 是用公钥密码学（public-key cryptography）来转移币的所有权，那要附带一条只有接收方才能读懂的短消息，应该是轻而易举的事。

接近，但不完全对。Bitcoin 用的是 EC-DSA，它只能做数字签名，做不了加密。RSA 两样都能做，但我没用它，因为它的体积要大上一个数量级，会很不实用。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: DataWraith on May 19, 2010, 07:52:42 PM](https://bitcointalk.org/index.php?topic=30.msg1161#msg1161)**

> Can I just butt in with a question on why that is? To me it seems that if Bitcoin uses public-key cryptography to transfer ownership of the coins, it should be a trivial matter to include a short message that is only readable by the recipient.

Almost but not quite.  Bitcoin uses EC-DSA, which can only do digital signing, not encryption.  RSA can do both, but I didn't use it because it's an order of magnitude bigger and would have been impractical.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=30.msg1169#msg1169>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/106/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: We accept Bitcoins", BitcoinTalk, May 20, 2010. <https://bitcointalk.org/index.php?topic=30.msg1169#msg1169>
- **引用译文**：中本聪：《回复：我们接受比特币》，BitcoinTalk 论坛，2010 年 5 月 20 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/106-re-we-accept-bitcoins.md>

---

[← 上一帖](105-re-ummmm-where-did-my-bitcoins-go.md) · [返回帖文索引](README.md) · [下一帖 →](107-json-rpc-programming-tips-using-labels.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
