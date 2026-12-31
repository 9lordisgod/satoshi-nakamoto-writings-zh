# 回复：溢出 bug，严重

> **原文标题**：Re: overflow bug SERIOUS  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-15 21:40 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=823.msg9548#msg9548> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/371/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/#16> |
| 主题帖 | 溢出 bug，严重（topic 823）· [本项目中该主题帖的首帖](368-re-overflow-bug-serious.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=823.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/185/) |

---

## 译文

补丁已经上传到 SVN rev 132！

目前建议的步骤：

1) 关闭程序。

2) 下载 knightmb 的 blk 文件。（替换你的 blk0001.dat 和 blkindex.dat 文件）

3) 升级。

4) 启动时应该只有不到 74000 个区块。让它把其余的重新下载完。

如果你不想用 knightmb 的文件，也可以直接删掉你的 blk*.dat 文件，但如果所有人同时下载整个区块索引，网络会承受很大压力。

我很快会把发布版构建出来。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Patch is uploaded to SVN rev 132!

For now, recommended steps:

1) Shut down.

2) Download knightmb's blk files.  (replace your blk0001.dat and blkindex.dat files)

3) Upgrade.

4) It should start out with less than 74000 blocks. Let it redownload the rest.

If you don't want to use knightmb's files, you could just delete your blk*.dat files, but it's going to be a lot of load on the network if everyone is downloading the whole block index at once.

I'll build releases shortly.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=823.msg9548#msg9548>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/371/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: overflow bug SERIOUS", BitcoinTalk, August 15, 2010. <https://bitcointalk.org/index.php?topic=823.msg9548#msg9548>
- **引用译文**：中本聪：《回复：溢出 bug，严重》，BitcoinTalk 论坛，2010 年 8 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/371-re-overflow-bug-serious.md>

---

[← 上一帖](370-re-overflow-bug-serious.md) · [返回帖文索引](README.md) · [下一帖 →](372-re-overflow-bug-serious.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
