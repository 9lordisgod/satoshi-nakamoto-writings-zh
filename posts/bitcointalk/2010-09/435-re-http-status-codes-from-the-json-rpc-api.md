# 回复：来自 JSON-RPC API 的 HTTP 状态码

> **原文标题**：Re: HTTP status codes from the JSON-RPC api  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-09-06 21:21 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=969.msg12130#msg12130> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/435/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/210/#3> |
| 主题帖 | 来自 JSON-RPC API 的 HTTP 状态码（topic 969）· [本项目中该主题帖的首帖](435-re-http-status-codes-from-the-json-rpc-api.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=969.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/210/) |

---

## 译文

这已在 SVN rev 147 中实现。

这样更符合标准。虽然 json-rpc 1.0 没有规定错误对象的格式，但确实规定了错误必须是*对象*，而不能是字符串或其他值，所以为了正确性我们不得不做出这个改动。在后来的 json-rpc 规范里，code/message 这两个成员已经成为标准。

如果你的代码会检查错误并期望得到字符串，那就需要改一改了。现在出错时 error 成员是对象，不再是字符串。

SVN rev 147 还包含以下改动：

- 命令行 json-rpc 会把错误码作为退出码返回。unix 上退出码只能是 0-255，所以取 abs(code)%256。

- 另一个帖子里讨论过的 "backupwallet &lt;destination>" 命令。它会先锁定钱包再复制，所以你能确保拿到一份正确的副本。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

This is in SVN rev 147.

This is more standard, and although json-rpc 1.0 didn't specify the format of error objects, it did specify that they would be *objects* not strings or other values, so we needed to change this to be correct.  The code/message members have become standard in later json-rpc specs.

If you have code that checks the error and expects a string, you'll need to change it.  When there is an error, the error member is now an object not a string.

Also in SVN rev 147:

- The command line json-rpc returns the error code as its exit code.  Exit codes can only be 0-255 on unix, so it's abs(code)%256.

- The "backupwallet &lt;destination>" command that was discussed in another thread.  It locks the wallet and copies it, so you can be sure you get a correct copy.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=969.msg12130#msg12130>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/435/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: HTTP status codes from the JSON-RPC api", BitcoinTalk, September 6, 2010. <https://bitcointalk.org/index.php?topic=969.msg12130#msg12130>
- **引用译文**：中本聪：《回复：来自 JSON-RPC API 的 HTTP 状态码》，BitcoinTalk 论坛，2010 年 9 月 6 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-09/435-re-http-status-codes-from-the-json-rpc-api.md>

---

[← 上一帖](434-re-warning-check-your-system-help-me.md) · [返回帖文索引](README.md) · [下一帖 →](436-re-warning-check-your-system-help-me.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
