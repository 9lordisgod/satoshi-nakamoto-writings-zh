# 回复：出错了——请帮帮我！

> **原文标题**：Re: ERROR - PLEASE HELP ME!  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-23 18:22 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1530.msg18241#msg18241> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/493/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/237/#21> |
| 主题帖 | 出错了——请帮帮我！（topic 1530）· [本项目中该主题帖的首帖](493-re-error-please-help-me.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1530.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/237/) |

---

## 译文

**[引用 theymos 的发言（October 21, 2010, 10:00:26 PM）](https://bitcointalk.org/index.php?topic=1530.msg17955#msg17955)**

> 他的区块计数一直“卡”在 1698。

他之前一直在以 1.0 的难度生成无效区块。他的 blk0001.dat 或 blkindex.dat 文件里肯定有一条损坏的记录。他只需要删掉 blk*.dat，让它重新下载即可。

安全锁定机制检测到了这个问题，并显示出 "WARNING: Displayed transactions may not be correct!"（警告：显示的交易可能不正确！），因为它发现有另一条更长的链存在，而它无法接受这条链。安全锁定机制不能停止生成，否则会制造出一种攻击的可能。

**[引用 gavinandresen 的发言（October 22, 2010, 02:25:14 PM）](https://bitcointalk.org/index.php?topic=1530.msg18074#msg18074)**

> 在你拿到直到最后一个区块检查点的全部区块之前，Bitcoin 客户端确实不应该允许生成比特币。

好主意，我做了一个修改，确保在检查点区块 74000 之前不会开始生成。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: theymos on October 21, 2010, 10:00:26 PM](https://bitcointalk.org/index.php?topic=1530.msg17955#msg17955)**

> his block count remains "stuck" at 1698.

He was generating invalid blocks at difficulty 1.0.  He must have a corrupted entry in his blk0001.dat or blkindex.dat file.  He just needs to delete blk*.dat and let it redownload.

The safety lockdown detected the problem and was displaying "WARNING: Displayed transactions may not be correct!" because it saw a longer chain existed that it was unable to accept.  The safety lockdown cannot stop generation or it would create an attack possibility.

**[Quote from: gavinandresen on October 22, 2010, 02:25:14 PM](https://bitcointalk.org/index.php?topic=1530.msg18074#msg18074)**

> The Bitcoin client really shouldn't allow coin generation until you have all of the blocks up to the last block checkpoint.

Good idea, I made a change to make sure it won't generate before checkpoint block 74000.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1530.msg18241#msg18241>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/493/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: ERROR - PLEASE HELP ME!", BitcoinTalk, October 23, 2010. <https://bitcointalk.org/index.php?topic=1530.msg18241#msg18241>
- **引用译文**：中本聪：《回复：出错了——请帮帮我！》，BitcoinTalk 论坛，2010 年 10 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/493-re-error-please-help-me.md>

---

[← 上一帖](492-re-website-and-software-translations.md) · [返回帖文索引](README.md) · [下一帖 →](494-re-error-please-help-me.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
