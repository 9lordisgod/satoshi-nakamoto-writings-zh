# 回复：JSON-RPC 密码

> **原文标题**：Re: JSON-RPC password  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-21 16:07 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=461.msg4758#msg4758> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/252/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/#18> |
| 主题帖 | JSON-RPC 密码（topic 461）· [本项目中该主题帖的首帖](242-json-rpc-password.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=461.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/) |

---

## 译文

**[引用 gavinandresen 的发言（July 21, 2010, 12:11:10 PM）](https://bitcointalk.org/index.php?topic=461.msg4709#msg4709)**

> 我刚在自己的 debian 系统的 /etc 目录下快速统计了 20 个 .conf 文件，发现：
>
> 1 个文件使用“key value”
>
> 5 个使用“key=value”

谢谢你做的这个统计！

我觉得“key value”有点不自然。键和值之间应该有一个更明确的、能表示赋值含义的分隔符。用空格的人可能只是偷懒，直接用了自己语言的 split 函数。

key=一句中间带空格的完整句子。  # 这样看起来更清楚

key 一句中间带空格的完整句子。  # 比这样清楚

那好，我们就用自己解析的 mapConfig，语法：

\# 注释

key=value

扩展名用 .conf。那文件名呢？是 ~/.bitcoin/settings.conf 还是 ~/.bitcoin/bitcoin.conf，还是别的什么？

我觉得最好把键和值首尾的空白都去掉。

\# 喜欢列对齐的用户

k            = value

key         = value

longerkey =   这句话就是这句话    # “这句话就是这句话”

key = value   # 我猜这样也可以

nextkey = value

right = justified

正常语法应该是“key=value”，但偶尔有人写成“key = value”，也不能怪人家。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: gavinandresen on July 21, 2010, 12:11:10 PM](https://bitcointalk.org/index.php?topic=461.msg4709#msg4709)**

> I just did a quick survey of 20 .conf files in /etc on my debian system, and found:
>
> 1 file used "key value"
>
> 5 used "key=value"

Thanks for that survey!

I find "key value" a little unnatural.  There ought to be a more definite separator between key and value that suggests assignment.  The space people may just be getting lazy using their language's split function.

key=some full sentence with spaces in it.  # seems more clear

key some full sentence with spaces in it.  # than this

Allright then, lets go with self-parsed mapConfig, syntax:

\# comment

key=value

file extension .conf.  What's the filename, is it ~/.bitcoin/settings.conf or ~/.bitcoin/bitcoin.conf or what?

I think we better strip whitespace at the beginning and end of the key and the value.

\# user who likes column formatted

k            = value

key         = value

longerkey =   this sentence would be this    # "this sentence would be this"

key = value   # guess this is ok too

nextkey = value

right = justified

The normal syntax should be "key=value", but you can't blame people for the occasional "key = value".

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=461.msg4758#msg4758>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/252/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC password", BitcoinTalk, July 21, 2010. <https://bitcointalk.org/index.php?topic=461.msg4758#msg4758>
- **引用译文**：中本聪：《回复：JSON-RPC 密码》，BitcoinTalk 论坛，2010 年 7 月 21 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/252-re-json-rpc-password.md>

---

[← 上一帖](251-re-json-rpc-password.md) · [返回帖文索引](README.md) · [下一帖 →](253-re-json-rpc-password.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
