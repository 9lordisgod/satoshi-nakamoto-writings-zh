# 回复：文件托管与代理服务的点子

> **原文标题**：Re: Idea for file hosting and proxy services  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-03-24 18:02 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=83.msg810#msg810> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/97/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/42/#7> |
| 主题帖 | 文件托管与代理服务的点子（topic 83）· [本项目中该主题帖的首帖](091-idea-for-file-hosting-and-proxy-services.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=83.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/42/) |

---

## 译文

Mihalism Multi Host 是一个很受欢迎的开源 PHP 文件托管服务器。

它主要面向图片托管，但我认为，只要提高文件大小上限、放宽允许的文件扩展名，它同样可以轻松用作通用的文件上传托管。作为免费服务，他们需要这些限制才能维持合理运转；但如果给它加上 Bitcoin 支付机制，这些限制就可以放宽了。

它没有一大堆需要剔除的客户端脚本或防外嵌之类的垃圾。它生成的是能正常工作的标准链接。

这些免费托管网站总是不断洗牌。小网站可以提供免费图片托管，但一旦开始走红，就会被来蹭免费带宽的白嫖党淹没。任何出了名的网站，都不得不在催人付费这件事上变得越来越咄咄逼人，以覆盖带宽成本。这正是这类服务的完美例子：所需的价位恰好落在一片无人区——当作免费品又略贵了一点，而对大多数用户来说又太便宜，犯不着为它走一趟传统支付流程。它就卡在 0 和 19.95 之间的空档里。他们能做的极限，就是设法让 1000 个用户里大概有 1 个付 9.95，但这就意味着 999/1000 的用户被当成了白嫖客。它也没法真正靠广告支撑，因为图片是嵌在别的网站里、不经过托管网站就被下载走的。

一个运行这套软件的网站示例：

[http://www.imagez.ws/](http://www.imagez.ws/)

论坛：

[http://www.mihalism.net/](http://www.mihalism.net/)

下载：

[http://code.google.com/p/mihalismmh/](http://code.google.com/p/mihalismmh/)

你觉得怎么样？如果我给这套软件做一个 Bitcoin 支付集成，会有人有兴趣架起来运行吗？它可能是第一个可以用比特币购买的全自动服务。相比那些免费服务，它的优势在于提供大文件的通用文件上传托管，而不用让下载的用户跑到上传网站去层层闯关。它会直接给出一个指向文件的普通链接。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Mihalism Multi Host is a popular open source PHP file hosting server.

It's geared toward image hosting, but I think by increasing the file size limit and liberalising the allowed file extensions, it could just as easily be used for general file upload hosting.  They need the limits to keep it reasonable as a free service, but if we bolt on a Bitcoin payment mechanism, the limits could be relaxed.

It doesn't have a bunch of client side scripting or anti-embedding junk to rip out.  It generates standard links that work normally.

There's a turnover churn in these free hosting sites.  Small sites can give free image hosting, but once one starts getting popular, it gets too swamped with moochers using them for free bandwidth.  Any site that gets well known has to become more aggressively pay-naggy to cover bandwidth costs.  It's a perfect example of a service where the needed price point is in the no-man's-land between just a little too expensive to be free, but too cheap for most users to take the trouble of a conventional payment.  It's in the gap between 0 and 19.95.  The best they can do is try to maybe get 1 out of 1000 users to pay 9.95, but that has 999/1000 users treated like freeloaders.  It can't really be advertising supported because the images are embedded in other sites and downloaded without going to the hosting site.

An example of a site running the software:

[http://www.imagez.ws/](http://www.imagez.ws/)

Forum:

[http://www.mihalism.net/](http://www.mihalism.net/)

Download:

[http://code.google.com/p/mihalismmh/](http://code.google.com/p/mihalismmh/)

What do you think?  If I made a Bitcoin payment integration for this, would anyone be interested in running it?  It might be the first fully automated service available to buy with Bitcoins.  The advantage it could offer over the free services is general file upload hosting of large files without making downloading users go to the upload site and jump through hoops.  It would give a normal link directly to the file.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=83.msg810#msg810>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/97/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Idea for file hosting and proxy services", BitcoinTalk, March 24, 2010. <https://bitcointalk.org/index.php?topic=83.msg810#msg810>
- **引用译文**：中本聪：《回复：文件托管与代理服务的点子》，BitcoinTalk 论坛，2010 年 3 月 24 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-03/097-re-idea-for-file-hosting-and-proxy-services.md>

---

[← 上一帖](096-re-idea-for-file-hosting-and-proxy-services.md) · [返回帖文索引](README.md) · （已是最后一帖）

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
