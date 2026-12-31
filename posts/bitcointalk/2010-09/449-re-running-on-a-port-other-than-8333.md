# 回复：在 8333 以外的端口上运行

> **原文标题**：Re: Running on a port other than 8333  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-12 17:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=589.msg12483#msg12483> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/449/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/139/#7> |
| 主题帖 | 在 8333 以外的端口上运行（topic 589）· [本项目中该主题帖的首帖](449-re-running-on-a-port-other-than-8333.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=589.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/139/) |

---

## 译文

**[引用 lachesis 的发言（August 10, 2010, 03:24:55 PM）](https://bitcointalk.org/index.php?topic=589.msg8544#msg8544)**

> ~~另外，Bitcoin 是不是以独占方式打开 BerkeleyDB，从而不再需要文件锁？~~并不是——我自己做过测试。

有没有办法以独占方式打开 BerkeleyDB？

DB\_PRIVATE 集两边的缺点于一身。DB\_PRIVATE 并不是独占的，但如果另一个进程试图同时访问它，数据库确实会被搞坏。

我已在 rev 153 中去掉了 DB\_PRIVATE 标志。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: lachesis on August 10, 2010, 03:24:55 PM](https://bitcointalk.org/index.php?topic=589.msg8544#msg8544)**

> ~~Also, does Bitcoin open the BerkeleyDB as exclusive, precluding the need for a file lock?~~It does not -- did my own tests.

Is there a way to open BerkeleyDB exclusive?

DB\_PRIVATE is the worst of both worlds.  DB\_PRIVATE is not exclusive, but it does make it get screwed up if another process tries to access it at the same time.

I've dropped the DB\_PRIVATE flag in rev 153.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=589.msg12483#msg12483>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/449/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Running on a port other than 8333", BitcoinTalk, September 12, 2010. <https://bitcointalk.org/index.php?topic=589.msg12483#msg12483>
- **引用译文**：中本聪：《回复：在 8333 以外的端口上运行》，BitcoinTalk 论坛，2010 年 9 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/449-re-running-on-a-port-other-than-8333.md>

---

[← 上一帖](448-re-auto-detect-for-128-bit-4-way-sse2.md) · [返回帖文索引](README.md) · [下一帖 →](450-re-rfc-remove-db-private-flag.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
