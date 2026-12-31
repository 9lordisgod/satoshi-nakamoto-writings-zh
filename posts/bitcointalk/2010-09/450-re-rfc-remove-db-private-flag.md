# 回复：RFC：移除 DB_PRIVATE 标志

> **原文标题**：Re: RFC: remove DB_PRIVATE flag  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-12 18:00 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=920.msg12484#msg12484> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/450/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/202/#4> |
| 主题帖 | RFC：移除 DB_PRIVATE 标志（topic 920）· [本项目中该主题帖的首帖](../2010-08/419-re-rfc-remove-db-private-flag.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=920.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/202/) |

---

## 译文

rev 153 里试着不带 DB\_PRIVATE 标志来跑。我们需要留意会出现什么不同。

至少在 Windows 上，它会创建六个 _\_db.001 - _\_db.006 文件，大小从 24K 到 4MB 不等。退出时它不会删除它们，就那么留在那里。

文档说它使用内存映射文件。我猜这些文件与数据库文件具有相同的文件权限，因此适用同样的用户访问限制。

在 Windows 上通过私有局域网下载 78500 个区块的测试：

带 DB\_PRIVATE：20 分 51 秒

不带 DB\_PRIVATE：20 分 51 秒

我没料到两组结果会完全一样。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Trying it without the DB\_PRIVATE flag in rev 153.  We need to keep an eye on what's different.

On Windows at least, it creates six _\_db.001 - _\_db.006 files with sizes from 24K to 4MB.  It doesn't delete them on exit, it just leaves them behind.

The docs say it uses memory mapped files.  I assume they have the same file permissions as the database files, so the same user access restrictions apply.

Tests on Windows private LAN download of 78500 blocks:

with DB\_PRIVATE     20 minutes 51 seconds

without DB\_PRIVATE   20 minutes 51 seconds

I wasn't expecting them to come out exactly the same.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=920.msg12484#msg12484>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/450/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: RFC: remove DB_PRIVATE flag", BitcoinTalk, September 12, 2010. <https://bitcointalk.org/index.php?topic=920.msg12484#msg12484>
- **引用译文**：中本聪：《回复：RFC：移除 DB_PRIVATE 标志》，BitcoinTalk 论坛，2010 年 9 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/450-re-rfc-remove-db-private-flag.md>

---

[← 上一帖](449-re-running-on-a-port-other-than-8333.md) · [返回帖文索引](README.md) · [下一帖 →](451-re-switch-to-gpl.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
