# 回复：功能请求：限制连接数

> **原文标题**：Re: Feature Request: Limiting Connections  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-02 22:20 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=223.msg1929#msg1929> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/165/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/78/#7> |
| 主题帖 | 功能请求：限制连接数（topic 223）· [本项目中该主题帖的首帖](161-re-feature-request-limiting-connections.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=223.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/78/) |

---

## 译文

我在 RC4 里把出站连接数上限从 15 降到了 8。

就冗余而言，15 远远超出所需。8 的冗余仍然绰绰有余。

随着节点陆续升级到这个版本，接受入站连接的节点所获得的连接数将减少一半。

如果有人想要超过 8 个连接，可以在自己的防火墙上打开 8333 端口。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I reduced max outbound connections from 15 to 8 in RC4.

15 was way more than we needed for redundancy.  8 is still plenty of redundancy.

As the nodes upgrade to this version, this will cut in half the number of connections that inbound accepting nodes get.

If anyone wants more than 8 connections, they can open port 8333 on their firewall.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=223.msg1929#msg1929>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/165/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Feature Request: Limiting Connections", BitcoinTalk, July 2, 2010. <https://bitcointalk.org/index.php?topic=223.msg1929#msg1929>
- **引用译文**：中本聪：《回复：功能请求：限制连接数》，BitcoinTalk 论坛，2010 年 7 月 2 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/165-re-feature-request-limiting-connections.md>

---

[← 上一帖](164-re-beta.md) · [返回帖文索引](README.md) · [下一帖 →](166-re-0-3-almost-ready-please-test-the-mac-version.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
