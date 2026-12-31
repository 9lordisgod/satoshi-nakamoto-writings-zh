# 回复：几点建议

> **原文标题**：Re: A few suggestions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-12-10 19:31 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=12.msg45#msg45> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/16/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/#5> |
| 主题帖 | 几点建议（topic 12）· [本项目中该主题帖的首帖](015-re-a-few-suggestions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=12.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/) |

---

## 译文

**[引用 madhatter2 的发言（December 10, 2009, 02:00:17 PM）](https://bitcointalk.org/index.php?topic=12.msg44#msg44)**

> 前端也可以跑在 CPU 算力（CPU power）非常低的客户端上，比如手机。

对移动设备来说这是个好思路。用 PHP（用什么语言都行）调用的编程式 API 来呈现 Web UI，就能一并覆盖远程管理、移动设备，以及其他任何无法用固定 IP 全时在线的客户端。它就像 webmail 一样。新用户如果只需要在网站上注册一个账户、而不用安装软件，会更容易上手。

**引用**

> 这个应用可以在下载之前就预先植入种子节点。预先植入种子还能解决 TOR+IRC 的问题。我知道会有人想通过 I2P+TOR 来运行这个系统。

是啊，等固定节点多到足以预先编好一份种子节点列表，我们就可以逐步淘汰 IRC。一旦完成了种子引导，你就不再需要 IRC 了。

**引用**

> 另外你还可以预先植入区块，这样初次运行时就不必下载它们了。（用较慢的 ADSL 下载 28,000 个区块就要花上老半天，真不敢想象等到有几百万个区块时得多久——一辈子吧。）

0.1.5 有些问题，初始区块下载有时会陷入停滞。0.2 已经加了代码来确保它顺利进行。我想应该用不了一个小时。我得抓紧把 0.2 发布出去。

区块是线性增长的，要过几十年才会达到几百万个。理论上，区块下载时间应该会在 8 个月后见顶——到那时，摩尔定律带来的增长将快过区块链的增长。

**引用**

> 能给我 CVS 权限之类的吗？（如果不行，我可以给你发补丁吗？）我想出一份力。

sourceforge 上用的是 SVN。把你的 sourceforge 账号用 PM 或电子邮件发给我，我会给你开通权限。

**引用**

> 我主要是个 Linux/BSD 玩家，想在那些领域出一份力。

那太好了，因为那正是我专长不足的地方。比如说，在 Linux 上怎样实现“开机启动 Bitcoin”这个功能才最好，我还没研究过。在 Windows 上，该选项会在 Startup（启动）文件夹里添加 / 移除一个图标。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: madhatter2 on December 10, 2009, 02:00:17 PM](https://bitcointalk.org/index.php?topic=12.msg44#msg44)**

> Front ends can also be ran on clients with very low cpu power such as mobile phones.

That's a good approach for mobile.  Programmatic API used by PHP (any language) to present a web UI covers remote admin, mobile and any other client that can't be online all the time with a static IP.  It would be like webmail.  It would be easier for new users to get started if they only need to create an account on a website, not install software.

**Quote**

> The app could be pre-seeded before downloading. Pre-seeding would also cure the TOR+IRC problem. I know that people will want to run this system over I2P+TOR.

Yeah, we can phase out IRC when there are enough static nodes to preprogram a seed list.  Once you get seeded, you don't need IRC.

**Quote**

> Also you could pre-seed the blocks so they won't have to be downloaded upon initial run. (Downloading 28,000 blocks on a slower ADSL takes forever I couldn't imagine how long it would take when there are millions of blocks -- a lifetime).

There were some issues in 0.1.5 where the initial block download could get bogged down.  0.2 has code to make sure it goes smoothly.  It ought to take less than an hour, I think.  I need to hurry up and get 0.2 out the door.

The blocks increase linearly, it'll be decades before it's millions.  In theory, the block download time should top out 8 months from now when Moore's Law will be growing faster than the block chain.

**Quote**

> Can you give me CVS access or something? (If not, can I send you patches?) I'd like to help out.

It's SVN on sourceforge.  PM or e-mail me your sourceforge account and I'll give you access.

**Quote**

> I am mostly a Linux/BSD guy and I would like to lend my expertise in those areas.

That's great because that's where I have less expertise.  For instance, I haven't researched the best way to do the "Start Bitcoin on system startup" feature on Linux.  On Windows, the option adds/removes an icon in the Startup folder.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=12.msg45#msg45>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/16/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A few suggestions", BitcoinTalk, December 10, 2009. <https://bitcointalk.org/index.php?topic=12.msg45#msg45>
- **引用译文**：中本聪：《回复：几点建议》，BitcoinTalk 论坛，2009 年 12 月 10 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-12/016-re-a-few-suggestions.md>

---

[← 上一帖](015-re-a-few-suggestions.md) · [返回帖文索引](README.md) · [下一帖 →](017-re-questions-about-bitcoin.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
