# 用于更安全备份钱包的密钥池功能

> **原文标题**：Key pool feature for safer wallet backup  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-09 20:19 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1414.msg16316#msg16316> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/490/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/235/#1> |
| 主题帖 | 用于更安全备份钱包的密钥池功能（topic 1414）· [本项目中该主题帖的首帖](490-key-pool-feature-for-safer-wallet-backup.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1414.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/235/) |

---

## 译文

SVN rev 163（0.3.13.3 版）加入了密钥池（key pool）功能。预先生成的新密钥在使用前会先在队列里存放一段时间，这样 wallet.dat 的备份里保存的就是你将来会用到的密钥。

眼下我把默认池大小设成了 100。可以用 -keypool= 来配置。注意，增大池子是要花一点时间的，所以别调得太夸张。每个密钥大约占 1K 磁盘空间。

我还没有处理这一功能的恢复问题。如果你真的恢复了一个旧的 wallet.dat，我想你可能需要删除 blk*.dat，好在重新下载的过程中重新找回你自己的交易。

我只做过适度的测试。在经过更多测试之前，你可能不想把它用在网站服务器上。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SVN rev 163 (ver 0.3.13.3) has the key pool feature.  Pre-generated new keys are aged in a queue before use, so that backups of wallet.dat hold keys you'll use in the future.

For now I made the default pool size 100.  It can be configured with -keypool=.  Be aware, it takes a little time to increase the pool size, so don't go crazy with it.  Disk space is about 1K per key.

I have not addressed the recovery side of this yet.  If you actually did restore an old wallet.dat, I think you may have to delete blk*.dat to rediscover your own transactions during the redownload.

I've only tested this moderately.  You might not want to use this for a website server until it's had some more testing.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1414.msg16316#msg16316>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/490/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Key pool feature for safer wallet backup", BitcoinTalk, October 9, 2010. <https://bitcointalk.org/index.php?topic=1414.msg16316#msg16316>
- **引用译文**：中本聪：《用于更安全备份钱包的密钥池功能》，BitcoinTalk 论坛，2010 年 10 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/490-key-pool-feature-for-safer-wallet-backup.md>

---

[← 上一帖](489-re-the-niche-list.md) · [返回帖文索引](README.md) · [下一帖 →](491-version-0-3-14.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
