# 回复：窃取比特币

> **原文标题**：Re: Stealing Coins  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-25 20:01 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=571.msg5740#msg5740> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/271/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/134/#13> |
| 主题帖 | 窃取比特币（topic 571）· [本项目中该主题帖的首帖](269-re-stealing-coins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=571.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/134/) |

---

## 译文

**[引用 knightmb 的发言（July 25, 2010, 07:44:02 PM）](https://bitcointalk.org/index.php?topic=571.msg5736#msg5736)**

> 如果我算出公钥 123456 生成哈希 ABCD
>
> 而
>
> 公钥 654321 也生成哈希 ABCD
>
> *我手里依然没有私钥。*
>
> 但照你的说法，我只需要拿到公钥 654321，就可以冒充公钥 123456 去花费比特币了。

你还得用公钥 654321 来对它签名。你要找碰撞，用的必须是一把你知道其私钥的公钥。

当你认领一笔比特币地址交易时，你要提供与该哈希匹配的公钥，然后必须用这把密钥签名。

Red 的意思是，快速生成不安全的公钥很容易——找到碰撞之后，你就能把这样的公钥破解开、找出私钥。

他指出，如果要求公钥必须是安全的那种——即必须花费大量工作才能找到那些素数——那么整体强度就会超过仅靠哈希函数的水平。想暴力破解的人，每次尝试都得花时间生成一把密钥。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: knightmb on July 25, 2010, 07:44:02 PM](https://bitcointalk.org/index.php?topic=571.msg5736#msg5736)**

> If I figure out that Public Key 123456 generates Hash ABCD
>
> and
>
> Public Key 654321 also generates Hash ABCD
>
> *I'm still left without the Private Key.*
>
> But from what you are saying, all I need is Public Key 654321 and I can spend coin pretending to be Public Key 123456.

You would still have to sign it with public key 654321.  You need to find a collision using a public key for which you know the private key.

When you claim a Bitcoin Address transaction, you give your public key that matches the hash, then you must sign it with that key.

Red's point is that it's easy to quickly generate insecure public keys which you could break and find the private key after you find a collision.

He points out that if the public key was required to be a secure one, one which must have required significant work to find the prime numbers, that would increase the strength above that of the hash function alone.  Someone trying to brute force would have to take time generating a key for each attempt.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=571.msg5740#msg5740>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/271/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Stealing Coins", BitcoinTalk, July 25, 2010. <https://bitcointalk.org/index.php?topic=571.msg5740#msg5740>
- **引用译文**：中本聪：《回复：窃取比特币》，BitcoinTalk 论坛，2010 年 7 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/271-re-stealing-coins.md>

---

[← 上一帖](270-re-stealing-coins.md) · [返回帖文索引](README.md) · [下一帖 →](272-re-stealing-coins.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
