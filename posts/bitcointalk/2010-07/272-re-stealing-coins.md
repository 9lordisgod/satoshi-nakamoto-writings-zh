# 回复：窃取比特币

> **原文标题**：Re: Stealing Coins  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-25 20:48 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=571.msg5754#msg5754> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/272/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/134/#15> |
| 主题帖 | 窃取比特币（topic 571）· [本项目中该主题帖的首帖](269-re-stealing-coins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=571.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/134/) |

---

## 译文

**引用**

> 这里有一篇论文，声称用 2^52 次密码学运算就能找到 SHA-1 碰撞。而一个最优安全的哈希需要 2^80 次运算。2^52 仍然很大，但已经逐渐进入集群和僵尸网络够得着的范围了。

2^80 是在能用生日攻击（birthday attack）的前提下。这个场景用不了生日攻击，所以难度就是完整的 2^160 位。不过，如果你是想破解 100 万（2^20）笔交易中的任意一笔，那就可以做部分的生日攻击：2^160/2^20 = 2^140。

比特币地址是唯一用到 160 位哈希的地方，其他地方用的都是 SHA-256。地址的计算方式是：

bitcoinaddress = RIPEMD-160(SHA-256(publickey))

如果我错了请指正（拜托，我很乐意认错），但我认为在这种场景下很难对 RIPEMD-160 使用分析攻击（analytical attack）。分析攻击会指定某个特定的输入范围或模式去尝试，从而大大提高你找到碰撞的概率。而在这里，你无法这样控制 RIPEMD-160 的输入，因为它的输入就是 SHA-256 的输出。就算分析攻击帮你找到一个能产生碰撞的 RIPEMD-160 输入，你又能拿它做什么呢？你还是得让 SHA-256 输出这个值，所以照样还得把 SHA-256 也破解掉。

对暴力破解来说，RIPEMD-160(SHA-256(x)) 并不比单独的 RIPEMD-160 更强。但对分析攻击来说，你似乎必须同时对 RIPEMD-160 和 SHA-256 都实施分析攻击。如果我说错了，那强度就和 RIPEMD-160 一样，而 SHA-256 只是起到一轮密钥加强（key strengthening）的作用。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**Quote**

> Here is a paper that claims to find SHA-1 collisions in 2^52 crypto operations. And optimally secure hash would take 2^80 operations. 2^52 time is still large, but it is getting into cluster and botnet range.

2^80 is if you can use a birthday attack.  You can't use a birthday attack for this, so the difficulty is the full 2^160 bits.  Although, if you were trying to crack any one of 1 million (2^20) transactions, you could do a partial birthday attack 2^160/2^20 = 2^140.

Bitcoin Addresses are the only place where 160-bit hash is used.  Everything else is SHA-256.  They're calculated as:

bitcoinaddress = RIPEMD-160(SHA-256(publickey))

Correct me if I'm wrong (please, and I'll gladly eat crow) but I think it would be hard to use an analytical attack on RIPEMD-160 in this case.  An analytical attack prescribes a certain range or pattern of inputs to try that will greatly increase your chance of finding a collision.  Here, you don't have that kind of control over RIPEMD-160's input, because the input is the output of SHA-256.  If an analytical attack helps you find an input to RIPEMD-160 that produces a collision, what are you going to do with it?  You still have to get SHA-256 to output that value, so you would still have to break SHA-256 too.

For brute force, RIPEMD-160(SHA-256(x)) is no stronger than RIPEMD-160 alone.  But for analytical attack, it seems like you must analytical attack both RIPEMD-160 and SHA-256.  If I'm wrong, then the strength is the same as RIPEMD-160 and the SHA-256 only serves as one round of key strengthening.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=571.msg5754#msg5754>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/272/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Stealing Coins", BitcoinTalk, July 25, 2010. <https://bitcointalk.org/index.php?topic=571.msg5754#msg5754>
- **引用译文**：中本聪：《回复：窃取比特币》，BitcoinTalk 论坛，2010 年 7 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/272-re-stealing-coins.md>

---

[← 上一帖](271-re-stealing-coins.md) · [返回帖文索引](README.md) · [下一帖 →](273-re-json-rpc-password.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
