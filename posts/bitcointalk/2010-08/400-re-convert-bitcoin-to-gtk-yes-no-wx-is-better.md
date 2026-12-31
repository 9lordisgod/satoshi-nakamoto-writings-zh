# 回复：把 Bitcoin 转换成 GTK：要？不要？wx 更好？

> **原文标题**：Re: Convert Bitcoin to GTK: Yes?  No?  wx is better?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-19 18:44 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=867.msg10272#msg10272> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/400/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/196/#9> |
| 主题帖 | 把 Bitcoin 转换成 GTK：要？不要？wx 更好？（topic 867）· [本项目中该主题帖的首帖](400-re-convert-bitcoin-to-gtk-yes-no-wx-is-better.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=867.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/196/) |

---

## 译文

**[引用 BioMike 的发言（August 19, 2010, 08:05:18 AM）](https://bitcointalk.org/index.php?topic=867.msg10226#msg10226)**

> WxWidgets 本身并不算什么问题。我的问题在于所用的版本（2.9），许多发行版的打包者认为它不稳定（尽管 WxWidgets 的开发者说并非如此）。另一方面，据我所知，WxWidgets 在 Linux 下是用 gtk 来绘制整个界面的，这让比特币的开发者可以轻松实现跨平台。

wxWidgets 2.9 是他们的第一个 UTF-8 版本。我们在所有平台上都是 UTF-8，包括 Windows。

2.8 的发行版软件包是 UTF-16 的，只会让人栽跟头。大家被 2.8 折腾得够呛——它的 wxString UTF-16/ANSI 条件编译选项带来了无穷无尽的构建问题——直到我们统一改用 2.9。而且在用 2.8 的时候，我们用的是 ANSI，那只是在 wxWidgets 支持 UTF-8 之前的临时权宜之计。

这个问题会自己解决。假以时日，2.9 会成为更主流的版本。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: BioMike on August 19, 2010, 08:05:18 AM](https://bitcointalk.org/index.php?topic=867.msg10226#msg10226)**

> WxWidgets is not really a problem. My problem is the version that is used (2.9), which is considered unstable by many distro packagers (although the WxWidgets devs say it isn't). On the other side, as far as I know WxWidgets uses gtk under Linux for drawing the whole stuff and makes it for the bitcoins devs easy to make things cross platform.

wxWidgets 2.9 is their first UTF-8 version.  We are UTF-8 on all platforms including Windows.

The distro packages of 2.8 are UTF-16, so they just trip people up.  People had endless build problems with 2.8 and its wxString UTF-16/ANSI conditional build options until we standardized on 2.9.  Also, to use 2.8, we were using ANSI, which was just a temporary stopgap until wxWidgets supported UTF-8.

This is a problem that will solve itself.  With time, 2.9 will become a more mainline release.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=867.msg10272#msg10272>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/400/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Convert Bitcoin to GTK: Yes?  No?  wx is better?", BitcoinTalk, August 19, 2010. <https://bitcointalk.org/index.php?topic=867.msg10272#msg10272>
- **引用译文**：中本聪：《回复：把 Bitcoin 转换成 GTK：要？不要？wx 更好？》，BitcoinTalk 论坛，2010 年 8 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/400-re-convert-bitcoin-to-gtk-yes-no-wx-is-better.md>

---

[← 上一帖](399-re-checking-the-block-chain-on-load.md) · [返回帖文索引](README.md) · [下一帖 →](401-re-howto-compiling-bitcoin-on-ubuntu-10-04.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
