# 回复：工作量证明难度在上升

> **原文标题**：Re: Proof-of-work difficulty increasing  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-21 18:09 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=43.msg1648#msg1648> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/132/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/#40> |
| 主题帖 | 工作量证明难度在上升（topic 43）· [本项目中该主题帖的首帖](../2010-02/043-proof-of-work-difficulty-increasing.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=43.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/22/) |

---

## 译文

我把 hashmeter 这个点子整合进了 SVN 版本。它会在状态栏最左边那一格里显示 khash/s。

新增两条日志消息：

21/06/2010 01:23 hashmeter   2 CPUs    799 khash/s

21/06/2010 01:23 generated 50.00

在你的 `debug.log` 里 grep "generated" 可以看到你生成过什么，grep "hashmeter" 可以看到性能。在 Windows 下用：

findstr "hashmeter generated" "%appdata%\bitcoin\debug.log"

我的 hashmeter 消息是每小时一条。你觉得它应该多久出现一次？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I integrated the hashmeter idea into the SVN version.  It displays khash/s in the left section of the status bar.

Two new log messages:

21/06/2010 01:23 hashmeter   2 CPUs    799 khash/s

21/06/2010 01:23 generated 50.00

grep your debug.log for "generated" to see what you've generated, and grep for "hashmeter" to see the performance.  On windows, use:

findstr "hashmeter generated" "%appdata%\bitcoin\debug.log"

I have the hashmeter messages once an hour.  How often do you think it should be?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=43.msg1648#msg1648>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/132/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Proof-of-work difficulty increasing", BitcoinTalk, June 21, 2010. <https://bitcointalk.org/index.php?topic=43.msg1648#msg1648>
- **引用译文**：中本聪：《回复：工作量证明难度在上升》，BitcoinTalk 论坛，2010 年 6 月 21 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/132-re-proof-of-work-difficulty-increasing.md>

---

[← 上一帖](131-re-dying-bitcoins.md) · [返回帖文索引](README.md) · [下一帖 →](133-re-bitcoin-in-ubuntu-10-04.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
