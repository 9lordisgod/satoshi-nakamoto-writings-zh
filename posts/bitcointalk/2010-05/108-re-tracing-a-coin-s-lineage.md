# 回复：追溯一枚币的流转脉络

> **原文标题**：Re: Tracing a coin's lineage  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-26 18:51 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=154.msg1254#msg1254> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/108/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/58/#6> |
| 主题帖 | 追溯一枚币的流转脉络（topic 154）· [本项目中该主题帖的首帖](108-re-tracing-a-coin-s-lineage.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=154.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/58/) |

---

## 译文

**[引用 Xunie 的发言（May 26, 2010, 12:50:04 AM）](https://bitcointalk.org/index.php?topic=154.msg1242#msg1242)**

> 难道我们不能强制用户使用一个新地址来收款吗？
>
> 每次收到付款，就在地址栏里显示另一个比特币地址。（当然只针对通过比特币地址进行的交易，不含 IP，因为对 IP 那样做毫无用处，对吧？）
>
> 实际的密钥仍会保留，以确保用户依然能收到那些把钱发往同一地址的人的付款。

这在我的待办清单上。我很快会让 "Your Bitcoin Address:"（你的比特币地址）窗口在显示的地址一收到钱时就自动更换。

对于 Web 应用的实现，我也推荐这种做法。我刚发了一些示例代码，给出了一种建议的实现方式。

SVN 上 0.2.4 之后的版本，地址栏旁边已经有一个 "New..." 按钮，鼓励大家也手动更换地址。

@theymos：就算别的都行不通，至少将来我们还可以退回到那个方案。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: Xunie on May 26, 2010, 12:50:04 AM](https://bitcointalk.org/index.php?topic=154.msg1242#msg1242)**

> Can't we force a user to use a new address for receiving payments?
>
> Every time a payment is received display another Bitcoin address in the address bar. (only transactions via Bitcoin addresses, NOT IPs of course, since that'd be useless, right?)
>
> The actual key would still be kept to ensure that the user would still receive payments of people sending to the same address.

This is on my list.  I will soon make the "Your Bitcoin Address:" window automatically change whenever you receive anything to the address displayed.

I'm also recommending this approach for the implementation of web apps.  I just posted some sample code showing a suggested way of implementing this.

Versions on SVN since 0.2.4 already have a "New..." button next to the address bar to encourage changing it manually too.

@theymos: If nothing else, we can fall back on that solution in the future.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=154.msg1254#msg1254>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/108/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Tracing a coin's lineage", BitcoinTalk, May 26, 2010. <https://bitcointalk.org/index.php?topic=154.msg1254#msg1254>
- **引用译文**：中本聪：《回复：追溯一枚币的流转脉络》，BitcoinTalk 论坛，2010 年 5 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/108-re-tracing-a-coin-s-lineage.md>

---

[← 上一帖](107-json-rpc-programming-tips-using-labels.md) · [返回帖文索引](README.md) · [下一帖 →](109-re-cli-bitcoin-generation.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
