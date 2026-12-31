# 不依赖 wxWidgets 的 bitcoind

> **原文标题**：bitcoind without wxWidgets  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-26 17:23 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=576.msg5904#msg5904> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/278/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/136/#1> |
| 主题帖 | 不依赖 wxWidgets 的 bitcoind（topic 576）· [本项目中该主题帖的首帖](278-bitcoind-without-wxwidgets.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=576.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/136/) |

---

## 译文

bitcoind 里那几处 wxBase 依赖，我把最后一处也替换掉了。

从 SVN rev 112 起，bitcoind 不用 wxWidgets 或 wxBase 也能编译。

init.cpp 里新增了 main(int argc, char* argv[])。CMyApp 和 Startup 文件夹相关的代码移到了 ui.cpp。bitcoind 不再链接 ui.cpp 和 uibase.cpp。

各个 makefile 里都有 -DGUI，用来控制是否使用 GUI。

我在 MinGW、VC 和 Ubuntu 上做了测试编译。不确定有没有弄坏 Mac OSX 的构建，需要有人检查一下。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I replaced the last of the few wxBase dependencies in bitcoind.

bitcoind now compiles without wxWidgets or wxBase in SVN rev 112.

main(int argc, char* argv[]) is added to init.cpp.  CMyApp and the Startup folder stuff are moved to ui.cpp.  ui.cpp and uibase.cpp aren't linked by bitcoind.

The makefiles have -DGUI to control whether the GUI is used.

I test compiled MinGW, VC and Ubuntu.  I don't know if I broke the Mac OSX build, someone will need to check that.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=576.msg5904#msg5904>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/278/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "bitcoind without wxWidgets", BitcoinTalk, July 26, 2010. <https://bitcointalk.org/index.php?topic=576.msg5904#msg5904>
- **引用译文**：中本聪：《不依赖 wxWidgets 的 bitcoind》，BitcoinTalk 论坛，2010 年 7 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/278-bitcoind-without-wxwidgets.md>

---

[← 上一帖](277-re-stealing-coins.md) · [返回帖文索引](README.md) · [下一帖 →](279-re-bitcoin-x64-for-windows.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
