# 回复：交易与脚本：DUP HASH160 ... EQUALVERIFY CHECKSIG

> **原文标题**：Re: Transactions and Scripts: DUP HASH160 ... EQUALVERIFY CHECKSIG  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-18 16:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=195.msg1617#msg1617> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/127/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/69/#5> |
| 主题帖 | 交易与脚本：DUP HASH160 ... EQUALVERIFY CHECKSIG（topic 195）· [本项目中该主题帖的首帖](126-re-transactions-and-scripts-dup-hash160.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=195.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/69/) |

---

## 译文

对我而言，第二个版本会是一场巨大的开发和维护麻烦。光是升级网络的同时保持向后兼容就已经够难了，再添一个把一切锁死的版本更是难上加难。如果第二个版本搞砸了，糟糕的用户体验会同时败坏两者的名声，不过它至少也能让用户更加认识到坚守官方版本的重要性。如果有人准备分叉出第二个版本，我就不得不反复声明使用少数派版本的各种风险。这是一个只要出现任何分歧、多数派版本就会获胜的设计，这对少数派版本来说会相当难看，我不想陷入那种局面，而且只要只有一个版本，我也无需如此。

我知道，大多数开发者都不喜欢自己的软件被分叉，但在这种情况下，我有着实实在在的技术理由。

**[引用 gavinandresen 的发言（June 17, 2010, 07:58:14 PM）](https://bitcointalk.org/index.php?topic=195.msg1613#msg1613)**

> 我很佩服在交易里携带脚本这一方案的灵活性，但我那颗小坏脑瓜立刻开始琢磨可以怎么滥用它。我可以在 TxOut 脚本里编码各种有趣的信息，如果未被篡改的客户端对这些交易先验证然后忽略，它就会成为一个有用的隐蔽广播通信信道。
>
> 这是个很酷的特性——直到它火起来，有人觉得用数百万笔交易灌满支付网络、把最新的 Lady Gaga 视频传给所有朋友会很好玩……

这正是要有交易费的原因之一。如果有必要，我们还有别的办法可用。

**[引用 laszlo 的发言（June 17, 2010, 06:50:31 PM）](https://bitcointalk.org/index.php?topic=195.msg1612#msg1612)**

> 这个设计你做了多久了，Satoshi？它看上去经过了非常周密的思考，不是那种事先不做大量头脑风暴和讨论、坐下来就能直接写出来的东西。大家都在问那些显而易见的问题、想找出它的漏洞，但它都经受住了 :-)

从 2007 年开始。在某个时刻我确信存在一种完全不需要任何信任的做法，之后就忍不住一直思考下去。这项工作中，设计所占的比重远远大于编码。

幸运的是，到目前为止，所有被提出的问题都是我此前考虑过并做好规划的。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

A second version would be a massive development and maintenance hassle for me.  It's hard enough maintaining backward compatibility while upgrading the network without a second version locking things in.  If the second version screwed up, the user experience would reflect badly on both, although it would at least reinforce to users the importance of staying with the official version.  If someone was getting ready to fork a second version, I would have to air a lot of disclaimers about the risks of using a minority version.  This is a design where the majority version wins if there's any disagreement, and that can be pretty ugly for the minority version and I'd rather not go into it, and I don't have to as long as there's only one version.

I know, most developers don't like their software forked, but I have real technical reasons in this case.

**[Quote from: gavinandresen on June 17, 2010, 07:58:14 PM](https://bitcointalk.org/index.php?topic=195.msg1613#msg1613)**

> I admire the flexibility of the scripts-in-a-transaction scheme, but my evil little mind immediately starts to think of ways I might abuse it.  I could encode all sorts of interesting information in the TxOut script, and if non-hacked clients validated-and-then-ignored those transactions it would be a useful covert broadcast communication channel.
>
> That's a cool feature until it gets popular and somebody decides it would be fun to flood the payment network with millions of transactions to transfer the latest Lady Gaga video to all their friends...

That's one of the reasons for transaction fees.  There are other things we can do if necessary.

**[Quote from: laszlo on June 17, 2010, 06:50:31 PM](https://bitcointalk.org/index.php?topic=195.msg1612#msg1612)**

> How long have you been working on this design Satoshi?  It seems very well thought out, not the kind of thing you just sit down and code up without doing a lot of brainstorming and discussion on it first.  Everyone has the obvious questions looking for holes in it but it is holding up well :-)

Since 2007.  At some point I became convinced there was a way to do this without any trust required at all and couldn't resist to keep thinking about it.  Much more of the work was designing than coding.

Fortunately, so far all the issues raised have been things I previously considered and planned for.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=195.msg1617#msg1617>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/127/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Transactions and Scripts: DUP HASH160 ... EQUALVERIFY CHECKSIG", BitcoinTalk, June 18, 2010. <https://bitcointalk.org/index.php?topic=195.msg1617#msg1617>
- **引用译文**：中本聪：《回复：交易与脚本：DUP HASH160 ... EQUALVERIFY CHECKSIG》，BitcoinTalk 论坛，2010 年 6 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/127-re-transactions-and-scripts-dup-hash160.md>

---

[← 上一帖](126-re-transactions-and-scripts-dup-hash160.md) · [返回帖文索引](README.md) · [下一帖 →](128-re-on-irc-bootstrapping.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
