# 回复：0.00000001 BC 的泛洪攻击

> **原文标题**：Re: Flood attack 0.00000001 BC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-05 16:03 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=287.msg7687#msg7687> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/318/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/#43> |
| 主题帖 | 0.00000001 BC 的泛洪攻击（topic 287）· [本项目中该主题帖的首帖](317-re-flood-attack-0-00000001-bc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=287.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/86/) |

---

## 译文

忘了补充小额支付（micropayment）好的一面。虽然我认为 Bitcoin 目前对较小的小额支付还不实用，但随着存储和带宽成本持续下降，它最终会变得实用。如果 Bitcoin 大规模流行起来，到那时可能就已经是这样了。让小额支付变得更实用的另一条路径是：我实现纯客户端模式，网络节点整合成数量更少的专业服务器农场。无论你需要的是哪种规模的小额支付，最终都会变得实用。我想，5 到 10 年之后，带宽和存储都将显得微不足道。

我并不是说这个网络对 DoS 攻击免疫。我认为大多数 P2P 网络都能通过许多方式被 DoS 攻击。（顺带一提，我看到唱片公司很想 DoS 所有文件共享网络，但又不想触犯反黑客/反滥用法律。）

如果我们开始遭到用大量来回折腾的无效交易进行的 DoS 攻击，那大家就得开始支付 0.01 的最低交易费（transaction fee）了。0.1.5 其实有一个设置它的选项，但为了减少混乱我把它去掉了。免费交易是件好事，只要人们不滥用，我们可以一直保持这样。

这就引出了一个问题：如果每笔交易都要有 0.01 的最低费用，那么当费用正好就是这最低的 0.01 时，我们要不要自动加上？每次都询问会让人烦死。如果你有 50.00，发送 10.00，接收方会收到 10.00，你还剩 39.99。我认为应该直接自动加上。与许多其他类型的服务自动加收的费用相比，这已经微不足道了。

**[引用 FreeMoney 的发言（August 04, 2010, 07:30:32 PM）](https://bitcointalk.org/index.php?topic=287.msg7569#msg7569)**

> 多包含交易会拖慢你的哈希率（hash rate）吗？

不会，一点也不。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Forgot to add the good part about micropayments.  While I don't think Bitcoin is practical for smaller micropayments right now, it will eventually be as storage and bandwidth costs continue to fall.  If Bitcoin catches on on a big scale, it may already be the case by that time.  Another way they can become more practical is if I implement client-only mode and the number of network nodes consolidates into a smaller number of professional server farms.  Whatever size micropayments you need will eventually be practical.  I think in 5 or 10 years, the bandwidth and storage will seem trivial.

I am not claiming that the network is impervious to DoS attack.  I think most P2P networks can be DoS attacked in numerous ways.  (On a side note, I read that the record companies would like to DoS all the file sharing networks, but they don't want to break the anti-hacking/anti-abuse laws.)

If we started getting DoS attacked with loads of wasted transactions back and forth, you would need to start paying a 0.01 minimum transaction fee.  0.1.5 actually had an option to set that, but I took it out to reduce confusion.  Free transactions are nice and we can keep it that way if people don't abuse them.

That brings up the question: if there was a minimum 0.01 fee for each transaction, should we automatically add the fee if it's just the minimum 0.01?  It would be awfully annoying to ask each time.  If you have 50.00 and send 10.00, the recipient would get 10.00 and you'd have 39.99 left.  I think it should just add it automatically.  It's trivial compared to the fees many other types of services add automatically.

**[Quote from: FreeMoney on August 04, 2010, 07:30:32 PM](https://bitcointalk.org/index.php?topic=287.msg7569#msg7569)**

> Does including more slow down your hashing rate?

No, not at all.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=287.msg7687#msg7687>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/318/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Flood attack 0.00000001 BC", BitcoinTalk, August 5, 2010. <https://bitcointalk.org/index.php?topic=287.msg7687#msg7687>
- **引用译文**：中本聪：《回复：0.00000001 BC 的泛洪攻击》，BitcoinTalk 论坛，2010 年 8 月 5 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/318-re-flood-attack-0-00000001-bc.md>

---

[← 上一帖](317-re-flood-attack-0-00000001-bc.md) · [返回帖文索引](README.md) · [下一帖 →](319-re-flood-attack-0-00000001-bc.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
