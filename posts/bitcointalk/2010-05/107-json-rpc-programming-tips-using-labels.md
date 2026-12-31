# 用标签进行 JSON-RPC 编程的技巧

> **原文标题**：JSON-RPC programming tips using labels  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-05-26 18:27 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=157.msg1252#msg1252> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/107/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/59/#1> |
| 主题帖 | 用标签进行 JSON-RPC 编程的技巧（topic 157）· [本项目中该主题帖的首帖](107-json-rpc-programming-tips-using-labels.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=157.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/59/) |

---

## 译文

我加了一些与标签相关的函数，用来帮助管理每个用户的多个地址。新增或改名的函数有：

getreceivedbyaddress —— 单个地址收到的金额

getreceivedbylabel —— 具有该标签的所有地址收到的金额

listreceivedbyaddress —— 列出各地址及其收到的金额

listreceivedbylabel —— 列出各标签及其收到的金额

setlabel —— 为完整性补充的其他杂项标签功能

getlabel

getaddressesbylabel

为了保持一致，我把 getamountreceived 改名为 getreceivedbyaddress，把 getallreceived 改名为 listreceivedbyaddress。旧名称还在，以免破坏现有代码，但已弃用。

思路是：只要你每次调用 getnewaddress 时都带上用户名，就可以用那些 "bylabel" 函数拿到某个用户在所有地址合计收到的金额。这样你就可以随意更换他们的地址，不必操心去追踪他们所有的旧地址。

自动化更换用户接收地址的一个好办法：在显示他们的当前地址之前，先检查该地址是否收到过钱，如果收到过，就换一个新地址：

// 每当当前地址收到过钱，就取一个新地址

if (strAddr == "" || getreceivedbyaddress(strAddr) > 0)

strAddr = getnewaddress(strUsername); // 用用户名给该地址打标签

Display(strAddr); // 显示该用户当前的接收地址

// 获取该用户所有地址合计收到的金额

getreceivedbylabel(strUsername, 0) // 未确认

getreceivedbylabel(strUsername, 1) // 可用余额

如果你只是查询某个特定用户的余额，比如响应该用户自己的页面请求，就用 getreceivedbylabel；如果你要扫描所有用户，最好用 listreceivedbylabel 取回完整列表，再在结果里查找。用 getreceivedbylabel 逐个扫用户是 n 的平方，用 listreceivedbylabel 则是 n log n（或者线性）。

只有当你是靠轮询、以便一收到钱就主动采取行动——而不是用户自己打开网页、看到余额、再告诉你怎么处理——这时才真正需要扫描所有用户。轮询不必太频繁。如果你要求 1 个确认，反正平均也要 10 分钟，所以把轮询搞得比几分钟一次更频繁毫无意义。

如果你卖的是数字商品和服务——就算有人免费蹭到也不会损失多少，而且没法转卖牟利——我认为你接受 0 确认也没问题。

基本上只有当你卖的是黄金或货币这类东西时，才需要多个确认。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I added label related functions to help with managing multiple addresses per user.  New or renamed functions are:

getreceivedbyaddress -- amount received on a single address

getreceivedbylabel -- amount received by all addresses with this label

listreceivedbyaddress -- list addresses and amounts they've received

listreceivedbylabel -- list labels and amounts they've received

setlabel -- misc label functions for completeness

getlabel

getaddressesbylabel

For consistency I renamed getamountreceived->getreceivedbyaddress and getallreceived->listreceivedbyaddress.  The old names are still there so as not to break existing code, but they're deprecated.

The idea is that if you give the username whenever you call getnewaddress, you can get the user's total received across all their addresses using the "bylabel" functions.  You can freely change their address without worrying about tracking all their old addresses.

A good way to automate changing the user's receiving address: just before displaying their current address, check if it has been used to receive anything, if it has then replace it with a new one:

// Get a new address whenever the current one has received anything

if (strAddr == "" || getreceivedbyaddress(strAddr) > 0)

strAddr = getnewaddress(strUsername); // Label the address with username

Display(strAddr); // Display their current receiving address

// Get total received by all the user's addresses

getreceivedbylabel(strUsername, 0) // unconfirmed

getreceivedbylabel(strUsername, 1) // available balance

If you're just getting one particular user's balance, such as in response to a page request by that user, use getreceivedbylabel, but if you're scanning over all users, it's better to use listreceivedbylabel to get the complete list and scan against the result.  Scanning users with getreceivedbylabel would be n-squared, using listreceivedbylabel is n-log-n (or n linear).

You should only really need to scan all users if you're polling in order to spontaneously take action in response to money received, rather than the user going to a webpage, seeing their balance and telling you what to do with it.  It's not necessary to poll very frequently.  If you require 1 confirmation, that'll take an average of 10 minutes anyway, so there's no point in polling more often than every few minutes.

If you're selling digital goods and services, where you don't lose much if someone gets a free access, and it can't be resold for profit, I think you're fine to accept 0 confirmations.

It's mostly only if you were selling gold or currency that you'd need multiple confirmations.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=157.msg1252#msg1252>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/107/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "JSON-RPC programming tips using labels", BitcoinTalk, May 26, 2010. <https://bitcointalk.org/index.php?topic=157.msg1252#msg1252>
- **引用译文**：中本聪：《用标签进行 JSON-RPC 编程的技巧》，BitcoinTalk 论坛，2010 年 5 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-05/107-json-rpc-programming-tips-using-labels.md>

---

[← 上一帖](106-re-we-accept-bitcoins.md) · [返回帖文索引](README.md) · [下一帖 →](108-re-tracing-a-coin-s-lineage.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
