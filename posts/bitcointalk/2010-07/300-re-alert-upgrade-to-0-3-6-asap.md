# 回复：*** 警报 *** 请尽快升级到 0.3.6！

> **原文标题**：Re: *** ALERT *** Upgrade to 0.3.6 ASAP!  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-30 19:53 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=626.msg6711#msg6711> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/300/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/#49> |
| 主题帖 | *** 警报 *** 请升级到 0.3.6（topic 626）· [本项目中该主题帖的首帖](289-alert-upgrade-to-0-3-6.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=626.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/145/) |

---

## 译文

**[引用 knightmb 的发言（July 30, 2010, 07:24:07 PM）](https://bitcointalk.org/index.php?topic=626.msg6702#msg6702)**

> 我只能想象你为了搞出这些构建版吃了多少苦头，因为我正在一台 Ubuntu 9.04 的机器上试着编译这个程序，到目前为止，不管我怎么不停地安装软件包、编译源代码，似乎都凑不齐编译所需的全部依赖，哈哈。

我不明白你怎么会搞得这么痛苦。我就是完全照着 build-unix.txt 里的说明做的。我为 Boost 1.37 做了两处小修正，下次更新 SVN 的时候会一并提交，记录在下面：

依赖

------------

sudo apt-get install build-essential

sudo apt-get install libgtk2.0-dev

sudo apt-get install libssl-dev

sudo apt-get install libdb4.7-dev

sudo apt-get install libdb4.7++-dev

sudo apt-get install libboost-all-dev (or libboost1.37-dev)

wxWidgets

---------

cd /usr/local

tar -xzvf wxWidgets-2.9.0.tar.gz

cd /usr/local/wxWidgets-2.9.0

mkdir buildgtk

cd buildgtk

../configure --with-gtk --enable-debug --disable-shared --enable-monolithic

make

sudo su

make install

ldconfig

在 makefile.unix 里加了一条注释：

\# 如果用的是 boost 1.37，要给 boost 库加上 -mt

LIBS= \

-Wl,-Bstatic \

-l boost\_system \

-l boost\_filesystem \

-l boost\_program\_options \

-l boost\_thread \

-l db\_cxx \

-l crypto \

-Wl,-Bdynamic \

-l gthread-2.0

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: knightmb on July 30, 2010, 07:24:07 PM](https://bitcointalk.org/index.php?topic=626.msg6702#msg6702)**

> I can only imagine the pain you went through to get these builds because I'm trying to build the program on a Ubuntu 9.04 box and so far I can't seem to find all the dependencies to compile no matter how much I keep installing packages and compiling source, LOL.

I can't understand why you're having so much pain.  I just followed the instructions in build-unix.txt.  I made a couple little corrections for Boost 1.37, which I'll put on SVN the next time I update it, noted below:

Dependencies

------------

sudo apt-get install build-essential

sudo apt-get install libgtk2.0-dev

sudo apt-get install libssl-dev

sudo apt-get install libdb4.7-dev

sudo apt-get install libdb4.7++-dev

sudo apt-get install libboost-all-dev (or libboost1.37-dev)

wxWidgets

---------

cd /usr/local

tar -xzvf wxWidgets-2.9.0.tar.gz

cd /usr/local/wxWidgets-2.9.0

mkdir buildgtk

cd buildgtk

../configure --with-gtk --enable-debug --disable-shared --enable-monolithic

make

sudo su

make install

ldconfig

added a comment in makefile.unix:

\# for boost 1.37, add -mt to the boost libraries

LIBS= \

-Wl,-Bstatic \

-l boost\_system \

-l boost\_filesystem \

-l boost\_program\_options \

-l boost\_thread \

-l db\_cxx \

-l crypto \

-Wl,-Bdynamic \

-l gthread-2.0

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=626.msg6711#msg6711>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/300/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: *** ALERT *** Upgrade to 0.3.6 ASAP!", BitcoinTalk, July 30, 2010. <https://bitcointalk.org/index.php?topic=626.msg6711#msg6711>
- **引用译文**：中本聪：《回复：*** 警报 *** 请尽快升级到 0.3.6！》，BitcoinTalk 论坛，2010 年 7 月 30 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/300-re-alert-upgrade-to-0-3-6-asap.md>

---

[← 上一帖](299-re-implement-listtransactions.md) · [返回帖文索引](README.md) · [下一帖 →](301-re-alert-upgrade-to-0-3-6-asap.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
