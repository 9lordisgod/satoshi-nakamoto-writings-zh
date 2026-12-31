# Bitcoin v0.1 发布

> **原文标题**：Bitcoin v0.1 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：密码学邮件列表（Cryptography Mailing List）  
> **发表时间**：2009-01-25 15:47 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <http://www.metzdowd.com/pipermail/cryptography/2009-January/015041.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/18/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/2/#015041> |
| 回复对象 | Hal Finney，2009-01-24 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/cryptography/threads/2/#015036)） |

---

## 译文

Hal Finney 写道：

> > * 垃圾邮件发送者的僵尸网络（botnet）可以轻而易举地烧穿付费发送邮件的过滤器

>
> 如果 POW 令牌真的变得有用，尤其是如果它们变成了货币，机器就不会再闲着。用户会期望自己的计算机给自己赚钱（前提是收益大于运行成本）。一台收益正被僵尸网络偷走的计算机，其主人会比今天更容易察觉，因此我们可以预期，在那样一个世界里，用户会更用心地维护自己的计算机，清除上面的僵尸网络感染。

如果 POW 令牌有了价值，还有一个能缓解垃圾邮件问题的因素：人们会有牟利动机去设立大量虚假电子邮件账户，从垃圾邮件里收割 POW 令牌。他们本质上是在反向给垃圾邮件发送者发垃圾邮件——用自动邮箱收下对方的 POW，留言则根本不读。假邮箱与真人的比例可能高到让发垃圾邮件不再划算。

这一过程本身就有潜力从一开始就确立 POW 令牌的价值，因为没有僵尸网络的垃圾邮件发送者可以向收割者购买令牌。虽然这种回购会暂时让更多垃圾邮件漏进来，但它只会加速那个自我瓦解的循环，最终结果是收割者多到反过来压榨垃圾邮件发送者。

有意思的是，e-gold 这类系统中已经出现了一种叫做 “dusting” 的垃圾邮件形式。垃圾邮件发送者送出极小量的金粉，只为把一条垃圾信息塞进交易的备注字段。如果系统允许用户配置自己愿意接收的最低付款额，或者至少配置可以附带留言的最低付款额，用户就能自己定一个价：收多少钱才肯接收垃圾信息。

Satoshi Nakamoto

---------------------------------------------------------------------

密码学邮件列表（The Cryptography Mailing List）

如需退订，请发送 "unsubscribe cryptography" 到 majordomo at metzdowd.com

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Hal Finney wrote:

> > * Spammer botnets could burn through pay-per-send email filters trivially
>
> If POW tokens do become useful, and especially if they become money, machines will no longer sit idle. Users will expect their computers to be earning them money (assuming the reward is greater than the cost to operate). A computer whose earnings are being stolen by a botnet will be more noticeable to its owner than is the case today, hence we might expect that in that world, users will work harder to maintain their computers and clean them of botnet infestations.

Another factor that would mitigate spam if POW tokens have value: there would be a profit motive for people to set up massive quantities of fake e-mail accounts to harvest POW tokens from spam.  They'd essentially be reverse-spamming the spammers with automated mailboxes that collect their POW and don't read the message.  The ratio of fake mailboxes to real people could become too high for spam to be cost effective.

The process has the potential to establish the POW token's value in the first place, since spammers that don't have a botnet could buy tokens from harvesters.  While the buying back would temporarily let more spam through, it would only hasten the self-defeating cycle leading to too many harvesters exploiting the spammers.

Interestingly, one of the e-gold systems already has a form of spam called "dusting".  Spammers send a tiny amount of gold dust in order to put a spam message in the transaction's comment field. If the system let users configure the minimum payment they're willing to receive, or at least the minimum that can have a message with it, users could set how much they're willing to get paid to receive spam.

Satoshi Nakamoto

---------------------------------------------------------------------

The Cryptography Mailing List

Unsubscribe by sending "unsubscribe cryptography" to majordomo at metzdowd.com

</details>

---

## 来源与引用

- **原始出处**：<http://www.metzdowd.com/pipermail/cryptography/2009-January/015041.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/cryptography/18/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin v0.1 released", Cryptography Mailing List, January 25, 2009. <http://www.metzdowd.com/pipermail/cryptography/2009-January/015041.html>
- **引用译文**：中本聪：《Bitcoin v0.1 发布》，密码学邮件列表（Cryptography Mailing List），2009 年 1 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/01-cryptography-mailing-list/018-bitcoin-v0-1-released.md>

---

[← 上一封](017-bitcoin-v0-1-released.md) · [返回邮件索引](README.md) · （已是最后一封）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
