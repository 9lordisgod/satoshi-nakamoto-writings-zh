# 回复：0.3.1 候选版本，请帮忙测试

> **原文标题**：Re: 0.3.1 release candidate, please test  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-15 17:56 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=383.msg3221#msg3221> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/195/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/#7> |
| 主题帖 | Bitcoin 0.3.1 发布（topic 383）· [本项目中该主题帖的首帖](193-bitcoin-0-3-1-released.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=383.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/) |

---

## 译文

我不觉得你有什么特别的问题。我认为你的系统之所以卡，是因为你同时运行的东西太多，内存满了就开始频繁使用页面文件（pagefile）。你已经确认过，关掉生成功能后 CPU 占用就降到 0%，所以这些 CPU 占用肯定全都来自空闲优先级的线程。0.3.1 里没有任何会影响到这些方面的改动。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I don't think you have a particular problem, I think your system is laggy because you're running a lot of things at once and hitting the pagefile because memory is full.  You confirmed when you shut off generation that your CPU drops to 0%, so the CPU usage is definitely all idle priority.  There's nothing in the 0.3.1 that would affect these things.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=383.msg3221#msg3221>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/195/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: 0.3.1 release candidate, please test", BitcoinTalk, July 15, 2010. <https://bitcointalk.org/index.php?topic=383.msg3221#msg3221>
- **引用译文**：中本聪：《回复：0.3.1 候选版本，请帮忙测试》，BitcoinTalk 论坛，2010 年 7 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/195-re-0-3-1-release-candidate-please-test.md>

---

[← 上一帖](194-re-0-3-1-release-candidate-please-test.md) · [返回帖文索引](README.md) · [下一帖 →](196-re-website-and-software-translations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
