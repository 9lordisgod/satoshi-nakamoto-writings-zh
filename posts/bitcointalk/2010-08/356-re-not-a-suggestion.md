# 回复：不算建议

> **原文标题**：Re: Not a suggestion  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-13 19:28 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=770.msg9074#msg9074> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/356/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/#15> |
| 主题帖 | 不算建议（topic 770）· [本项目中该主题帖的首帖](339-re-not-a-suggestion.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=770.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/174/) |

---

## 译文

我还没能理解你的想法。它对公开网络隐藏了某些信息吗？优势是什么？

如果有至少 50% 的节点对交易做了充分的验证，以至于旧交易可以被丢弃，那么所有人都看到过全部交易，都可以把它们记录下来。

公开节点能看到交易的金额吗？能看到金额来自哪一笔以前的交易吗？如果能，它们就无所不知了。如果不能，它们就无法验证金额来自有效的来源，你也就不能把它们生成的链当作对此的验证。

它是把比特币地址隐藏起来了吗？是这么回事吗？好，如果是这样，也许我现在明白了。

密码学也许能提供一种实现“密钥盲化”（key blinding）的途径。我做过一些研究，相关资料很晦涩，不过那里头可能真有东西。“群签名”（group signatures）可能与此有关。

这个大方向上有些相关内容：

[http://www.users.zetnet.co.uk/hopwood/crypto/rh/](http://www.users.zetnet.co.uk/hopwood/crypto/rh/)

我们需要的是一种为公钥生成更多盲化变体的方法。这些盲化变体与根公钥具有相同的性质：私钥可以为其中任何一个生成签名。其他人无法看出某个盲化密钥与根密钥是否相关，也无法看出它是否与来自同一根密钥的其他盲化密钥相关。这些就是盲化的性质。简而言之，盲化就是 x = (x * large\_random\_int) mod m。

向某个比特币地址付款时，你可以为每一次使用生成一个新的盲化密钥。

然后你还需要能够以这样的方式签名：让人看不出两个签名来自同一把私钥。我不确定每次都用不同的盲化公钥来签名是否已经能带来这种性质。如果不能，我认为这正是群签名发挥作用的地方。有了群签名，可以让某个东西被签了名，却无从得知签名者是谁。

举个例子，假设必须下令发动某场不得人心的军事攻击，但没有人想作为下令者被载入史册。如果 10 位领导人各持有一把私钥，其中一位可以给这道命令签名，而你不会知道是谁干的。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I'm not grasping your idea yet.  Does it hide any information from the public network?  What is the advantage?

If at least 50% of nodes validated transactions enough that old transactions can be discarded, then everyone saw everything and could keep a record of it.

Can public nodes see the values of transactions?  Can they see which previous transaction the value came from?  If they can, then they know everything.  If they can't, then they couldn't verify that the value came from a valid source, so you couldn't take their generated chain as verification of it.

Does it hide the bitcoin addresses?  Is that it?  OK, maybe now I see, if that's it.

Crypto may offer a way to do "key blinding".  I did some research and it was obscure, but there may be something there.  "group signatures" may be related.

There's something here in the general area:

[http://www.users.zetnet.co.uk/hopwood/crypto/rh/](http://www.users.zetnet.co.uk/hopwood/crypto/rh/)

What we need is a way to generate additional blinded variations of a public key.  The blinded variations would have the same properties as the root public key, such that the private key could generate a signature for any one of them.  Others could not tell if a blinded key is related to the root key, or other blinded keys from the same root key.  These are the properties of blinding.  Blinding, in a nutshell, is x = (x * large\_random\_int) mod m.

When paying to a bitcoin address, you would generate a new blinded key for each use.

Then you need to be able to sign a signature such that you can't tell that two signatures came from the same private key.  I'm not sure if always signing a different blinded public key would already give you this property.  If not, I think that's where group signatures comes in.  With group signatures, it is possible for something to be signed but not know who signed it.

As an example, say some unpopular military attack has to be ordered, but nobody wants to go down in history as the one who ordered it.  If 10 leaders have private keys, one of them could sign the order and you wouldn't know who did it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=770.msg9074#msg9074>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/356/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Not a suggestion", BitcoinTalk, August 13, 2010. <https://bitcointalk.org/index.php?topic=770.msg9074#msg9074>
- **引用译文**：中本聪：《回复：不算建议》，BitcoinTalk 论坛，2010 年 8 月 13 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/356-re-not-a-suggestion.md>

---

[← 上一帖](355-version-0-3-9-rc1-please-test.md) · [返回帖文索引](README.md) · [下一帖 →](357-re-proposed-change-to-sendtoaddress-api-call.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
