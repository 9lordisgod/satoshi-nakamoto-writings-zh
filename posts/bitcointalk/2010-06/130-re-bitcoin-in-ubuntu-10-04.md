# 回复：Bitcoin 在 Ubuntu 10.04 下

> **原文标题**：Re: Bitcoin in Ubuntu 10.04  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-06-21 17:20 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=149.msg1646#msg1646> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/130/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/55/#9> |
| 主题帖 | Bitcoin 在 Ubuntu 10.04 下（topic 149）· [本项目中该主题帖的首帖](130-re-bitcoin-in-ubuntu-10-04.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=149.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/55/) |

---

## 译文

**[引用 NewLibertyStandard 的发言（May 23, 2010, 04:28:12 PM）](https://bitcointalk.org/index.php?topic=149.msg1203#msg1203)**

> Bitcoin 在 Ubuntu 的新默认主题下看起来很丑。似乎只有一部分（而非全部）主题设置被应用了。未被选中的文件菜单本应是浅色文字配深色背景，却错误地成了浅色文字配浅色背景。两者太接近了，在我的显示器上根本没法看清。应该在下一个稳定版发布之前把它修好。

这个问题现已在 SVN 版本中修复。

1) 菜单栏默认颜色。

2) 余额栏不再使用不同的颜色。

3) 比特币地址和余额背后的背景现在与工具栏同色。

我检查了所有标准主题，看起来在其中任何一个下都正常。

把 Ubuntu 的最小化、最大化、关闭按钮放到右边：

gconf-editor

apps->metacity->general

button\_layout=menu:minimize,maximize,close

考虑到 10 个用户里有 9 个都习惯按钮在右边，他们把这个设置也埋得实在太深了。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: NewLibertyStandard on May 23, 2010, 04:28:12 PM](https://bitcointalk.org/index.php?topic=149.msg1203#msg1203)**

> Bitcoin looks ugly in Ubuntu's new default theme. It seems that some, but not all of the theme settings are being picked up. The unselected file menu should have light text with a dark background, but it incorrectly has light text with a light background. They're similar enough that it's unreadable on my display. It should be fixed before the next stable release.

This is now fixed in the SVN version.

1) Menu bar default color.

2) Balance bar not a different color.

3) Background behind bitcoin address and balance now the same color as toolbar.

I checked all the standard themes and it seems reasonable with all of them.

Ubuntu minimize,maximize,close buttons to the right:

gconf-editor

apps->metacity->general

button\_layout=menu:minimize,maximize,close

They've got it awfully buried considering 9 out of 10 users are used to having it on the right.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=149.msg1646#msg1646>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/130/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin in Ubuntu 10.04", BitcoinTalk, June 21, 2010. <https://bitcointalk.org/index.php?topic=149.msg1646#msg1646>
- **引用译文**：中本聪：《回复：Bitcoin 在 Ubuntu 10.04 下》，BitcoinTalk 论坛，2010 年 6 月 21 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-06/130-re-bitcoin-in-ubuntu-10-04.md>

---

[← 上一帖](129-re-get-5-free-bitcoins-from-freebitcoins-appspot.md) · [返回帖文索引](README.md) · [下一帖 →](131-re-dying-bitcoins.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
