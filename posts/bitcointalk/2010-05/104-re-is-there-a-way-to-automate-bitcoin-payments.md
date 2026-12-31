# 回复：网站有没有办法把比特币收款自动化？

> **原文标题**：Re: Is there a way to automate bitcoin payments for a website?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-18 02:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=112.msg1143#msg1143> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/104/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/47/#7> |
| 主题帖 | 网站有没有办法把比特币收款自动化？（topic 112）· [本项目中该主题帖的首帖](104-re-is-there-a-way-to-automate-bitcoin-payments.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=112.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/47/) |

---

## 译文

回得有点晚，但以防别人也遇到同样的问题。编译输出里有 2 个警告（每个有 20 行长）和 2 个链接错误。错误是：

**引用**

> obj/nogui/init.o(.gnu.linkonce.t._ZNK13wxArrayString4ItemEm+0x13): In function `wxArrayString::Item(unsigned long) const':
>
> /usr/local/include/wx-2.9/wx/buffer.h:42: undefined reference to `wxTheAssertHandler'
>
> obj/nogui/init.o(.gnu.linkonce.t._ZNK13wxArrayString4ItemEm+0x45): In function `wxArrayString::Item(unsigned long) const':
>
> /usr/src/bitcoin/trunk/uint256.h:526: undefined reference to `wxOnAssert(char const*, int, char const*, char const*, wchar\_t const*)'

这些多半是因为换用了 wxWidgets 的 release 构建而不是 debug 构建。他们正在走向只保留 debug 构建、抛弃 release 构建，所以他们多半并不在意他们的 release 构建因为引用了根本不存在的断言相关的东西而坏掉了。debug 构建没什么可怕的。它完全适合用于发布。

bitcoind 以守护进程的方式运行，既可以用命令行控制，也可以用 JSON-RPC 控制。

感谢 madhatter 和 generica 详细整理了在 freebsd 上构建的说明。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

A little late, but in case anyone else has the same issue.  The compile dump had 2 warnings (that were 20 lines long) and 2 link errors.  The errors were:

**Quote**

> obj/nogui/init.o(.gnu.linkonce.t._ZNK13wxArrayString4ItemEm+0x13): In function `wxArrayString::Item(unsigned long) const':
>
> /usr/local/include/wx-2.9/wx/buffer.h:42: undefined reference to `wxTheAssertHandler'
>
> obj/nogui/init.o(.gnu.linkonce.t._ZNK13wxArrayString4ItemEm+0x45): In function `wxArrayString::Item(unsigned long) const':
>
> /usr/src/bitcoin/trunk/uint256.h:526: undefined reference to `wxOnAssert(char const*, int, char const*, char const*, wchar\_t const*)'

Those are probably due to switching to the release build of wxWidgets instead of debug.  They're moving towards only debug build and ditching the release build, so they probably don't care that their release build is broken by referring to non-existent assert stuff.  There's nothing to fear about the debug build.  It's fully suitable for releases.

bitcoind runs as a daemon and can either be controlled by command line or JSON-RPC.

Thanks madhatter and generica for detailing the instructions for building on freebsd.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=112.msg1143#msg1143>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/104/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Is there a way to automate bitcoin payments for a website?", BitcoinTalk, May 18, 2010. <https://bitcointalk.org/index.php?topic=112.msg1143#msg1143>
- **引用译文**：中本聪：《回复：网站有没有办法把比特币收款自动化？》，BitcoinTalk 论坛，2010 年 5 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/104-re-is-there-a-way-to-automate-bitcoin-payments.md>

---

[← 上一帖](103-re-setting-up-multiple-bitcoin-machines-behind.md) · [返回帖文索引](README.md) · [下一帖 →](105-re-ummmm-where-did-my-bitcoins-go.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
