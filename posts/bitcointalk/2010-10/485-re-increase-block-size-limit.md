# 回复：[补丁] 提高区块大小上限

> **原文标题**：Re: [PATCH] increase block size limit  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-10-04 19:48 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=1347.msg15366#msg15366> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/485/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/233/#9> |
| 主题帖 | [补丁] 提高区块大小上限（topic 1347）· [本项目中该主题帖的首帖](478-re-increase-block-size-limit.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=1347.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/233/) |

---

## 译文

它可以分阶段引入，比如：

if (blocknumber > 115000)

maxblocksize = largerlimit

它可以先进入远远超前的版本里，这样等到区块编号到达那个值、限制真正生效时，不带它的旧版本早已被淘汰。

等接近截止区块编号时，我可以给旧版本发一个警报，确保它们知道自己必须升级。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

It can be phased in, like:

if (blocknumber > 115000)

maxblocksize = largerlimit

It can start being in versions way ahead, so by the time it reaches that block number and goes into effect, the older versions that don't have it are already obsolete.

When we're near the cutoff block number, I can put an alert to old versions to make sure they know they have to upgrade.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=1347.msg15366#msg15366>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/485/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: [PATCH] increase block size limit", BitcoinTalk, October 4, 2010. <https://bitcointalk.org/index.php?topic=1347.msg15366#msg15366>
- **引用译文**：中本聪：《回复：[补丁] 提高区块大小上限》，BitcoinTalk 论坛，2010 年 10 月 4 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-10/485-re-increase-block-size-limit.md>

---

[← 上一帖](484-re-website-and-software-translations.md) · [返回帖文索引](README.md) · [下一帖 →](486-re-website-and-software-translations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
