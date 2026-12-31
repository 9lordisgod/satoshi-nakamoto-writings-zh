# 命令行与 JSON-RPC

> **原文标题**：Command Line and JSON-RPC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-02-23 22:15 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=63.msg452#msg452> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/71/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/#1> |
| 主题帖 | 命令行与 JSON-RPC（topic 63）· [本项目中该主题帖的首帖](071-command-line-and-json-rpc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=63.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/37/) |

---

## 译文

SVN 上的 0.2.6 版本现在可以作为守护进程（daemon）运行，并通过命令行或 JSON-RPC 来控制。

在 Linux 上需要安装 libgtk2.0-0，但不需要 GUI 正在运行。希望 gtk 能在没有窗口系统的情况下安装。

以守护进程方式启动的命令是：

bitcoin -daemon [switches...]

或者，要想正常跑 UI，同时又能通过命令行或 JSON-RPC 控制，就用 “-server” 开关。

bitcoin -server [switches...]

无论用哪个开关，它都会运行一个 HTTP JSON-RPC 服务器，在 127.0.0.1:8332 上接受本地套接字连接。这个端口绑定在回环地址上，只能从本机访问，但本机的任何账户都行，不限于它运行所在的那个用户。

通过命令行控制它时，接口形式是：不带任何开关的命令名，后面跟参数（如果有的话）。

bitcoin &lt;command> [params...]

例如：

bitcoin getinfo

bitcoin getdifficulty

bitcoin setgenerate true

bitcoin stop

它是一个简单的 JSON-RPC 客户端，会把 JSON 结果打印出来。命令列表见 rpc.cpp。

Web 应用或任何自动化程序通常会直接使用 JSON-RPC，而不是命令行。所有主流语言都有 JSON-RPC 库。在 PHP 和 Python 这类脚本语言里，调用语法就像调用本地函数一样自然。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Version 0.2.6 on SVN can now run as a daemon and be controlled by command line or JSON-RPC.

On Linux it needs libgtk2.0-0 installed, but does not need a GUI running.  Hopefully gtk can be installed without having a windowing system installed.

The command to start as a daemon is:

bitcoin -daemon [switches...]

Or, to run the UI normally and also be able to control it from command line or JSON-RPC, use the "-server" switch.

bitcoin -server [switches...]

With either switch, it runs an HTTP JSON-RPC server that accepts local socket connections on 127.0.0.1:8332.  The port is bound to loopback and can only be accessed from the local machine, but from any account, not just the user it's running under.

To control it from the command line, the interface is a command name without any switches, followed by parameters if any.

bitcoin &lt;command> [params...]

For example:

bitcoin getinfo

bitcoin getdifficulty

bitcoin setgenerate true

bitcoin stop

It's a simple JSON-RPC client and prints the JSON result.  Look at rpc.cpp for the list of commands.

Web apps or anything automated will normally use JSON-RPC directly, not command line.  There are JSON-RPC libraries for all the major languages.  In script languages like PHP and Python the syntax is as natural as calling a local function.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=63.msg452#msg452>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/71/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Command Line and JSON-RPC", BitcoinTalk, February 23, 2010. <https://bitcointalk.org/index.php?topic=63.msg452#msg452>
- **引用译文**：中本聪：《命令行与 JSON-RPC》，BitcoinTalk 论坛，2010 年 2 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-02/071-command-line-and-json-rpc.md>

---

[← 上一帖](070-re-ui-improvements.md) · [返回帖文索引](README.md) · [下一帖 →](072-re-bitcoin-address-collisions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
