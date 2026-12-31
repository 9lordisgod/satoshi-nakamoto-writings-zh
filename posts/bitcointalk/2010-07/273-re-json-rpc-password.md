# 回复：JSON-RPC 密码

> **原文标题**：Re: JSON-RPC password  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-25 21:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=461.msg5767#msg5767> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/273/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/#43> |
| 主题帖 | JSON-RPC 密码（topic 461）· [本项目中该主题帖的首帖](242-json-rpc-password.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=461.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/) |

---

## 译文

**[引用 lachesis 的发言（July 25, 2010, 07:52:35 PM）](https://bitcointalk.org/index.php?topic=461.msg5738#msg5738)**

> 我发现了一个疑似 bug：当用户名加密码的组合足够长时，bitcoind 的 base64 编码器生成的授权头会变成这样：
>
> `代码：`
> ```
> ...
> Authorization: Basic YWJiYWJiYWFiYmE6aGVsbG93b3JsZGhlbGxvd29ybGRoZWxsb3dvcmxkaGVsbG93
> b3JsZGhlbGxvd29ybGRoZWxsb3dvcmxk
> ```
>
> 它每 64 个字符就插入一个换行符，这显然会破坏 Authorization 头，所以像 "bitcoin getinfo" 这样的命令会失败。对行为规范的客户端，服务器仍然工作正常。
>
> 解决办法是在 Base64Encode 函数的末尾，把 result 里的换行符（可能还有 '\r'）去掉：
>
> `代码：`
> ```
> result.erase(std::remove(result.begin(), result.end(), '\n'), result.end());
> result.erase(std::remove(result.begin(), result.end(), '\r'), result.end());
> ```

给你 +1，你的密码居然长到能发现这个 bug。

已上传到 SVN，rev 110。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: lachesis on July 25, 2010, 07:52:35 PM](https://bitcointalk.org/index.php?topic=461.msg5738#msg5738)**

> I found what appears to be a bug: with a long enough username and password combination, the base64 encoder in bitcoind produces authorization headers that look like this:
>
> `Code:`
> ```
> ...
> Authorization: Basic YWJiYWJiYWFiYmE6aGVsbG93b3JsZGhlbGxvd29ybGRoZWxsb3dvcmxkaGVsbG93
> b3JsZGhlbGxvd29ybGRoZWxsb3dvcmxk
> ```
>
> It inserts a newline every 64 characters, which obviously breaks the Authorization header, so commands like "bitcoin getinfo" fail. The server still works fine with properly behaving clients.
>
> This can be solved by removing the newlines (and maybe '\r's) from result at the end of the Base64Encode function:
>
> `Code:`
> ```
> result.erase(std::remove(result.begin(), result.end(), '\n'), result.end());
> result.erase(std::remove(result.begin(), result.end(), '\r'), result.end());
> ```

+1 to you for having such a long password that you found this bug.

Uploaded to SVN as rev 110.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=461.msg5767#msg5767>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/273/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC password", BitcoinTalk, July 25, 2010. <https://bitcointalk.org/index.php?topic=461.msg5767#msg5767>
- **引用译文**：中本聪：《回复：JSON-RPC 密码》，BitcoinTalk 论坛，2010 年 7 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/273-re-json-rpc-password.md>

---

[← 上一帖](272-re-stealing-coins.md) · [返回帖文索引](README.md) · [下一帖 →](274-re-json-rpc-password.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
