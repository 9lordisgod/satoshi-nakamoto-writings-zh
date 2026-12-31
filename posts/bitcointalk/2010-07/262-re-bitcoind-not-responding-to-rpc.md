# 回复：bitcoind 不响应 RPC

> **原文标题**：Re: bitcoind not responding to RPC  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-24 01:15 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=548.msg5419#msg5419> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/262/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/128/#8> |
| 主题帖 | bitcoind 不响应 RPC（topic 548）· [本项目中该主题帖的首帖](257-re-bitcoind-not-responding-to-rpc.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=548.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/128/) |

---

## 译文

有人能确认一下吗：如果回复是错误回复，基于 HTTP 的 JSON-RPC 是不是就应该使用状态码 500？我记不清这是从哪儿看来的，也可能是错的。看起来 200 更合理，除非是 HTTP 请求本身的机制出了问题。（也可能规范说的就是这个，而我忘了，把 500 扩大用到了所有错误响应上）

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Can anyone confirm if JSON-RPC over HTTP is supposed to use status 500 if the reply is an error reply?  I can't remember where I picked that up, maybe it's wrong.  It seems like 200 would make more sense unless there's something wrong with the mechanics of the HTTP request itself.  (and maybe that's what it said and I forgot and spread 500 to all error responses)

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=548.msg5419#msg5419>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/262/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: bitcoind not responding to RPC", BitcoinTalk, July 24, 2010. <https://bitcointalk.org/index.php?topic=548.msg5419#msg5419>
- **引用译文**：中本聪：《回复：bitcoind 不响应 RPC》，BitcoinTalk 论坛，2010 年 7 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/262-re-bitcoind-not-responding-to-rpc.md>

---

[← 上一帖](261-re-json-rpc-multiple-invocations.md) · [返回帖文索引](README.md) · [下一帖 →](263-re-warning-don-t-use-server-or-bitcoind-on-a.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
