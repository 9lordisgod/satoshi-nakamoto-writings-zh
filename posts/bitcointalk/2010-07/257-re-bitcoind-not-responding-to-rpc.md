# 回复：bitcoind 不响应 RPC

> **原文标题**：Re: bitcoind not responding to RPC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-23 17:23 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=548.msg5339#msg5339> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/257/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/128/#6> |
| 主题帖 | bitcoind 不响应 RPC（topic 548）· [本项目中该主题帖的首帖](257-re-bitcoind-not-responding-to-rpc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=548.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/128/) |

---

## 译文

如果我没记错，500 是 JSON-RPC 规定的错误响应状态码。回复的正文里仍会带一个 JSON 响应，说明错误的缘由，内容类似 {"result":"","error":"bitcoin address not found","id":"1"} 这样。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

If I recall correctly, 500 is the prescribed status code for JSON-RPC error responses.  There is still a JSON response in the body of the reply telling the explanation of the error, which could be something like {"result":"","error":"bitcoin address not found","id":"1"}.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=548.msg5339#msg5339>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/257/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoind not responding to RPC", BitcoinTalk, July 23, 2010. <https://bitcointalk.org/index.php?topic=548.msg5339#msg5339>
- **引用译文**：中本聪：《回复：bitcoind 不响应 RPC》，BitcoinTalk 论坛，2010 年 7 月 23 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/257-re-bitcoind-not-responding-to-rpc.md>

---

[← 上一帖](256-re-json-rpc-password.md) · [返回帖文索引](README.md) · [下一帖 →](258-faster-initial-block-download-5x-faster.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
