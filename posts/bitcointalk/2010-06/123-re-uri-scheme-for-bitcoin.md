# 回复：比特币的 URI 方案

> **原文标题**：Re: URI-scheme for bitcoin  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-16 00:15 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=55.msg1596#msg1596> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/123/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/30/#13> |
| 主题帖 | 比特币的 URI 方案（topic 55）· [本项目中该主题帖的首帖](../2010-02/073-re-uri-scheme-for-bitcoin.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=55.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/30/) |

---

## 译文

[http://127.0.0.1:8330/?to=domain.com&amount=200.00&comment=order_12345](http://127.0.0.1:8330/?to=domain.com&amount=200.00&comment=order_12345)

或者

[http://127.0.0.1:8330/?to=](http://127.0.0.1:8330/?to=)&lt;bitcoinaddress>&lt;separatorchar>1.2.3.4&amount=200.00

不过，既然链接已经替你把要输入的东西都填好了，我看不出用域名地址代替比特币地址有什么太大好处。用比特币地址的话，用户没法发出不明付款；在拿到一个正确的比特币地址之前，他们根本无法付款。

按域名发送的好处在于，你可以直观地核实款项是付给谁的。

更关键的一个问题是：万一浏览器不被允许连接 127.0.0.1，该怎么办：

[http://bitcointalk.org/index.php?topic=63.msg1589#msg1589](http://bitcointalk.org/index.php?topic=63.msg1589#msg1589)

如果真是这样，那那个里面带 127.0.0.1 的 freenet 链接示例又怎么说？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

[http://127.0.0.1:8330/?to=domain.com&amount=200.00&comment=order_12345](http://127.0.0.1:8330/?to=domain.com&amount=200.00&comment=order_12345)

or

[http://127.0.0.1:8330/?to=](http://127.0.0.1:8330/?to=)&lt;bitcoinaddress>&lt;separatorchar>1.2.3.4&amount=200.00

But as long as the link is already doing the typing for you, I don't see much benefit in using a domain address instead of bitcoin address.  With a bitcoin address, the user can't send an unidentified payment.  They can't send payment until they've been given a correct bitcoin address to send to.

What would be nice about sending by domain is you could visually verify who it's going to.

A more crucial issue is what if the browser isn't allowed to connect to 127.0.0.1:

[http://bitcointalk.org/index.php?topic=63.msg1589#msg1589](http://bitcointalk.org/index.php?topic=63.msg1589#msg1589)

and if that's true, then what about that example freenet link that had 127.0.0.1 in it?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=55.msg1596#msg1596>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/123/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: URI-scheme for bitcoin", BitcoinTalk, June 16, 2010. <https://bitcointalk.org/index.php?topic=55.msg1596#msg1596>
- **引用译文**：中本聪：《回复：比特币的 URI 方案》，BitcoinTalk 论坛，2010 年 6 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/123-re-uri-scheme-for-bitcoin.md>

---

[← 上一帖](122-re-what-is-the-incentive-to-collect-transactions.md) · [返回帖文索引](README.md) · [下一帖 →](124-re-website-translations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
