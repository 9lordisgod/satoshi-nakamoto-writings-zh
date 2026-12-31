# 回复：关于 IRC 引导

> **原文标题**：Re: On IRC bootstrapping  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-03-16 19:48 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=84.msg729#msg729> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/92/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/43/#4> |
| 主题帖 | 关于 IRC 引导（topic 84）· [本项目中该主题帖的首帖](092-re-on-irc-bootstrapping.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=84.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/43/) |

---

## 译文

感谢 soultcer 与 Freenode 的工作人员沟通。很高兴得知按目前的规模没问题，而且现在他们也知道我们是谁了。他们对 TOR 这类项目是支持的，所以希望他们对我们多半也会友好。我们可不想待得太久惹人厌。如果我们变得太大，那么同理，我们也大到不再需要 IRC 了，到那时我们就会撤出。

我们之所以需要 IRC，只是因为没有人的 IP 是固定的。早期有一些稳定的支持者，但他们的 IP 都是地址池分配的，隔几天就变。IRC 本来就只打算作为临时方案。Bitcoin 内置的 addr 系统才是主要方案。

Bitcoin 可以从任何一个 bitcoin 节点获取 IP 列表。从这个意义上说，每个节点都相当于一台目录服务器。

等到固定 IP 的节点多到很有把握在当前版本被淘汰时至少还有一个仍在运行，我们就可以预置一份种子列表。

你觉得我们应该怎么编制这份种子列表？用当前已连接、且已经固定了一段时间的那些 IP 来生成，可以吗？

顺便说一句，如果我们想通过部署单独的目录服务器软件来补充，我可以提议用 IRC 吗？IRC 是一个很好的目录服务器（听说它还有别的用途），而且有成熟的 IRC 服务器实现，任何人都能运行。:-) Bitcoin 的 IRC 客户端实现已经过充分测试。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Thanks soultcer for talking with the Freenode staffer.  Good to know it's OK at the current size, and now they know who we are.  They're supportive of projects like TOR so I hope they would probably be friendly to us.  We don't want to overstay our welcome.  If we get too big, then by the same token, we're big enough that we don't need IRC anymore and we'll get off.

We only needed IRC because nobody had a static IP.  In the early days there were some steady supporters, but they all had pool-allocated IPs that change every few days.  IRC was only intended as a temporary solution.  Bitcoin's built-in addr system is the main solution.

Bitcoin can get the list of IPs from any bitcoin node.  In that sense, every node serves as a directory server.

When there are enough static IP nodes to have a good chance that at least one will still be running by the time the current version goes out of use, we can preprogram a seed list.

How do you think we should compile the seed list?  Would it be OK to create it from the currently connected IPs that have been static for a while?

BTW, if we want to supplement by deploying separate directory server software, may I suggest IRC?  IRC is a good directory server (I've heard it has other uses too), and there are mature IRC server implementations available that anyone can run. :-)  Bitcoin's IRC client implementation is already thoroughly tested.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=84.msg729#msg729>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/92/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: On IRC bootstrapping", BitcoinTalk, March 16, 2010. <https://bitcointalk.org/index.php?topic=84.msg729#msg729>
- **引用译文**：中本聪：《回复：关于 IRC 引导》，BitcoinTalk 论坛，2010 年 3 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-03/092-re-on-irc-bootstrapping.md>

---

[← 上一帖](091-idea-for-file-hosting-and-proxy-services.md) · [返回帖文索引](README.md) · [下一帖 →](093-re-idea-for-file-hosting-service.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
