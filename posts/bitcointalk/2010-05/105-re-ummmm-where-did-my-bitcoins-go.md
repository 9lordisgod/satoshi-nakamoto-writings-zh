# 回复：呃……我的比特币去哪儿了？

> **原文标题**：Re: Ummmm... where did my bitcoins go?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-18 20:06 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=125.msg1149#msg1149> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/105/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/48/#10> |
| 主题帖 | 呃……我的比特币去哪儿了？（topic 125）· [本项目中该主题帖的首帖](105-re-ummmm-where-did-my-bitcoins-go.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=125.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/48/) |

---

## 译文

花时间的与其说是下载，不如说是下载过程中对所有区块里的所有签名进行的验证。

初始区块下载一般要花多长时间？是中途会变慢，还是从头到尾速度大致相同？

我考虑过一些办法，对链的大部分做更粗略的检查、只精查最后几千个区块。这是可行的，但工作量很大，而且还有很多优先级更高的事情要做。

简化支付验证（SPV）是为轻量的纯客户端用户准备的：他们只做交易，不做生成，也不参与节点网络。他们不需要下载区块，只需要下载哈希链——目前大约 2MB，验证起来非常快（验证整条链用不了一秒）。如果网络变得非常大，比如超过 100,000 个节点，我们将用这个办法让普通用户不做全节点也能进行交易。到那个阶段，大多数用户应该开始运行纯客户端软件，只有专业的服务器农场继续运行全节点，有点像 usenet 网络整合后的样子。

SPV 尚未实现，而且要到遥远的将来才会实现，但当前的整套实现都是围绕对它的支持来设计的。

与此同时，[vekja.net](http://vekja.net) 和 [www.mybitcoin.com](http://www.mybitcoin.com) 这样的网站一直在试验基于账户的模式：你在网站上创建一个账户，把比特币存在那里的账户里，再进行转入转出。在网站上创建账户，比安装并学习使用软件容易得多，对大多数人来说也是更熟悉的方式。唯一的缺点是你必须信任那个网站，但对于小额支付和杂项开销这种口袋零钱的量级来说，这没有问题。这是一种很容易上手的入门方式，等你有了更大的金额，再升级到真正的 bitcoin 软件就是了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It's not the download so much as verifying all the signatures in all the blocks as it downloads that takes a long time.

How long is the initial block download typically taking?  Does it slow down half way through or is about the same speed the whole way?

I've thought about ways to do a more cursory check of most of the chain up to the last few thousand blocks.  It is possible, but it's a lot of work, and there are a lot of other higher priority things to work on.

Simplified Payment Verification is for lightweight client-only users who only do transactions and don't generate and don't participate in the node network.  They wouldn't need to download blocks, just the hash chain, which is currently about 2MB and very quick to verify (less than a second to verify the whole chain).  If the network becomes very large, like over 100,000 nodes, this is what we'll use to allow common users to do transactions without being full blown nodes.  At that stage, most users should start running client-only software and only the specialist server farms keep running full network nodes, kind of like how the usenet network has consolidated.

SPV is not implemented yet, and won't be implemented until far in the future, but all the current implementation is designed around supporting it.

In the meantime, sites like [vekja.net](http://vekja.net) and [www.mybitcoin.com](http://www.mybitcoin.com) have been experimenting with account-based sites.  You create an account on a website and hold your bitcoins on account there and transfer in and out.  Creating an account on a website is a lot easier than installing and learning to use software, and a more familiar way of doing it for most people.  The only disadvantage is that you have to trust the site, but that's fine for pocket change amounts for micropayments and misc expenses.  It's an easy way to get started and if you get larger amounts then you can upgrade to the actual bitcoin software.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=125.msg1149#msg1149>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/105/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Ummmm... where did my bitcoins go?", BitcoinTalk, May 18, 2010. <https://bitcointalk.org/index.php?topic=125.msg1149#msg1149>
- **引用译文**：中本聪：《回复：呃……我的比特币去哪儿了？》，BitcoinTalk 论坛，2010 年 5 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/105-re-ummmm-where-did-my-bitcoins-go.md>

---

[← 上一帖](104-re-is-there-a-way-to-automate-bitcoin-payments.md) · [返回帖文索引](README.md) · [下一帖 →](106-re-we-accept-bitcoins.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
