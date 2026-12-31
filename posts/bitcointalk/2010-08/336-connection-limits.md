# 连接数限制

> **原文标题**：Connection limits  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-09 20:58 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=766.msg8424#msg8424> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/336/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/173/#1> |
| 主题帖 | 连接数限制（topic 766）· [本项目中该主题帖的首帖](336-connection-limits.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=766.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/173/) |

---

## 译文

SVN rev 125：

- 即使已经有 8 个入站连接，也始终建立 8 个出站连接

- 出站连接限制为每个 a.b.?.? 网段一个

- 新增 -maxconnections=# 开关

我添加了（目前尚未写入文档的）-maxconnections=# 开关。除非是因为你的路由器维持不了太多连接而确实需要，否则请不要使用；需要的话试试 -maxconnections=30。

-maxconnections 我还没怎么测试过，有人能帮忙测一下吗？

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

SVN rev 125:

- Always make 8 outbound connections even if have 8 inbound

- Limit outbound connections to one per a.b.?.? range

- Switch -maxconnections=#

I added the (currently undocumented) switch -maxconnections=#.  You shouldn't use it unless you need to because your router can't maintain a lot of connections, then try -maxconnections=30.

I haven't really tested -maxconnections much, could someone test it?

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=766.msg8424#msg8424>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/336/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Connection limits", BitcoinTalk, August 9, 2010. <https://bitcointalk.org/index.php?topic=766.msg8424#msg8424>
- **引用译文**：中本聪：《连接数限制》，BitcoinTalk 论坛，2010 年 8 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/336-connection-limits.md>

---

[← 上一帖](335-re-version-0-3-8-1-update-for-linux-64-bit.md) · [返回帖文索引](README.md) · [下一帖 →](337-re-bitcoin-minting-is-thermodynamically-perverse.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
