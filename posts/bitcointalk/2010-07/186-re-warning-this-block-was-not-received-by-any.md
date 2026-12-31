# 回复：警告：此区块未被任何其他节点接收

> **原文标题**：Re: Warning this block was not received by any other nodes  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-14 18:56 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=291.msg2913#msg2913> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/186/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/87/#19> |
| 主题帖 | 警告：此区块未被任何其他节点接收（topic 291）· [本项目中该主题帖的首帖](186-re-warning-this-block-was-not-received-by-any.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=291.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/87/) |

---

## 译文

Microsoft Security Essentials 的 Live Protection 拦截了你与网络之间的通信。你有连接，这让 Bitcoin 误以为自己是连着网的，但这些连接毫无动静，因为数据全被拦截了。

你需要在 Live Protection 中把 bitcoin.exe 设为例外进程。

这正在变成一个常见问题。应该有人把它写成一篇置顶帖。

"Warning: This block was not received by any other nodes" 这条消息出现在 Bitcoin 广播了一个区块、却没有任何人确认收到的时候。这个警告正是为这种情况准备的：出于某种原因，你明明有连接，但连接已经死掉，没有人能听到你。你的区块永远不会生效，因为没有人收到过它。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Microsoft Security Essentials Live Protection is blocking your communication with the network.  You have connections, which tricks Bitcoin into thinking it's connected, but they are silent because the data is being blocked.

You need to make bitcoin.exe an excluded process in Live Protection.

This is becoming a common problem.  Someone should write this up in a pegged thread.

The message "Warning: This block was not received by any other nodes" occurs when Bitcoin broadcasts a block, but nobody confirms they received it.  The warning is there just for this kind of situation, where for some reason you have connections, but they have gone dead and nobody can hear you.  Your block will never become valid because nobody received it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=291.msg2913#msg2913>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/186/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Warning this block was not received by any other nodes", BitcoinTalk, July 14, 2010. <https://bitcointalk.org/index.php?topic=291.msg2913#msg2913>
- **引用译文**：中本聪：《回复：警告：此区块未被任何其他节点接收》，BitcoinTalk 论坛，2010 年 7 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/186-re-warning-this-block-was-not-received-by-any.md>

---

[← 上一帖](185-re-runaway-cpu-usage-for-64bit-bitcoin-linux.md) · [返回帖文索引](README.md) · [下一帖 →](187-re-hash-sec-throttling-for-democracy.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
