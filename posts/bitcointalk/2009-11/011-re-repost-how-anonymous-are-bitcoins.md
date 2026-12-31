# 回复：转载：比特币有多匿名？

> **原文标题**：Re: Repost: How anonymous are bitcoins?  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-11-25 18:17 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=8.msg34#msg34> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/11/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/5/#2> |
| 主题帖 | 比特币有多匿名？（topic 8）· [本项目中该主题帖的首帖](010-repost-how-anonymous-are-bitcoins.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=8.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/5/) |

---

## 译文

> 网络上的节点能否看出比特币被送往哪个比特币地址、
>
> 又来自哪个比特币地址？区块里是否包含
>
> 比特币转入转出的历史？

比特币的收发都是通过比特币地址进行的，比特币地址本质上就是随机数，不含任何可识别身份的信息。

当你向 IP 地址发送时，交易仍会写入一个比特币地址。IP 地址只是用来连接接收方的计算机，向它请求一个全新的比特币地址，把交易直接交给接收方，并取得确认。

区块里包含一枚币被转入过的那些比特币地址的历史。如果使用这些比特币地址的人身份不明，而且每个地址只用一次，那么这些信息只能说明某个身份不明的人把一定数额转给了另一个人。

能否保持匿名或假名（pseudonymous），取决于你在使用比特币地址时是否泄露任何可识别身份的信息。如果你在网上公布自己的比特币地址，那你就是在把这个地址以及与之相关的所有交易，同你发帖所用的名字关联起来。如果你发帖用的昵称并没有和你的真实身份挂钩，那你仍然是假名的。

为了更好的隐私，最好每个比特币地址只用一次。你可以随时用 Options->Change Your Address（更改你的地址）来换地址。通过 IP 地址转账时，每次都会自动使用一个新的比特币地址。

> 节点能看出哪些比特币地址属于哪些 IP 地址吗？

不能。

> 第一次启动 bitcoin 时，有没有命令行选项可以启用
>
> SOCKS 代理？

在下一个版本（0.2 版）中，从第一次运行起就通过代理的命令行是：

bitcoin -proxy=127.0.0.1:9050

TOR 的麻烦在于：Bitcoin 最初用来发现其他节点的那台 IRC 服务器会封禁 TOR 的出口节点，所有 IRC 服务器都是如此。如果你之前已经连接过一次，那你就已经完成种子引导了；但第一次的话，你需要像下面这样提供一个节点的地址：

bitcoin -proxy=127.0.0.1:9050 -addnode=&lt;someipaddress>

如果有人运行的节点拥有可以接受入站连接的固定 IP 地址，愿意把自己的 IP 贴出来供 -addnode 使用，那就再好不过了。

> 如果你把比特币发送到一个通过网络地址转换（NAT）接有多个
>
> 客户端的 IP 地址，会发生什么？

你在 NAT 里把端口 8333 转发给了哪一台，哪一台就会收到。如果你的路由器转发时可以改端口号，你可以让不止一台客户端收到。比如，把端口 8334 转发到某台计算机的 8333 端口，发送方就可以发送到"x.x.x.x:8334"。

如果你的 NAT 不能转换端口号，那目前还没有更改 bitcoin 所绑定入站端口的命令行选项，不过我会研究一下。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

> Can nodes on the network tell from which and or to which bitcoin
>
> address coins are being sent? Do blocks contain a history of where
>
> bitcoins have been transfered to and from?

Bitcoins are sent to and from bitcoin addresses, which are essentially random numbers with no identifying information.

When you send to an IP address, the transaction is still written to a bitcoin address.  The IP address is only used to connect to the recipient's computer to request a fresh bitcoin address, give the transaction directly to the recipient and get a confirmation.

Blocks contain a history of the bitcoin addresses that a coin has been transferred to.  If the identities of the people using the bitcoin addresses are not known and each address is used only once, then this information only reveals that some unknown person transferred some amount to someone else.

The possibility to be anonymous or pseudonymous relies on you not revealing any identifying information about yourself in connection with the bitcoin addresses you use.  If you post your bitcoin address on the web, then you're associating that address and any transactions with it with the name you posted under.  If you posted under a handle that you haven't associated with your real identity, then you're still pseudonymous.

For greater privacy, it's best to use bitcoin addresses only once.  You can change addresses as often as you want using Options->Change Your Address.  Transfers by IP address automatically use a new bitcoin address each time.

> Can nodes tell which bitcoin addresses belong to which IP addresses?

No.

> Is there a command line option to enable the sock proxy the first
>
> time that bitcoin starts?

In the next release (version 0.2), the command line to run it through a proxy from the first time is:

bitcoin -proxy=127.0.0.1:9050

The problem for TOR is that the IRC server which Bitcoin uses to initially discover other nodes bans the TOR exit nodes, as all IRC servers do.  If you've already connected once before then you're already seeded, but for the first time, you'd need to provide the address of a node as such:

bitcoin -proxy=127.0.0.1:9050 -addnode=&lt;someipaddress>

If someone running a node with a static IP address that can accept incoming connections could post their IP to use for -addnode, that would be great.

> What happens if you send bitcoins to an IP address that has multiple
>
> clients connected through network address translation (NAT)?

Whichever one you've set your NAT to forward port 8333 to will receive it.  If your router can change the port number when it forwards, you could allow more than one client to receive.  For instance, if port 8334 forwards to a computer's port 8333, then senders could send to "x.x.x.x:8334"

If your NAT can't translate port numbers, there currently isn't a command line option to change the incoming port that bitcoin binds to, but I'll look into it.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=8.msg34#msg34>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/11/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Repost: How anonymous are bitcoins?", BitcoinTalk, November 25, 2009. <https://bitcointalk.org/index.php?topic=8.msg34#msg34>
- **引用译文**：中本聪：《回复：转载：比特币有多匿名？》，BitcoinTalk 论坛，2009 年 11 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-11/011-re-repost-how-anonymous-are-bitcoins.md>

---

[← 上一帖](010-repost-how-anonymous-are-bitcoins.md) · [返回帖文索引](README.md) · [下一帖 →](012-repost-linux-unix-compile.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
