# 回复：警报系统的开发

> **原文标题**：Re: Development of alert system  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-25 17:59 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=898.msg11158#msg11158> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/417/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/201/#37> |
| 主题帖 | 警报系统的开发（topic 898）· [本项目中该主题帖的首帖](409-development-of-alert-system.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=898.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/201/) |

---

## 译文

**[引用 nelisky 的发言（August 25, 2010, 01:28:32 AM）](https://bitcointalk.org/index.php?topic=898.msg11092#msg11092)**

> 那么 bitcoind 的管理员会收到什么样的警告？有没有什么东西可以从 debug.log 里 grep？还是说 rpc 调用会抛出某种特定的错误？有没有办法在本地强制触发这种情况，好对服务做单元测试？

getinfo 有一个新字段，会显示警报消息以及任何原本会显示在状态栏上的错误。

rpc 方法会返回一个 json-rpc 错误，错误描述以 "Safe mode: " 开头，后面是警报指定的附加文本。

我为你加了 "-testsafemode" 开关。SVN rev 145。

这些东西非常新，可能还会有变动。

**[引用 mizerydearia 的发言（August 25, 2010, 12:11:50 AM）](https://bitcointalk.org/index.php?topic=898.msg11079#msg11079)**

> 我刚发现了 [http://www.bitcoin.org/wiki/doku.php?id=man_page](http://www.bitcoin.org/wiki/doku.php?id=man_page)，上面没有任何关于 -disablesafemode 的说明。也许应该加上！其他开关，比如 -4way，也该一并加上。

很多开关是有意不写进文档的，比如功能还在建设中、名字还没定下来，或者只是不打算随版本发布的测试代码。

-4way 最终应该会被自动检测所取代。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: nelisky on August 25, 2010, 01:28:32 AM](https://bitcointalk.org/index.php?topic=898.msg11092#msg11092)**

> So what kind of warning do admins get from bitcoind? Is there something we can grep from debug.log? Or will rpc calls raise some specific error? Is there a way to locally force this to happen, for unittesting services?

getinfo has a new field that shows any alert messages or other errors that would be displayed on the status bar.

The rpc methods return a json-rpc error with the error description "Safe mode: " followed by additional text specified by the alert.

I added the switch "-testsafemode" for you.  SVN rev 145.

This stuff is very new and may still be subject to change.

**[Quote from: mizerydearia on August 25, 2010, 12:11:50 AM](https://bitcointalk.org/index.php?topic=898.msg11079#msg11079)**

> I just discovered [http://www.bitcoin.org/wiki/doku.php?id=man_page](http://www.bitcoin.org/wiki/doku.php?id=man_page) and don't see any reference to -disablesafemode.  Perhaps it should be added!  Also others liek -4way should be added as well.

Many switches are intentionally undocumented, like if their functionality is still under construction or I haven't settled on their name yet, or just test code not intended for release.

-4way should eventually be replaced by an auto-detect.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=898.msg11158#msg11158>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/417/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Development of alert system", BitcoinTalk, August 25, 2010. <https://bitcointalk.org/index.php?topic=898.msg11158#msg11158>
- **引用译文**：中本聪：《回复：警报系统的开发》，BitcoinTalk 论坛，2010 年 8 月 25 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/417-re-development-of-alert-system.md>

---

[← 上一帖](416-re-development-of-alert-system.md) · [返回帖文索引](README.md) · [下一帖 →](418-re-development-of-alert-system.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
