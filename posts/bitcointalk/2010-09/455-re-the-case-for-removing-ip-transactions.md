# 回复：理由：移除 IP 交易

> **原文标题**：Re: The case for removing IP transactions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-19 21:49 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1048.msg13219#msg13219> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/455/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/220/#9> |
| 主题帖 | 理由：移除 IP 交易（topic 1048）· [本项目中该主题帖的首帖](455-re-the-case-for-removing-ip-transactions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1048.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/220/) |

---

## 译文

除非你明确打算使用它，否则最好把按 IP 接收禁用掉。这是一大片没人使用的暴露面，默认没必要开放。

在店铺收款的场景里，你通常只希望顾客通过你的自动化系统付款，这套系统只下发与特定订单和账户关联的比特币地址。自愿发到服务器 IP 地址的、身份不明的随机付款帮不上任何忙。

总的来说，按 IP 发送的有用场景很有限。如果不用代理直接连接，中间人（man-in-the-middle）风险或许还能忍受，但毫无隐私可言。如果使用保护隐私的代理，中间人风险又高得无法接受。就算我们大费周章实现了 SSL，通常也只有大型商户才肯费事去弄 CA 证书，而且这些场景里大多数用比特币地址仍然更好。

我已把这个改动上传到 SVN rev 156。启用它的开关是 "-allowreceivebyip"。

用这个版本的发送方会收到错误信息 "Recipient is not accepting transactions sent by IP address"（接收方不接受按 IP 地址发送的交易）。旧版本的发送方会收到 "Transfer was not accepted"（转账未被接受）。

我给这个开关换了个名字，因为 "-allowiptransactions" 听起来像把发送也包括在内。要是有更好的开关名字，我们可以再改。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Probably best to disable receiving by IP unless you specifically intend to use it.  This is a lot of surface area that nobody uses that doesn't need to be open by default.

In storefront cases, you would typically only want customers to send payments through your automated system that only hands out bitcoin addresses associated with particular orders and accounts.  Random unidentified payments volunteered to the server's IP address would be unhelpful.

In general, sending by IP has limited useful cases.  If connecting directly without a proxy, the man-in-the-middle risk may be tolerable, but no privacy.  If you use a privacy proxy, man-in-the-middle risk is unacceptably high.  If we went to all the work of implementing SSL, only large storefronts usually go to the trouble of getting a CA cert, but most of those cases would still be better off to use bitcoin addresses.

I uploaded this change to SVN rev 156.  The switch to enable is "-allowreceivebyip".

Senders with this version will get the error "Recipient is not accepting transactions sent by IP address".  Older version senders will get "Transfer was not accepted".

I used a different name for the switch because "-allowiptransactions" sounds like it includes sending.  If there's a better name for the switch, we can change it again.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1048.msg13219#msg13219>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/455/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: The case for removing IP transactions", BitcoinTalk, September 19, 2010. <https://bitcointalk.org/index.php?topic=1048.msg13219#msg13219>
- **引用译文**：中本聪：《回复：理由：移除 IP 交易》，BitcoinTalk 论坛，2010 年 9 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/455-re-the-case-for-removing-ip-transactions.md>

---

[← 上一帖](454-re-bug-usr-bin-bitcoind.md) · [返回帖文索引](README.md) · [下一帖 →](456-re-message-encryption-as-a-built-in-feature.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
