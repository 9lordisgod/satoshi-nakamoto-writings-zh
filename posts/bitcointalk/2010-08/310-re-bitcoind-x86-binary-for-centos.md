# 回复：Bitcoind 的 CentOS x86 二进制版

> **原文标题**：Re: Bitcoind x86 binary for CentOS  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-03 21:05 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=685.msg7331#msg7331> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/310/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/160/#15> |
| 主题帖 | Bitcoind 的 CentOS x86 二进制版（topic 685）· [本项目中该主题帖的首帖](310-re-bitcoind-x86-binary-for-centos.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=685.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/160/) |

---

## 译文

**[引用 sgtstein 的发言（August 03, 2010, 05:30:37 PM）](https://bitcointalk.org/index.php?topic=685.msg7275#msg7275)**

> 我用 4.8 成功编译了；4.7 怎么都不行，而用 4.8 的话，bitcoind 每次把初始区块下载的数据转储到磁盘时都会卡死 :-\

我强烈建议你不要用 BDB 4.8。如果有人用了你的构建版，之后再换回官方构建版，database/log0000* 这些文件会不兼容。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: sgtstein on August 03, 2010, 05:30:37 PM](https://bitcointalk.org/index.php?topic=685.msg7275#msg7275)**

> I have successfully built it with 4.8, 4.7 never would but with 4.8 bitcoind locks up whenever it dumps the initial block download to disk. :-\

I urge you not to use BDB 4.8.  The database/log0000* files will be incompatible if anyone uses your build and then goes back to the official build.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=685.msg7331#msg7331>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/310/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoind x86 binary for CentOS", BitcoinTalk, August 3, 2010. <https://bitcointalk.org/index.php?topic=685.msg7331#msg7331>
- **引用译文**：中本聪：《回复：Bitcoind 的 CentOS x86 二进制版》，BitcoinTalk 论坛，2010 年 8 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/310-re-bitcoind-x86-binary-for-centos.md>

---

[← 上一帖](309-re-builds-for-ubuntu.md) · [返回帖文索引](README.md) · [下一帖 →](311-re-content-length-header-and-500-was-re.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
