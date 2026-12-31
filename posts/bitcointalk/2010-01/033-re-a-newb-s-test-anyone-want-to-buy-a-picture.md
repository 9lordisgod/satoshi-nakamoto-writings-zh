# 回复：新手的测试——有人想花 1 美元买一张图片吗？

> **原文标题**：Re: A newb's test - anyone want to buy a picture for $1?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-01-28 01:01 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=25.msg159#msg159> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/33/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/15/#10> |
| 主题帖 | 新手的测试——有人想花 1 美元买一张图片吗？（topic 25）· [本项目中该主题帖的首帖](033-re-a-newb-s-test-anyone-want-to-buy-a-picture.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=25.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/15/) |

---

## 译文

是的，这是一个技术上的限制。用比特币地址发送时，交易会进入网络，接收方从网络上发现它。你不会与他们直接连接，他们当时也不必在线。

我非常想找到某种能附带一条短消息的办法，但问题是，全世界都能看到这条消息。无论你怎么反复提醒人们这条消息完全不讲隐私，它都是一件迟早要发生的事故。

遗憾的是，ECDSA 只能对签名进行签名，不能加密消息，而我们又需要 ECDSA 的小尺寸。RSA 能加密消息，但尺寸比 ECDSA 大好多倍。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Yes, it's a technical limitation.  Sending by bitcoin address enters the transaction into the network and the recipient discovers it from the network.  You don't connect directly with them and they don't have to be online at the time.

I very much wanted to find some way to include a short message, but the problem is, the whole world would be able to see the message.  As much as you may keep reminding people that the message is completely non-private, it would be an accident waiting to happen.

Unfortunately, ECDSA can only sign signatures, it can't encrypt messages, and we need the small size of ECDSA.  RSA can encrypt messages, but it's many times bigger than ECDSA.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=25.msg159#msg159>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/33/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A newb's test - anyone want to buy a picture for $1?", BitcoinTalk, January 28, 2010. <https://bitcointalk.org/index.php?topic=25.msg159#msg159>
- **引用译文**：中本聪：《回复：新手的测试——有人想花 1 美元买一张图片吗？》，BitcoinTalk 论坛，2010 年 1 月 28 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-01/033-re-a-newb-s-test-anyone-want-to-buy-a-picture.md>

---

[← 上一帖](032-re-bitcoin-crash-when-sending-coins.md) · [返回帖文索引](README.md) · [下一帖 →](034-re-blocks-never-stop-generating.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
