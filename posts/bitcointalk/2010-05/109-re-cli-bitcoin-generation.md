# 回复：用命令行生成比特币

> **原文标题**：Re: CLI bitcoin generation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-26 20:09 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=145.msg1256#msg1256> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/109/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/54/#2> |
| 主题帖 | 用命令行生成比特币（topic 145）· [本项目中该主题帖的首帖](109-re-cli-bitcoin-generation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=145.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/54/) |

---

## 译文

**[引用 molybdenum 的发言（May 22, 2010, 06:44:20 PM）](https://bitcointalk.org/index.php?topic=145.msg1194#msg1194)**

> 加一个可选参数来指定该交易之后至少要经过多少个区块（getallreceived 1 对应现在的行为，或者直接用 getallreceived；多疑的人用 getallreceived 5，想立即确认就用 getallreceived 0）？

对，实际上就是这么回事。getallreceived 0 应该就能满足你的要求。（现在它已改名为 listreceivedbyaddress 0）默认是 1 个确认，但我认为现实中大多数数字商品和服务 0 确认就够了。正如你所说，如果需要多于 0 个确认，可以显示两个数字——未确认和可用余额——这样他们马上就能看到自己的交易已经完成。

listreceivedbyaddress [minconf=1] [includeempty=false]

[minconf] 是付款被计入所需的最少确认数。

[includeempty] 是否包含还没有收到过任何付款的地址。

返回一个由对象组成的数组，内容包括：

"address" : 接收地址

"label" : 接收地址的标签

"amount" : 该地址收到的总金额

"confirmations" : 所含最近一笔交易的确认数

如果你是用用户名给地址打标签，那就用 listreceivedbylabel。

到目前为止，我主要做的是面向 Web 商家的函数，至于远程管理无界面比特币生成器的那类功能，还没怎么顾上。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: molybdenum on May 22, 2010, 06:44:20 PM](https://bitcointalk.org/index.php?topic=145.msg1194#msg1194)**

> An optional parameter to specify the minimum number of blocks after that transaction (getallreceived 1 for current behavior, or just getallreceived, getallreceived 5 for the paranoid, getallreceived 0 for instant confirms)?

Yeah, that actually is what it is.  getallreceived 0 should do what you want.  (now it's renamed to listreceivedbyaddress 0)  The default is 1 confirmation, but I think in reality most digital goods and services can be 0 confirmations.  Like you say, if you need more than 0 confirmations, you could show two numbers, unconfirmed and available balance, so they immediately see their transaction went through.

listreceivedbyaddress [minconf=1] [includeempty=false]

[minconf] is the minimum number of confirmations before payments are included.

[includeempty] whether to include addresses that haven't received any payments.

Returns an array of objects containing:

"address" : receiving address

"label" : the label of the receiving address

"amount" : total amount received by the address

"confirmations" : number of confirmations of the most recent transaction included

or listreceivedbylabel if you're labelling addresses with their username.

So far I've concentrated on functions for web merchants, not so much on stuff for remote management of headless coin generators yet.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=145.msg1256#msg1256>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/109/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: CLI bitcoin generation", BitcoinTalk, May 26, 2010. <https://bitcointalk.org/index.php?topic=145.msg1256#msg1256>
- **引用译文**：中本聪：《回复：用命令行生成比特币》，BitcoinTalk 论坛，2010 年 5 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/109-re-cli-bitcoin-generation.md>

---

[← 上一帖](108-re-tracing-a-coin-s-lineage.md) · [返回帖文索引](README.md) · [下一帖 →](110-re-share-database-blocks.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
