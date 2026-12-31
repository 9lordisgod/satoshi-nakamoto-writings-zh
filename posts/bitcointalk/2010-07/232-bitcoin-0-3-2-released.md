# Bitcoin 0.3.2 发布

> **原文标题**：Bitcoin 0.3.2 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-17 21:35 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=437.msg3807#msg3807> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/232/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/118/#1> |
| 主题帖 | Bitcoin 0.3.2 发布（topic 437）· [本项目中该主题帖的首帖](232-bitcoin-0-3-2-released.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=437.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/118/) |

---

## 译文

下载链接现已放在 bitcoin.org 上。每个人都应该升级到这个版本。

- 增加了一个简单的安全防护，把迄今为止的区块链锁定下来。

- 减少了 addr 消息以节省带宽，现在已经有足够多的节点可以连接了。

- 西班牙语翻译由 milkiway 提供。

- 法语翻译由 aidos 提供。

这个安全防护的效果是：即使有人真的拥有超过全网 50% 的算力，也无法再回过头去重做昨天之前的区块链。（前提是你装上了这个更新）

从今以后，我可能会在每个版本里都放一个检查点（checkpoint）。一旦软件已经确定了被广泛接受的区块链是哪一条，就没有理由再留着几个月后回头修改这种不受欢迎的、虽然不大但非零的可能性。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Download links available now on bitcoin.org.  Everyone should upgrade to this version.

- Added a simple security safeguard that locks-in the block chain up to this point.

- Reduced addr messages to save bandwidth now that there are plenty of nodes to connect to.

- Spanish translation by milkiway.

- French translation by aidos.

The security safeguard makes it so even if someone does have more than 50% of the network's CPU power, they can't try to go back and redo the block chain before yesterday.  (if you have this update)

I'll probably put a checkpoint in each version from now on.  Once the software has settled what the widely accepted block chain is, there's no point in leaving open the unwanted non-zero possibility of revision months later.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=437.msg3807#msg3807>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/232/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin 0.3.2 released", BitcoinTalk, July 17, 2010. <https://bitcointalk.org/index.php?topic=437.msg3807#msg3807>
- **引用译文**：中本聪：《Bitcoin 0.3.2 发布》，BitcoinTalk 论坛，2010 年 7 月 17 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/232-bitcoin-0-3-2-released.md>

---

[← 上一帖](231-re-nenolod-the-guy-that-wants-to-prove-bitcoin.md) · [返回帖文索引](README.md) · [下一帖 →](233-re-bitcoin-snack-machine-fast-transaction.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
