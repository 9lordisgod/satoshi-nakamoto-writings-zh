# 回复：自动备份 wallet.dat

> **原文标题**：Re: auto backing up of wallet.dat  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-27 02:54 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=921.msg11350#msg11350> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/424/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/#9> |
| 主题帖 | 自动备份 wallet.dat（topic 921）· [本项目中该主题帖的首帖](421-re-auto-backing-up-of-wallet-dat.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=921.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/203/) |

---

## 译文

我怀疑 Windows 上没有 mmap(2)。我宁可调用现成的文件复制函数，也不想自己写一个再测试。

**[引用 nelisky 的发言（August 27, 2010, 01:21:09 AM）](https://bitcointalk.org/index.php?topic=921.msg11346#msg11346)**

> 不过如果你已经在用 boost::filesystem 的功能，就可以用它里面的 copy\_file。我只是觉得，如果不是本来就要为别的东西用它，那有点杀鸡用牛刀。

谢谢。我就觉得它应该在里面的某个地方。

我们已经在十几处用到了 boost::filesystem。它不是新加的依赖。它带给我们很多可移植的东西，否则我们就得为每种操作系统写 #ifdef，还得到处测试。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I doubt there's an mmap(2) on Windows.  I'd rather call an existing file copy function than make and test my own.

**[Quote from: nelisky on August 27, 2010, 01:21:09 AM](https://bitcointalk.org/index.php?topic=921.msg11346#msg11346)**

> But if you are already using features from boost::filesystem you can use copy\_file from that. I just think that, if not already required for something else, it's a tad overkill.

Thanks.  I thought it would be in there somewhere.

We already use boost::filesystem in a dozen places.  It's not a new added dependency.  It gives us a lot of portable stuff that we would otherwise have to have a #ifdef for each OS and test everywhere.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=921.msg11350#msg11350>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/424/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: auto backing up of wallet.dat", BitcoinTalk, August 27, 2010. <https://bitcointalk.org/index.php?topic=921.msg11350#msg11350>
- **引用译文**：中本聪：《回复：自动备份 wallet.dat》，BitcoinTalk 论坛，2010 年 8 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/424-re-auto-backing-up-of-wallet-dat.md>

---

[← 上一帖](423-re-auto-backing-up-of-wallet-dat.md) · [返回帖文索引](README.md) · [下一帖 →](425-re-auto-backing-up-of-wallet-dat.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
