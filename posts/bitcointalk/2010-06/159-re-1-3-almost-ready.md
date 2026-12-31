# 回复：1.3 即将就绪

> **原文标题**：Re: 1.3 almost ready  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-27 15:30 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=199.msg1834#msg1834> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/159/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/#35> |
| 主题帖 | 0.3 即将就绪——请帮忙测试 Mac 版本！（topic 199）· [本项目中该主题帖的首帖](134-0-3-almost-ready-please-test-the-mac-version.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=199.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/72/) |

---

## 译文

MinGW 依然只有那个经典、稳定的 3.4.5 可用。他们没什么理由去更新它。

我看过 3.4.5 编译出来的 SHA 反汇编代码，完全看不出还有任何改进的余地。很难想象还能从里面再挤出 8% 来。有没有可能 Windows 那边就是多了 8% 的开销？又没有系统调用之类的，就是纯粹的密集计算代码，任务切换和其他日常维护操作能夺走这么多性能吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

MinGW still only has good old stable 3.4.5.  There's not much reason for them to update it.

When I looked at the 3.4.5 compiled SHA disassembly, I couldn't see any room for improvement at all.  I can't imagine how 8% more could be squeezed out of it.  Is it possible Windows could have 8% more overhead?  Not making system calls or anything, just plain busy computational code, could task switching and other housekeeping operations take away that much?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=199.msg1834#msg1834>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/159/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 1.3 almost ready", BitcoinTalk, June 27, 2010. <https://bitcointalk.org/index.php?topic=199.msg1834#msg1834>
- **引用译文**：中本聪：《回复：1.3 即将就绪》，BitcoinTalk 论坛，2010 年 6 月 27 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/159-re-1-3-almost-ready.md>

---

[← 上一帖](158-re-ipv6-headless-client-and-more.md) · [返回帖文索引](README.md) · [下一帖 →](160-re-major-meltdown.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
