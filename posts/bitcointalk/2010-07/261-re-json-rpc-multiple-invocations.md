# 回复：JSON-RPC 多次调用

> **原文标题**：Re: JSON-RPC Multiple Invocations  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-24 00:59 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=528.msg5416#msg5416> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/261/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/126/#3> |
| 主题帖 | JSON-RPC 多次调用（topic 528）· [本项目中该主题帖的首帖](261-re-json-rpc-multiple-invocations.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=528.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/126/) |

---

## 译文

它把头部重复输出了一遍，这显然是个 bug。

我当时是想遵循 1.0 规范：[http://json-rpc.org/wiki/specification](http://json-rpc.org/wiki/specification)   规范要求支持多次调用（multiple invocation）。

我想他们的意思是这样，但我不确定：

提交：

{"method": "postMessage", "params": ["Hello all!"], "id": 99}

{"method": "postMessage", "params": ["I have a question:"], "id": 101}

回复：

{"result": 1, "error": null, "id": 99}

{"result": 1, "error": null, "id": 101}

我记不清是在哪里看到过“错误回复应返回 HTTP 状态码 500”这个说法。如果响应里包含多个响应、其中有一个是错误，我不知道是不是该把整个响应的状态码都设成 500，我猜是吧。也许应该一律返回 200。我记得有人的意思好像是 500 可能正在引发问题。

这个问题大概会在 0.3.3 之后修复。在那之前，请只用单次调用。不知道有没有哪个 JSON-RPC 库真的支持多次调用，估计没有。

在动手修复之前，最好先弄清楚多次调用到底应该怎么工作（如果真有这功能的话），以及错误响应返回 HTTP 状态码 500 是否正确。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Obviously it's a bug that it repeats the header.

I was trying to follow the 1.0 spec: [http://json-rpc.org/wiki/specification](http://json-rpc.org/wiki/specification)   It called for multiple invocation.

I think they mean it's like this, but I'm not sure:

Post:

{"method": "postMessage", "params": ["Hello all!"], "id": 99}

{"method": "postMessage", "params": ["I have a question:"], "id": 101}

Reply:

{"result": 1, "error": null, "id": 99}

{"result": 1, "error": null, "id": 101}

I can't remember where I think I saw that it's supposed to send back HTTP status 500 for an error reply.  If it contains multiple responses and one is an error, I wonder if that makes the status 500 for the whole thing, I guess so.  Maybe it should always return 200.  I think someone sounded like the 500 might be causing a problem.

This probably gets fixed after 0.3.3.  Until then, just use single invocation.  I wonder if any JSON-RPC package even supports multiple invocation, probably not.

It would be nice if we could pin down better how multiple-invocation is supposed to work, if at all, before trying to fix it, and whether returning HTTP status 500 for error response is right.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=528.msg5416#msg5416>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/261/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC Multiple Invocations", BitcoinTalk, July 24, 2010. <https://bitcointalk.org/index.php?topic=528.msg5416#msg5416>
- **引用译文**：中本聪：《回复：JSON-RPC 多次调用》，BitcoinTalk 论坛，2010 年 7 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/261-re-json-rpc-multiple-invocations.md>

---

[← 上一帖](260-re-json-rpc-password.md) · [返回帖文索引](README.md) · [下一帖 →](262-re-bitcoind-not-responding-to-rpc.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
