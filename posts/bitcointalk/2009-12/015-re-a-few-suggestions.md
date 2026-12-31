# 回复：几点建议

> **原文标题**：Re: A few suggestions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-12-09 18:45 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=12.msg41#msg41> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/15/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/#2> |
| 主题帖 | 几点建议（topic 12）· [本项目中该主题帖的首帖](015-re-a-few-suggestions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=12.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/) |

---

## 译文

很有用的建议，谢谢。

**[引用 madhatter 的发言（December 09, 2009, 05:34:46 AM）](https://bitcointalk.org/index.php?topic=12.msg40#msg40)**

> - 当 Bitcoin 软件与一个对等节点（peer）建立连接（客户端 TCP 套接字）时，让客户端发送握手字符串。而现在是你让服务器端（服务器 TCP 套接字）发送握手。我这样提议当然是为了匿名性。对 ISP 来说，对客户端做端口扫描、查出它们在运行这个程序，实在太容易了。

这是个好主意。接受连接的一方只需忍住不发任何东西，直到收到一个有效握手。这样任何端口扫描都只能得到一个不会主动表明身份的死连接。

**引用**

> - 在握手过程中使用某种加密（和上面那条建议多少有些呼应），以便在 DPI（深度包检测）之下让人看不出这是什么软件。我真正想到的是中国 / 伊朗这类不自由（这里的“自由”是 freedom 意义上的）国家的人们。

我考虑过最终给所有连接都加上 SSL。我想，凡是达不到 SSL 的方案，在 DPI 面前都毫无意义。也许更好、更立竿见影的办法是通过 TOR 连接，0.2 版就能做到了。

**引用**

> - 需要某种 API，让这个系统能与网站集成，提供即开即用的服务。一个简单的 https 回执机制就能带来奇妙的效果。让客户端把每一笔收到的付款连同所有相关信息 post 到一个 https url，并提供状态更新。另外最好再有一个出站付款机制，这样就可以把出站付款（以及批量付款）自动化。状态可以通过 https 回执接口返回。

这是 0.2 之后议程上的主要事项之一。

**引用**

> - 固定端口 / 随机端口。加一个设置项，随机分配程序运行所用的端口。（也要能为限制极严的防火墙静态设置端口。）

是啊，如果端口总是一成不变，其他那些隐匿手段也就没什么意义了。

**引用**

> - UPnP 支持。让客户端在上游路由器上自动创建端口转发。默认启用。可以在选项菜单里关掉。

我很期待试试 UPnP。大多数 P2P 客户端一般都默认启用 UPnP 吗？

**引用**

> - 能够为 *NIX 系统编译无界面（只有控制台）的安装版本。还要能直接作为网络服务运行。或许可以用一个可 telnet 的端口来控制（甚至用 unix 套接字也可以）。

我还在琢磨管理接口怎样设计最好。也许是用命令行命令与后台守护进程（daemon）通信，查询收到的交易、发起对外转账。那样对自动化更友好。或者，在 80 以外的某个端口上开一个 http 接口、用浏览器来管理，你觉得怎么样？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Helpful suggestions, thanks.

**[Quote from: madhatter on December 09, 2009, 05:34:46 AM](https://bitcointalk.org/index.php?topic=12.msg40#msg40)**

> - When the bitcoin software establishes a connection with a peer (client TCP socket) have the client send the handshake string. Right now you have the server (server TCP socket) send the handshake. My reasons for this are anonymity of course. It is far too easy for ISPs to portscan clients and detect they are running this program.

That's a good idea.  The side accepting the connection just needs to withhold from sending anything until it receives a valid handshake.  Any portscan would only get a dead connection that doesn't volunteer to identify itself.

**Quote**

> - Use some sort of encryption during the handshake (sort of goes with the statement/request above) to obfuscate what the software is during DPI (deep packet inspection). I am really thinking about people in non-free (as in freedom) countries such as China/Iran.

I have thought about eventually SSLing all the connections.  I assume anything short of SSL would be pointless against DPI.  Maybe a better more immediate solution is to connect through TOR, which will be possible with 0.2.

**Quote**

> - Some sort of an API is needed so that this system can be integrated with websites to provide instant-on services. A simple https receipt mechanism would do wonders. Have the client post each incoming payment to an https url with all of the relevant information and provide status updates. Also an outbound payment mechanism would be nice. So one could automate payments (and batch payments) outbound. Status could be returned via the https receipt interface.

That's one of the main things on the agenda after 0.2.

**Quote**

> - Static port/Random port. Have a setting to randomly assign the port that it runs on. (also be able to set it statically for very restrictive firewalls).

Yeah, the other stealth stuff would be kinda pointless if it's always the same port number.

**Quote**

> - UPnP support. Have the client automatically create the port forward on upstream routers. Enabled by default. Can be turned off in the options menu.

I'm looking forward to trying UPnP.  Do most P2P clients typically have UPnP enabled by default?

**Quote**

> - Ability to compile a headless (console only) install for *NIX systems. Also have the ability to just run as a network service. Perhaps with a telnet-able port for control (or even a unix socket would be ok).

I'm still thinking about how best to structure the management interface.  Maybe command line commands to communicate with the background daemon to query transactions received and initiate sending transfers.  That would be more automation friendly.  Or what about an http interface on some port other than 80 to manage it with a browser?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=12.msg41#msg41>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/15/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A few suggestions", BitcoinTalk, December 9, 2009. <https://bitcointalk.org/index.php?topic=12.msg41#msg41>
- **引用译文**：中本聪：《回复：几点建议》，BitcoinTalk 论坛，2009 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-12/015-re-a-few-suggestions.md>

---

（已是第一帖） · [返回帖文索引](README.md) · [下一帖 →](016-re-a-few-suggestions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
