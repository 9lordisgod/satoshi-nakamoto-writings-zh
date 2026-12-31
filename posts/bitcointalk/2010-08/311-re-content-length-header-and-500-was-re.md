# 回复：Content-Length 头与 500（原主题：回复：认证、JSON RPC 与 Python）

> **原文标题**：Re: Content-Length header and 500 (was Re: Authentication, JSON RPC and Python)  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-03 21:26 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=689.msg7335#msg7335> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/311/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/161/#11> |
| 主题帖 | Content-Length 头与 500（原主题：回复：认证、JSON RPC 与 Python）（topic 689）· [本项目中该主题帖的首帖](311-re-content-length-header-and-500-was-re.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=689.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/161/) |

---

## 译文

**[引用 gavinandresen 的发言（August 03, 2010, 06:56:44 PM）](https://bitcointalk.org/index.php?topic=689.msg7299#msg7299)**

> **[引用 jgarzik 的发言（August 03, 2010, 06:09:08 PM）](https://bitcointalk.org/index.php?topic=689.msg7288#msg7288)**
>
> > bitcoin 需要 Content-Length 头，但有几个 JSON-RPC 库并不提供它。当 Content-Length 头缺失时，bitcoin 会返回 500 Internal Server Error。
>
> 你能不能更具体地说说，到底是哪些 JSON 库不提供 Content-Length？把这一点记录下来会很有用。

我想我们应该试着支持没有 Content-Length 参数的情况。不过我不想把流整个拆掉换掉，哪怕那样得一个字符一个字符地读。

补充：也就是说，前提是真的存在不支持 Content-Length 的库。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: gavinandresen on August 03, 2010, 06:56:44 PM](https://bitcointalk.org/index.php?topic=689.msg7299#msg7299)**

> **[Quote from: jgarzik on August 03, 2010, 06:09:08 PM](https://bitcointalk.org/index.php?topic=689.msg7288#msg7288)**
>
> > bitcoin requires the Content-Length header, but several JSON-RPC libraries do not provide it.  When the Content-Length header is absent, bitcoin returns 500 Internal Server Error.
>
> Can you be more specific about which JSON libraries don't provide Content-Length ?  It'd be nice to document that.

I guess we should try to support the case where there's no Content-Length parameter.  I don't want to rip and replace streams though, even if it has to read one character at a time.

Edit: That is, assuming there actually are any libraries that don't support Content-Length.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=689.msg7335#msg7335>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/311/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Content-Length header and 500 (was Re: Authentication, JSON RPC and Python)", BitcoinTalk, August 3, 2010. <https://bitcointalk.org/index.php?topic=689.msg7335#msg7335>
- **引用译文**：中本聪：《回复：Content-Length 头与 500（原主题：回复：认证、JSON RPC 与 Python）》，BitcoinTalk 论坛，2010 年 8 月 3 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/311-re-content-length-header-and-500-was-re.md>

---

[← 上一帖](310-re-bitcoind-x86-binary-for-centos.md) · [返回帖文索引](README.md) · [下一帖 →](312-re-what-happens-when-network-is-split-for.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
