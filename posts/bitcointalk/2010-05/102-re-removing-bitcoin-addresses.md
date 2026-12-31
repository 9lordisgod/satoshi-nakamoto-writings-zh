# 回复：移除比特币地址

> **原文标题**：Re: removing bitcoin addresses  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-16 23:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=101.msg1134#msg1134> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/102/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/46/#3> |
| 主题帖 | 移除比特币地址（topic 101）· [本项目中该主题帖的首帖](102-re-removing-bitcoin-addresses.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=101.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/46/) |

---

## 译文

SheriffWoody：

你生成的比特币地址会被永久保存。必须保留比特币地址，才能证明发到它上面的任何东西归你所有。如果能够删除比特币地址，而有人向它发送过钱，那笔钱就丢了。它们每个只有 500 字节左右。

sirius-m：

拥有几千个自己的地址完全不成问题。如果你已经生成了 50000 BTC，那你其实已经有 1000 个自己的地址了——每 50 个生成的币对应一个。那些地址是隐藏的，不会显示在 UI 里。

加一小段代码，对同一个 IP 一直给同一个地址，会是个好主意。下面是我在 C++ 里写的代码，用来对同一个密钥（又称比特币地址）一直重复给出，直到对方使用它为止：

// 对同一个 ip 一直给同一个密钥，直到对方使用它

if (!mapReuseKey.count(pfrom->addr.ip))

mapReuseKey[pfrom->addr.ip] = GenerateNewKey();

...发送密钥 mapReuseKey[pfrom->addr.ip]

……之后……

// 用这个密钥收到了东西

mapReuseKey.erase(pfrom->addr.ip);

如果不方便知道何时收到了东西，那就每 20 分钟清空一次缓存的密钥。

我想给 getnewaddress 加一个参数：如果某个地址一直没收到任何东西，多少天后过期。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SheriffWoody:

Bitcoin addresses you generate are kept forever.  A bitcoin address must be kept to show ownership of anything sent to it.  If you were able to delete a bitcoin address and someone sent to it, the money would be lost.  They're only about 500 bytes.

sirius-m:

Thousands of own addresses should not be any problem at all.  If you've generated 50000 BTC, then you already have 1000 own addresses, one for each 50 generated.  Those are hidden, they're not shown in the UI.

It would be a good idea to add a little code that keeps giving the same address to the same IP.  Here's what I did in C++ to keep giving the same key (aka bitcoin address) until they use it:

// Keep giving the same key to the same ip until they use it

if (!mapReuseKey.count(pfrom->addr.ip))

mapReuseKey[pfrom->addr.ip] = GenerateNewKey();

...sends the key mapReuseKey[pfrom->addr.ip]

...later...

// Received something with this key

mapReuseKey.erase(pfrom->addr.ip);

If it's not convenient to know when you've received, just clear the cached keys every 20 minutes.

I want to add a parameter to getnewaddress for number of days to expire if nothing is received with the address.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=101.msg1134#msg1134>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/102/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: removing bitcoin addresses", BitcoinTalk, May 16, 2010. <https://bitcointalk.org/index.php?topic=101.msg1134#msg1134>
- **引用译文**：中本聪：《回复：移除比特币地址》，BitcoinTalk 论坛，2010 年 5 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/102-re-removing-bitcoin-addresses.md>

---

[← 上一帖](101-re-exception-9key-error-error.md) · [返回帖文索引](README.md) · [下一帖 →](103-re-setting-up-multiple-bitcoin-machines-behind.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
