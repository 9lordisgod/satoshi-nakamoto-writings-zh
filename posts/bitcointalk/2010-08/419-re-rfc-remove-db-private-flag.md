# 回复：RFC：移除 DB_PRIVATE 标志

> **原文标题**：Re: RFC: remove DB_PRIVATE flag  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-26 00:33 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=920.msg11224#msg11224> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/419/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/202/#2> |
| 主题帖 | RFC：移除 DB_PRIVATE 标志（topic 920）· [本项目中该主题帖的首帖](419-re-rfc-remove-db-private-flag.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=920.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/202/) |

---

## 译文

能否提供更多细节，说说移除 DB\_PRIVATE 会带来什么？

我不记得当初用 DB\_PRIVATE 是有什么特别的理由，还是只是从某段示例代码里照抄了这些标志。移除 DB\_PRIVATE 之后，其他进程同时打开数据库是否就安全了？这可能算个改进，取决于副作用是什么。它会不会因为必须立即写出每一处改动、或者要做其他协调工作而明显降低性能？那样的话会不会多出一些锁定或协调用的文件？还有什么其他变化？你可以测试一下：分别对带 DB\_PRIVATE 和不带 DB\_PRIVATE 的首次区块下载计时，最好用 -connect 连接到本地的一台机器，这样网络就不会成为变量。

显然，DB\_PRIVATE 并没有做到你希望它做的事——阻止其他进程打开数据库。它照样放行，只是一旦真有进程打开，就会把事情搞砸。另一个办法（如果可行的话）是让它锁定数据库文件，让其他进程无法访问。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

Can you provide more details about what removing DB\_PRIVATE does?

I can't remember if I had a specific reason for DB\_PRIVATE, or if I just copied the flags from some example code.  Does removing DB\_PRIVATE make it safe for other processes to open the database simultaneously?  That may be an improvement, depending what the side effects are.  Does it substantially reduce performance by making it have to write out every change immediately or do other coordination?  Are there additional locking or coordination files then?  What else changes?  You could test by timing an initial block download with and without DB\_PRIVATE, preferably -connect-ing to a local machine so network isn't a factor.

Apparently, DB\_PRIVATE doesn't do what you would hope it would do, which is prevent other processes from being able to open the database.  It still lets them, it just screws up if they do.  Another option, if there's a way, would be to make it lock the database files so they can't be accessed by other processes.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=920.msg11224#msg11224>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/419/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: RFC: remove DB_PRIVATE flag", BitcoinTalk, August 26, 2010. <https://bitcointalk.org/index.php?topic=920.msg11224#msg11224>
- **引用译文**：中本聪：《回复：RFC：移除 DB_PRIVATE 标志》，BitcoinTalk 论坛，2010 年 8 月 26 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/419-re-rfc-remove-db-private-flag.md>

---

[← 上一帖](418-re-development-of-alert-system.md) · [返回帖文索引](README.md) · [下一帖 →](420-re-need-a-post-writing-up-some-things-users.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
