# 回复：RFC：随发行包一起分发第 1-74000 号区块链？

> **原文标题**：Re: RFC: ship block chain 1-74000 with release tarballs?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-01 21:25 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1931.msg26016#msg26016> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/522/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/#28> |
| 主题帖 | RFC：随发行包一起分发第 1-74000 号区块链？（topic 1931）· [本项目中该主题帖的首帖](../2010-11/511-re-rfc-ship-block-chain-1-74000-with-release.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1931.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/248/) |

---

## 译文

这个优化做得不错，下次我更新 SVN 的时候会把它加进去。

更一般地说，我们还可以考虑加上这样一项：

dbenv.set\_lk\_max\_objects(10000);

dbenv.set\_errfile(fopen(strErrorFile.c\_str(), "a")); /// debug

dbenv.set\_flags(DB\_AUTO\_COMMIT, 1);

+       dbenv.set\_flags(DB\_TXN\_NOSYNC, 1);

ret = dbenv.open(strDataDir.c\_str(),

DB\_CREATE     |

DB\_INIT\_LOCK  |

DB\_INIT\_LOG   |

这样之后我们就可以依靠 CDB::Close() 里的 dbenv.txn\_checkpoint(0, 0, 0)，在钱包写入之后完成刷盘。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That's a good optimisation.  I'll add that next time I update SVN.

More generally, we could also consider this:

dbenv.set\_lk\_max\_objects(10000);

dbenv.set\_errfile(fopen(strErrorFile.c\_str(), "a")); /// debug

dbenv.set\_flags(DB\_AUTO\_COMMIT, 1);

+       dbenv.set\_flags(DB\_TXN\_NOSYNC, 1);

ret = dbenv.open(strDataDir.c\_str(),

DB\_CREATE     |

DB\_INIT\_LOCK  |

DB\_INIT\_LOG   |

We would then rely on dbenv.txn\_checkpoint(0, 0, 0) in CDB::Close() to flush after wallet writes.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1931.msg26016#msg26016>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/522/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: RFC: ship block chain 1-74000 with release tarballs?", BitcoinTalk, December 1, 2010. <https://bitcointalk.org/index.php?topic=1931.msg26016#msg26016>
- **引用译文**：中本聪：《回复：RFC：随发行包一起分发第 1-74000 号区块链？》，BitcoinTalk 论坛，2010 年 12 月 1 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/522-re-rfc-ship-block-chain-1-74000-with-release.md>

---

（已是第一帖） · [返回帖文索引](README.md) · [下一帖 →](523-re-wikileaks-contact-info.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
