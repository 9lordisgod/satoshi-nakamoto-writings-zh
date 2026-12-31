# 回复：JSON-RPC 密码

> **原文标题**：Re: JSON-RPC password  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-23 20:39 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=461.msg5383#msg5383> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/260/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/#30> |
| 主题帖 | JSON-RPC 密码（topic 461）· [本项目中该主题帖的首帖](242-json-rpc-password.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=461.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/) |

---

## 译文

我认为如果没有 conf 文件，或者配置文件里不含 "rpcpassword"，就不应该默认禁用认证；但如果里面写的是 "rpcpassword=" 呢？

两边的道理我都认可。

如果程序员搞不清楚怎么在自己的语言（Fortran 或者别的什么）里做 HTTP 认证，或者他的 JSON-RPC 库根本不支持，那怎么办？是否应该允许他们显式地禁用密码要求？

反过来说，如果有一个模板 conf 文件，里面是这样：

rpcpassword=  # 在这里填入密码

很多系统都不允许不带密码登录，这个论坛就是一例。Gavin 的理由听起来更有力。

顺便说一句，这个我还没测过，但我希望在 conf 文件里写 rpcpassword=  是有效的。只有在你使用 -server、-daemon 或 bitcoind 时，才应该失败并给出警告。如果用不到密码，就应该没事。是这样吧？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I don't think authentication should be disabled by default if there's no conf file or the config file doesn't contain "rpcpassword", but what if it contains "rpcpassword="?

I can see both points.

What if the programmer can't figure out how to do HTTP authentication in their language (Fortran or whatever) or it's not even supported by their JSON-RPC library?  Should they be able to explicitly disable the password requirement?

OTOH, what if there's a template conf file, with

rpcpassword=  # fill in a password here

There are many systems that don't allow you to log in without a password.  This forum, for instance.  Gavin's point seems stronger.

BTW, I haven't tested it, but I hope having rpcpassword=  in the conf file is valid.  It's only if you use -server or -daemon or bitcoind that it should fail with a warning.  If it doesn't need the password, it should be fine.  Is that right?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=461.msg5383#msg5383>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/260/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC password", BitcoinTalk, July 23, 2010. <https://bitcointalk.org/index.php?topic=461.msg5383#msg5383>
- **引用译文**：中本聪：《回复：JSON-RPC 密码》，BitcoinTalk 论坛，2010 年 7 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/260-re-json-rpc-password.md>

---

[← 上一帖](259-re-faster-initial-block-download.md) · [返回帖文索引](README.md) · [下一帖 →](261-re-json-rpc-multiple-invocations.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
