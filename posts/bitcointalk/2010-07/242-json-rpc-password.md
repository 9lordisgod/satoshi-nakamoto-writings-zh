# JSON-RPC 密码

> **原文标题**：JSON-RPC password  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-18 20:49 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=461.msg4059#msg4059> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/242/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/#1> |
| 主题帖 | JSON-RPC 密码（topic 461）· [本项目中该主题帖的首帖](242-json-rpc-password.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=461.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/) |

---

## 译文

我已经把给 JSON-RPC 加密码的改动上传到 SVN。如果你已经搭好了构建环境，请帮忙测试一下。

-server 开关被替换成了 -rpcpw=&lt;password>，bitcoind 也用这个开关。

bitcoin -rpcpw=&lt;password>    -- 运行并保持 JSON-RPC 端口开放

bitcoind -rpcpw=&lt;password>   -- 带密码的守护进程

如果你对这个开关的名字有更好的想法，请告诉我，但请记住，最终还会有一个用来加密数据库的密码。我不太确定，不过我想这两者可能会需要用不同的密码。

如果你不设置密码，它会给出警告。

现在所有命令都要求把密码作为第一个参数。运行 "bitcoind help" 时它会告诉你这一点。

核心代码如下：

// Check password

if (params.size() &lt; 1 || params[0].type() != str\_type)

throw runtime\_error("First parameter must be the password.");

if (params[0].get\_str() != strRPCPassword)

{

if (strRPCPassword.size() &lt; 15)

Sleep(50);

begin = strRequest.end();

printf("ThreadRPCServer incorrect password attempt

");

throw runtime\_error("Incorrect password.");

}

对这些决定有什么意见吗？

1) if (strRPCPassword.size() &lt; 15) Sleep(50);  -- 意思是：如果密码比较短，每次尝试之后就等待 50 毫秒。这可能被拿来搞 DoS 攻击，但我认为，如果密码本身就短，防住暴力密码扫描更重要。这可能会让外人推断出密码是否少于 15 个字符，但少于 15 个字符并不算什么值得注意的信息，大多数密码都不到 15 个字符。想堵死 DoS 的可能性，用 15 个字符或更长的密码就行。

2) begin = strRequest.end();  -- 如果是单个请求里带多次调用，只要其中一次密码不对，我就把其余的全部丢弃。这是为了防止有人在一个数据包里塞进数百万次密码尝试。你觉得呢，这样做对吗？（多次调用反正可能几乎从来没人用）

我还修复了帮助里列出的那两个重复的命令：

getaddressesbylabel &lt;pw> &lt;label>

getbalance &lt;pw>

getblockcount &lt;pw>

getblocknumber &lt;pw>

getconnectioncount &lt;pw>

getdifficulty &lt;pw>

getgenerate &lt;pw>

getinfo &lt;pw>

getlabel &lt;pw> &lt;bitcoinaddress>

getnewaddress &lt;pw> [label]

getreceivedbyaddress &lt;pw> &lt;bitcoinaddress> [minconf=1]

getreceivedbylabel &lt;pw> &lt;label> [minconf=1]

help &lt;pw>

listreceivedbyaddress &lt;pw> [minconf=1] [includeempty=false]

listreceivedbylabel &lt;pw> [minconf=1] [includeempty=false]

sendtoaddress &lt;pw> &lt;bitcoinaddress> &lt;amount> [comment] [comment-to]

setgenerate &lt;pw> &lt;generate> [genproclimit]

setlabel &lt;pw> &lt;bitcoinaddress> &lt;label>

stop &lt;pw>

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I uploaded to SVN my changes to add a password to JSON-RPC.  If you're set up to build, please test it.

The -server switch is replaced with -rpcpw=&lt;password>, which is also used with bitcoind.

bitcoin -rpcpw=&lt;password>    -- runs with JSON-RPC port open

bitcoind -rpcpw=&lt;password>   -- daemon with password

If you have a better idea for the switch name, let me know, but keep in mind there will eventually be a password for encrypting the database too.  I'm not sure but I think they may want to use different passwords for the two.

It gives a warning if you don't set a password.

All commands now require the password as the first parameter.  It'll tell you that if you run "bitcoind help".

The central code:

// Check password

if (params.size() &lt; 1 || params[0].type() != str\_type)

throw runtime\_error("First parameter must be the password.");

if (params[0].get\_str() != strRPCPassword)

{

if (strRPCPassword.size() &lt; 15)

Sleep(50);

begin = strRequest.end();

printf("ThreadRPCServer incorrect password attempt

");

throw runtime\_error("Incorrect password.");

}

Any comments on these decisions?

1) if (strRPCPassword.size() &lt; 15) Sleep(50);  -- this means if it's a short password, it'll wait 50ms after each attempt.  This might be used as a DoS attack, but I figured if it's a short password, it's more important to protect against brute force password scan.  This may tell outsiders whether the password is less than 15 characters, but less than 15 isn't all that noteworthy, most passwords are less than 15.  If you want to close the DoS possibility, just use a password 15 characters or longer.

2) begin = strRequest.end();  -- if it's a single request with multiple invocations, I throw away the rest if one has a bad password.  This is so you can't stuff it with millions of password attempts in one packet.  What do you think, is this the right thing to do?  (multiple invocation is probably almost never used anyway)

I also fixed the two duplicated commands listed in the help:

getaddressesbylabel &lt;pw> &lt;label>

getbalance &lt;pw>

getblockcount &lt;pw>

getblocknumber &lt;pw>

getconnectioncount &lt;pw>

getdifficulty &lt;pw>

getgenerate &lt;pw>

getinfo &lt;pw>

getlabel &lt;pw> &lt;bitcoinaddress>

getnewaddress &lt;pw> [label]

getreceivedbyaddress &lt;pw> &lt;bitcoinaddress> [minconf=1]

getreceivedbylabel &lt;pw> &lt;label> [minconf=1]

help &lt;pw>

listreceivedbyaddress &lt;pw> [minconf=1] [includeempty=false]

listreceivedbylabel &lt;pw> [minconf=1] [includeempty=false]

sendtoaddress &lt;pw> &lt;bitcoinaddress> &lt;amount> [comment] [comment-to]

setgenerate &lt;pw> &lt;generate> [genproclimit]

setlabel &lt;pw> &lt;bitcoinaddress> &lt;label>

stop &lt;pw>

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=461.msg4059#msg4059>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/242/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "JSON-RPC password", BitcoinTalk, July 18, 2010. <https://bitcointalk.org/index.php?topic=461.msg4059#msg4059>
- **引用译文**：中本聪：《JSON-RPC 密码》，BitcoinTalk 论坛，2010 年 7 月 18 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/242-json-rpc-password.md>

---

[← 上一帖](241-re-bitcoin-0-3-2-released.md) · [返回帖文索引](README.md) · [下一帖 →](243-re-msvc-build-and-sha-256.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
