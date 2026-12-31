# 回复：用主机名代替 IP 地址

> **原文标题**：Re: Hostnames instead of IP Addresses  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-02 18:18 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=158.msg1322#msg1322> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/114/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/60/#6> |
| 主题帖 | 用主机名代替 IP 地址（topic 158）· [本项目中该主题帖的首帖](114-re-hostnames-instead-of-ip-addresses.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=158.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/60/) |

---

## 译文

目前按 IP 发送的方式用处不大：它会直接连接到那个 IP，你可能想用 TOR 来保持匿名，但那样一来，连接又完全可能被窃听、被中间人攻击。

未来按 IP 发送的计划，是把它做成比特币地址加 IP 的形式，比如：

1auaDZCFYqaGx4FKS5WenNfurk2SkoDu4h&lt;someseparatorcharacter>1.2.3.4

或者

1auaDZCFYqaGx4FKS5WenNfurk2SkoDu4h&lt;someseparatorcharacter>domain.com

我需要大家为分隔字符出出主意。":" 是一个候选，但 IPv6 里本来就有 :，可能会弄混。最好是选一个 URL 参数里允许使用的字符。

我想让连接使用 SSL，用比特币地址的公钥作为证书。这样你就能确定连接到的正是你想连的人，并且加密是安全的。比特币地址不会用于交易，只用于身份验证。一个新的比特币地址会通过 SSL 连接发送过来。

既然经过了身份验证，允许 IP 地址写成域名也就是安全的了。需要注意的是，如果使用了代理，要让它用 socks4a 而不是 DNS 查询。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

The current sending by IP is not very useful: it connects to the IP, so you'd like to use TOR for anonymity, but then it can totally be eavesdropped and man-in-the-middled.

The future plan for sending to an IP is to make it a bitcoin address plus IP, like:

1auaDZCFYqaGx4FKS5WenNfurk2SkoDu4h&lt;someseparatorcharacter>1.2.3.4

or

1auaDZCFYqaGx4FKS5WenNfurk2SkoDu4h&lt;someseparatorcharacter>domain.com

I need suggestions for the separator character.  ":" is a candidate, but IPv6 has : in it and that might get confusing.  Something that's allowed in url parameters would be nice.

I want to use SSL for the connection, using the bitcoin address' public key as the cert.  You would be certain you're connected to who you thought, and safely encrypted.  The bitcoin address would not be used for the transaction, only for authentication.  A new generated bitcoin address would be sent through the SSL connection.

Since it's authenticated, it would then be safe to allow the IP address to be a domain name.  Some care taken that if a proxy is used, it uses socks4a instead of DNS lookup.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=158.msg1322#msg1322>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/114/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Hostnames instead of IP Addresses", BitcoinTalk, June 2, 2010. <https://bitcointalk.org/index.php?topic=158.msg1322#msg1322>
- **引用译文**：中本聪：《回复：用主机名代替 IP 地址》，BitcoinTalk 论坛，2010 年 6 月 2 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/114-re-hostnames-instead-of-ip-addresses.md>

---

（已是第一帖） · [返回帖文索引](README.md) · [下一帖 →](115-re-proof-of-work-difficulty-increasing.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
