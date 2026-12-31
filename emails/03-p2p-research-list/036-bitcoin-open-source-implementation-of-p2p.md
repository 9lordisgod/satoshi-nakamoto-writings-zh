# [p2p-research] Bitcoin：P2P 货币的开源实现

> **原文标题**：[p2p-research] Bitcoin open source implementation of P2P currency  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：P2P 研究邮件列表（P2P Research List）  
> **发表时间**：2009-02-12 19:08 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001356.html> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/36/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/emails/p2p-research/threads/17/#001356> |
| 回复对象 | Martien van Steenbergen，2009-02-12 的邮件（[在 SNI 讨论串中查看](https://satoshi.nakamotoinstitute.org/emails/p2p-research/threads/17/#001355)） |

---

## 译文

Martien van Steenbergen 写道：

> 非常有意思。这与 David Chaum 的匿名数字货币类似吗？他的方案确保货币保持匿名，除非它被攻破（compromised），也就是同一笔钱被花费了不止一次；而一旦被攻破，“伪造者”立刻就会被公开曝光。

相似之处在于它同样用数字签名来处理币，但在保护隐私和防止双重支付（double-spending）的思路上有所不同。Bitcoin 支付的接收方能够检查这是不是首次花费，第二次花费不会被接受。这里不存在那种事后把双重支付者抓出来示众的离线模式，因为那需要参与者拥有身份。

为了保护隐私，密钥对（key pair）只使用一次，每笔交易都换一个新的。一枚币的所有者，就是持有其私钥的人。

当然，最大的区别是没有中央服务器。那正是 Chaum 式系统的阿喀琉斯之踵：中央公司一停业，货币也就跟着消亡。

> 另外，在 bitcoin 里，货币的供应量是有限的吗（需要加以管理的那种）？还是货币恰好在交易发生的那一刻才被创造出来？

货币供应量是有限的。流通量将是 21,000,000 枚。交易只转移所有权。

谢谢你的提问，

Satoshi

http://www.bitcoin.org

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Martien van Steenbergen wrote:

> Very interesting. Is this akin to David Chaum's anonymous digital money? His concept makes sure money is anonymous unless it is compromised, i.e. the same money spent more than once. As soon as it's compromised, the ‘counterfeiter’ is immediately publicly exposed.

It's similar in that it uses digital signatures for coins, but different in the approach to privacy and preventing double-spending.  The recipient of a Bitcoin payment is able to check whether it is the first spend or not, and second-spends are not accepted.  There isn't an off-line mode where double-spenders are caught and shamed after the fact, because that would require participants to have identities.

To protect privacy, key pairs are used only once, with a new one for every transaction.  The owner of a coin is just whoever has its private key.

Of course, the biggest difference is the lack of a central server.  That was the Achilles heel of Chaumian systems; when the central company shut down, so did the currency.

> Also, in bitcoin, is there a limited supply of money (that must be managed)? Or is money created exaclty at the moment of transaction?

There is a limited supply of money.  Circulation will be 21,000,000 coins.  Transactions only transfer ownership.

Thank you for your questions,

Satoshi

http://www.bitcoin.org

</details>

---

## 来源与引用

- **原始出处**：<https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001356.html>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/emails/p2p-research/36/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "[p2p-research] Bitcoin open source implementation of P2P currency", P2P Research List, February 12, 2009. <https://diyhpl.us/~bryan/irc/bitcoin-satoshi/p2presearch-again/p2pfoundation.net/backups/p2p_research-archives/2009-February/001356.html>
- **引用译文**：中本聪：《[p2p-research] Bitcoin：P2P 货币的开源实现》，P2P 研究邮件列表（P2P Research List），2009 年 2 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/emails/03-p2p-research-list/036-bitcoin-open-source-implementation-of-p2p.md>

---

[← 上一封](035-bitcoin-open-source-implementation-of-p2p.md) · [返回邮件索引](README.md) · [下一封 →](037-bitcoin-open-source-implementation-of-p2p.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
