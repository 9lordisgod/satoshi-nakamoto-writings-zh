# 回复：[补丁] 自动区块验证

> **原文标题**：Re: [PATCH] Automatic block validation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 17:08 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=832.msg9775#msg9775> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/392/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/188/#4> |
| 主题帖 | [补丁] 自动区块验证（topic 832）· [本项目中该主题帖的首帖](389-re-automatic-block-validation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=832.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/188/) |

---

## 译文

**[引用 satoshi 的发言（August 16, 2010, 03:25:54 PM）](https://bitcointalk.org/index.php?topic=832.msg9754#msg9754)**

> 或许可以在检查之后直接发起一次 AddToBlockIndex 或 Reorganize，但那要求细致得多。我也许应该把 AddToBlockIndex 中设置新最佳区块的那部分单独拆出来。最后我多半会那样做，而不是用下面这段代码。

这就是我最终在 SVN rev 139 里做的。

我没有删除坏链，而是在 ConnectBlock 里加了一个额外的 CheckBlock，这样坏区块一旦被踢出去，就再也回不到最佳链里了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: satoshi on August 16, 2010, 03:25:54 PM](https://bitcointalk.org/index.php?topic=832.msg9754#msg9754)**

> It would probably be possible to initiate an AddToBlockIndex or Reorganize after the check, but it would require a lot more careful attention.  I probably should break out part of AddToBlockIndex that sets the new best block.  I'll probably end up doing that instead of the code below.

This is what I ended up doing in SVN rev 139.

Instead of deleting the bad chain, I added an extra CheckBlock to ConnectBlock so bad blocks can't get back into the best chain once they're kicked out.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=832.msg9775#msg9775>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/392/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: [PATCH] Automatic block validation", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=832.msg9775#msg9775>
- **引用译文**：中本聪：《回复：[补丁] 自动区块验证》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/392-re-automatic-block-validation.md>

---

[← 上一帖](391-re-blocks-minus-1.md) · [返回帖文索引](README.md) · [下一帖 →](393-checking-the-block-chain-on-load.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
