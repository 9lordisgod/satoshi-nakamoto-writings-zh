# 回复：RFC：随发行包一起分发第 1-74000 号区块链？

> **原文标题**：Re: RFC: ship block chain 1-74000 with release tarballs?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-11-29 20:19 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1931.msg25449#msg25449> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/520/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/#24> |
| 主题帖 | RFC：随发行包一起分发第 1-74000 号区块链？（topic 1931）· [本项目中该主题帖的首帖](511-re-rfc-ship-block-chain-1-74000-with-release.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1931.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/) |

---

## 译文

你似乎倾向于把一切都往有问题上想，而实际情况并没有那么糟。

写区块索引是轻量级的工作。构建交易索引则每个区块需要多得多的随机访问。我怀疑慢就慢在要读取所有前序 txin 上。读取缓存会对此有帮助。这件事最好由数据库来做。也许它有一个设置项，可以控制使用多少缓存内存。

**引用**

> 1）bitcoin 在程序启动时就应当连数据库一起打开（而不只是打开环境），并在程序关闭时关闭数据库。

它已经这么做了。参见 CDB。（例如）CTxDB 对象的生命周期只是为了支持数据库事务，以及获知关闭时是否还有东西在用这个数据库。

**引用**

> 另外，bitcoin 还会强制执行一次数据库检查点，把日志里的所有事务推入主数据库。

如果它真在那样做，速度会慢得多。按设计它应该每分钟或每 500 个区块才执行一次：

if (strFile == "blkindex.dat" && IsInitialBlockDownload() && nBestHeight % 500 != 0)

nMinutes = 1;

dbenv.txn\_checkpoint(0, nMinutes, 0);

或许还应该加上这个：

if (!fReadOnly)

dbenv.txn\_checkpoint(0, nMinutes, 0);

**引用**

> 2）对于初始区块下载，事务提交应当每 N 条记录执行一次，而不是每条记录都提交。我建议 N=1000。

事务提交难道就意味着刷盘？这让我觉得意外。我以为包在事务里的数据库操作，会和其他任何数据库操作一样被记入日志。许多数据库应用几乎每一对操作都得包进一个事务，比如把钱从一个账户转到另一个账户（从 a 扣款，给 b 入账）。很难想象它们都被要求自己去把操作攒成批。

在下面这两种情况中，情况 1 会刷盘一次、情况 2 会刷盘两次吗？

情况 1：

写入

写入

写入

写入

检查点

情况 2：

开始事务

写入

写入

提交事务

开始事务

写入

写入

提交事务

检查点

把我们对数据库的用法扭曲变形不是正确的方向。解决之道在于 BDB 的设置和缓存。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It seems like you're inclined to assume everything is wrong more than is actually so.

Writing the block index is light work.  Building the tx index is much more random access per block.  I suspect reading all the prev txins is what's slow.  Read caching would help that.  It's best if the DB does that.  Maybe it has a setting for how much cache memory to use.

**Quote**

> 1) bitcoin should be opening databases, not just environment, at program startup, and closing database at program shutdown.

Already does that.  See CDB.  The lifetime of the (for instance) CTxDB object is only to support database transactions and to know if anything is still using the database at shutdown.

**Quote**

> And, additionally, bitcoin forces a database checkpoint, pushing all transactions from log into main database.

If it was doing that it would be much slower.  It's supposed to be only once a minute or 500 blocks:

if (strFile == "blkindex.dat" && IsInitialBlockDownload() && nBestHeight % 500 != 0)

nMinutes = 1;

dbenv.txn\_checkpoint(0, nMinutes, 0);

Probably should add this:

if (!fReadOnly)

dbenv.txn\_checkpoint(0, nMinutes, 0);

**Quote**

> 2) For the initial block download, txn commit should occur once every N records, not every record.  I suggest N=1000.

Does transaction commit imply flush?  That seems surprising to me.  I assume a database op wrapped in a transaction would be logged like any other database op.  Many database applications need to wrap almost every pair of ops in a transaction, such as moving money from one account to another. (debit a, credit b)  I can't imagine they're required to batch all their stuff up themselves.

In the following cases, would case 1 flush once and case 2 flush twice?

case 1:

write

write

write

write

checkpoint

case 2:

begin transaction

write

write

commit transaction

begin transaction

write

write

commit transaction

checkpoint

Contorting our database usage will not be the right approach.  It's going to be BDB settings and caching.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1931.msg25449#msg25449>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/520/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: RFC: ship block chain 1-74000 with release tarballs?", BitcoinTalk, November 29, 2010. <https://bitcointalk.org/index.php?topic=1931.msg25449#msg25449>
- **引用译文**：中本聪：《回复：RFC：随发行包一起分发第 1-74000 号区块链？》，BitcoinTalk 论坛，2010 年 11 月 29 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-11/520-re-rfc-ship-block-chain-1-74000-with-release.md>

---

[← 上一帖](519-re-is-safe-running-bitcoins-with-the-same-wallet.md) · [返回帖文索引](README.md) · [下一帖 →](521-re-incompatible-wallet-format-with-latest.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
