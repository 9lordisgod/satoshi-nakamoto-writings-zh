# Bitcoin 0.3.1 发布

> **原文标题**：Bitcoin 0.3.1 released  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-15 17:05 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=383.msg3198#msg3198> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/193/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/#1> |
| 主题帖 | Bitcoin 0.3.1 发布（topic 383）· [本项目中该主题帖的首帖](193-bitcoin-0-3-1-released.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=383.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/106/) |

---

## 译文

这是一个修复 bug 的维护版本。现在已经上传到 SourceForge。Mac OS X 不需要任何修复，所以我们其实不必更新它，0.3.0 依然可用。

下载链接在 bitcoin.org 上

变更：

- 新增 Tiago Faria 的葡萄牙语翻译

Windows

- 修复了用户名中含非 ASCII 字符时出现的 22DbRunRecoveryException

Linux

- Laszlo 的修复：把生成线程降到最低优先级

- 修复了 libcrypto 链接出问题的情况

- Gavin Andresen 实现的 "start on windowing system startup"（窗口系统启动时自动运行）选项

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

This is a bugfix maintenance release.  It is now uploaded to SourceForge.  Mac OS X didn't need any fixes so we don't really need to update it, 0.3.0 is still good.

The download links are on bitcoin.org

Changes:

- Added Portuguese translation by Tiago Faria

Windows

- Fix for 22DbRunRecoveryException if your username has non-ascii characters in it

Linux

- Laszlo's fix for lowering generate thread to lowest priority

- Fix for if you're having trouble with libcrypto linkage

- Gavin Andresen's implementation of "start on windowing system startup" option

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=383.msg3198#msg3198>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/193/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Bitcoin 0.3.1 released", BitcoinTalk, July 15, 2010. <https://bitcointalk.org/index.php?topic=383.msg3198#msg3198>
- **引用译文**：中本聪：《Bitcoin 0.3.1 发布》，BitcoinTalk 论坛，2010 年 7 月 15 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/193-bitcoin-0-3-1-released.md>

---

[← 上一帖](192-re-resource-hog.md) · [返回帖文索引](README.md) · [下一帖 →](194-re-0-3-1-release-candidate-please-test.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
