# Bitcoin：P2P 货币的开源实现

> **原文标题**：Bitcoin open source implementation of P2P currency  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：P2P Foundation 论坛  
> **发表时间**：2009-02-18 20:50 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://p2pfoundation.ning.com/xn/detail/2003008:Comment:9562> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/3/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/threads/1/#7> |
| 主题帖 | Bitcoin：P2P 货币的开源实现 · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/threads/1/) |

---

## 译文

它是一个全球性的分布式数据库，数据库的新增内容须经多数人同意，他们遵循的是这样一套规则：

- 每当有人找到工作量证明（proof-of-work）来生成区块，就会得到一些新币

- 工作量证明难度每两周调整一次，以全网平均每小时 6 个区块为目标

- 每个区块发放的币每 4 年减半

可以说，币是由多数人发行的。发行数量有限，而且是预先确定的。

举例来说，如果有 1000 个节点，每小时只有 6 个节点能得到币，那你很可能要等上一个星期才会有所收获。

回答 Sepp 的问题：确实，没有谁去充当中央银行或美联储的角色，随着用户人数的增长来调整货币供应量。那样就需要一个可信方来确定价值，因为我不知道有什么办法能让软件知道事物在现实世界中的价值。如果存在某种聪明的办法，或者我们愿意信任某个人去主动管理货币供应量、把它钉住某种东西，那么规则本可以按此编写。

从这个意义上说，它更像一种贵金属。不是让供应量变动以保持价值不变，而是供应量预先确定，价值随之变动。随着用户数量的增长，每枚币的价值会上升。这里存在形成正反馈循环的潜力：用户增加，价值上涨，又可能吸引更多用户前来利用这种不断上涨的价值。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It is a global distributed database, with additions to the database by consent of the majority, based on a set of rules they follow:

- Whenever someone finds proof-of-work to generate a block, they get some new coins

- The proof-of-work difficulty is adjusted every two weeks to target an average of 6 blocks per hour (for the whole network)

- The coins given per block is cut in half every 4 years

You could say coins are issued by the majority. They are issued in a limited, predetermined amount.

As an example, if there are 1000 nodes, and 6 get coins each hour, it would likely take a week before you get anything.

To Sepp's question, indeed there is nobody to act as central bank or federal reserve to adjust the money supply as the population of users grows. That would have required a trusted party to determine the value, because I don't know a way for software to know the real world value of things. If there was some clever way, or if we wanted to trust someone to actively manage the money supply to peg it to something, the rules could have been programmed for that.

In this sense, it's more typical of a precious metal. Instead of the supply changing to keep the value the same, the supply is predetermined and the value changes. As the number of users grows, the value per coin increases. It has the potential for a positive feedback loop; as users increase, the value goes up, which could attract more users to take advantage of the increasing value.

</details>

---

## 来源与引用

- **原始出处**：<http://p2pfoundation.ning.com/xn/detail/2003008:Comment:9562>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/3/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin open source implementation of P2P currency", P2P Foundation, February 18, 2009. <http://p2pfoundation.ning.com/xn/detail/2003008:Comment:9562>
- **引用译文**：中本聪：《Bitcoin：P2P 货币的开源实现》，P2P Foundation 论坛，2009 年 2 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/p2p-foundation/003-bitcoin-open-source-implementation-of-p2p.md>

---

[← 上一帖](002-bitcoin-open-source-implementation-of-p2p.md) · [返回帖文索引](README.md) · [下一帖 →](004-bitcoin-open-source-implementation-of-p2p.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
