# 回复：用主机名代替 IP 地址

> **原文标题**：Re: Hostnames instead of IP Addresses  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-14 19:53 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=158.msg1582#msg1582> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/118/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/60/#15> |
| 主题帖 | 用主机名代替 IP 地址（topic 158）· [本项目中该主题帖的首帖](114-re-hostnames-instead-of-ip-addresses.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=158.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/60/) |

---

## 译文

关于普通在线商家的场景，SirArthur 说得很有道理，而按 IP 发送选项更适合的正是这种场景。在这种场景下，商家会把服务器放在一个固定 IP 上，并拥有自己的域名和 SSL 证书。

我们可以不按 IP 连接，而是通过 SSL 连到域名，利用现有的 CA 基础设施来验证你连接的确实是该域名的所有者。

用户向 domain.com 付款（或者用 [www.domain.com](http://www.domain.com) 也行）。这样会非常自然，用户能看到并核实自己输入的正是他们打算付款的对象。

有了 SSL，TOR 用户用起来也是安全的。

问题是，我想商家仍然更愿意用比特币地址，这样他们才能确切知道这笔付款是买什么的。你根本不能指望用户在备注栏里填对内容、用来说明这笔交易。只有当我们做出 mailto 那种风格的链接、能预先把订单号填进备注栏时，这才算接近实用；但那样的链接，照样也可以就是一个比特币地址。

仅仅在 domain.com 上开一台开放的 bitcoin 服务器、让用户把不明付款发过去，风险实在太大。普通用户还不习惯“付款还得说明用途”这种想法。商家会收到太多空白付款，然后一周之后接踵而来的就是“我付过钱了，我的东西呢？！”

付款流程里确实有一个环节：接收方在接受付款之前先核验订单。如果付款里不含有效的订单号，它可以拒收并返回一条错误信息。不过，这需要把定制代码与 bitcoin 服务器集成到相当深的程度，难度不小。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SirArthur has a good point about the normal online merchant case, which is what the send-by-IP option is more suited to.  This is the case where the merchant will have a server on a static IP and their own domain name and SSL cert.

Instead of connecting by IP, we can connect to a domain name by SSL, using the existing CA infrastructure to authenticate that you're connected to the owner of that domain.

The user would send to domain.com (or [www.domain.com](http://www.domain.com) is ok too).  That would be very natural and users could see and verify that what they entered is who they intend to pay.

The SSL also makes it safe for TOR users.

Problem is, I think merchants would still prefer to use bitcoin addresses to be certain they know what the payment is for.  You simply cannot count on users to enter the right thing in the comment fields to identify the transaction.  It would only approach practical if we had a mailto style link that prepopulates the comment field with the order number, but then the link could just as well be a bitcoin address.

Just having an open bitcoin server at domain.com that users could send unidentified payments to would be too much of a liability.  Regular users aren't used to the idea of having to identify the payment.  Merchants would get too many blank payments followed by "I paid you, where's my stuff?!" a week later.

The payment sequence does have a step where the receiver verifies the order before accepting it.  It can reject the payment and return an error message if it doesn't contain a valid order number.  That would require a difficult level of integration of custom code with the bitcoin server though.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=158.msg1582#msg1582>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/118/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Hostnames instead of IP Addresses", BitcoinTalk, June 14, 2010. <https://bitcointalk.org/index.php?topic=158.msg1582#msg1582>
- **引用译文**：中本聪：《回复：用主机名代替 IP 地址》，BitcoinTalk 论坛，2010 年 6 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/118-re-hostnames-instead-of-ip-addresses.md>

---

[← 上一帖](117-re-on-irc-bootstrapping.md) · [返回帖文索引](README.md) · [下一帖 →](119-re-dealing-with-sha-256-collisions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
