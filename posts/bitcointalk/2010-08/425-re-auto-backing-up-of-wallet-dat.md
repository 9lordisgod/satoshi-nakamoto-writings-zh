# 回复：自动备份 wallet.dat

> **原文标题**：Re: auto backing up of wallet.dat  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-27 15:47 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=921.msg11399#msg11399> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/425/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/#11> |
| 主题帖 | 自动备份 wallet.dat（topic 921）· [本项目中该主题帖的首帖](421-re-auto-backing-up-of-wallet-dat.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=921.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/) |

---

## 译文

抱歉，我最近太忙，只能把消息粗略扫一遍，还是跟不上。

我们想尽可能避免调用 Windows API。它们通常要传大约 6-8 个参数，还得经过大量测试才能调对，做一件简单的事就要写上满满一页代码。

我通常对 iostream 敬而远之。似乎我太容易撞上它的限制。90 年代的时候，C++ 流标准被搞得有点烂，挺可惜的——流要是做得好，本可以非常强大有用。在 rpc.cpp 里用它，最终可能仍会被证明是个错误。

说到底，我宁可调用现成的文件复制函数，也不想自己写一个再测试。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Sorry, I've been so busy lately I've been skimming messages and I still can't keep up.

We want to avoid Windows API calls whenever possible.  They usually take about 6-8 parameters and a lot of testing to get right, it takes a page of code to do something simple.

I usually shy away from iostreams.  Seems like I too often hit limitations.  They kind of botched the C++ streams standard in the 90's, which is too bad, streams can be very powerful and useful when done right.  Using it in rpc.cpp may still turn out to be a mistake.

Bottom line is I'd rather call an existing file copy function than make and test my own.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=921.msg11399#msg11399>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/425/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: auto backing up of wallet.dat", BitcoinTalk, August 27, 2010. <https://bitcointalk.org/index.php?topic=921.msg11399#msg11399>
- **引用译文**：中本聪：《回复：自动备份 wallet.dat》，BitcoinTalk 论坛，2010 年 8 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/425-re-auto-backing-up-of-wallet-dat.md>

---

[← 上一帖](424-re-auto-backing-up-of-wallet-dat.md) · [返回帖文索引](README.md) · [下一帖 →](426-re-new-web-service-obtain-dump-of-bitcoin-block.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
