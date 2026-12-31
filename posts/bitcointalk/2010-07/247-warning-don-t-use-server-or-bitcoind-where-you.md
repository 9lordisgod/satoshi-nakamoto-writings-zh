# 警告：不要在上网浏览的机器上使用 -server 或 bitcoind（v0.3.2 及更低版本）

> **原文标题**：Warning: don't use -server or bitcoind where you web browse (v0.3.2 and lower)  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-19 16:01 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=479.msg4263#msg4263> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/247/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/124/#1> |
| 主题帖 | 警告：不要在上网浏览的机器上使用 -server 或 bitcoind（v0.3.2 及更低版本）（topic 479）· [本项目中该主题帖的首帖](247-warning-don-t-use-server-or-bitcoind-where-you.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=479.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/124/) |

---

## 译文

不要在你用网页浏览器的机器上使用 -server 或 -daemon 开关，也不要在上面运行 bitcoind。它会在 127.0.0.1（本地回环地址）上打开 8332 端口，你会以为网页浏览器没法跨站点访问它，但其实是可以的。

我们正在赶一个很快就会发布的版本，会给 JSON-RPC 接口加上密码，但在那之前，请避免使用 -server 开关，也不要在运行 bitcoind 的同一台机器上上网浏览。

更新：

0.3.3 的 JSON-RPC HTTP 认证功能解决了这个问题。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Don't use the -server or -daemon switch or run bitcoind on a machine where you use a web browser.  It opens port 8332 on 127.0.0.1, the local loopback address, and you wouldn't think that web browsers could cross-site access it, but it is possible.

We're working on a release soon that puts a password on the JSON-RPC interface, but until then, avoid using the -server switch, and don't web browse on the same machine where bitcoind is running.

Update:

The JSON-RPC HTTP authentication feature in 0.3.3 solves this problem.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=479.msg4263#msg4263>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/247/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Warning: don't use -server or bitcoind where you web browse (v0.3.2 and lower)", BitcoinTalk, July 19, 2010. <https://bitcointalk.org/index.php?topic=479.msg4263#msg4263>
- **引用译文**：中本聪：《警告：不要在上网浏览的机器上使用 -server 或 bitcoind（v0.3.2 及更低版本）》，BitcoinTalk 论坛，2010 年 7 月 19 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/247-warning-don-t-use-server-or-bitcoind-where-you.md>

---

[← 上一帖](246-re-json-rpc-password.md) · [返回帖文索引](README.md) · [下一帖 →](248-re-json-rpc-password.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
