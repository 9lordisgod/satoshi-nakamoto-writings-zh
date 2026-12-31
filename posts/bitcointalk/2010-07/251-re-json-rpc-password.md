# 回复：JSON-RPC 密码

> **原文标题**：Re: JSON-RPC password  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-07-21 05:51 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=461.msg4646#msg4646> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/251/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/#14> |
| 主题帖 | JSON-RPC 密码（topic 461）· [本项目中该主题帖的首帖](242-json-rpc-password.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=461.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/123/) |

---

## 译文

我之前在研究配置文件格式，这里做一个对比。

YAML 太庞大了。我不确定有没有轻量级、又容易构建的库可以集成进我们的项目。似乎有点杀鸡用牛刀。

JSON 很诱人，我也倾向于喜欢它，但有两个主要的症结：

1）不支持注释！一个配置文件要是不能通过注释掉某一行来禁用它，那还叫配置文件吗？

2）所有字符串都得加“引号”，连键也不例外，行尾还要记得写逗号，这对用户不够友好。

{

"key" : "value",

}

我想我们可以很容易地对 JSON 做预处理：每次读入一行配置文件，遇到 # 字符就截断（要不要也支持 "//"？），再把各行拼成一个字符串传给 JSON，这样就能写成：

\# 注释

"key" : "value",   # 还是得记得写逗号

"key2" : "value",   // 这样注释，或者两种都用

Boost 里有 boost::program\_options。

我们也可以自己读入各行，放进一个 map&lt;string, string> mapConfig 里。

while (!eof)

读入一行

如果发现 '#'，就截断该行

在第一个 ':' 处拆分行 -> key, value

mapConfig.insert(key, value)

如果我们采用这种语法：

\# 注释

key : value

……并且不允许键前面有空白缩进，我猜这就算得上 YAML 的一个子集，哪天需要更复杂的功能，随时可以切换到 YAML。

如果采用自己解析的方案，也不意味着没法在需要时对特定参数值使用 JSON。某个选项如果需要列表或更结构化的数据，随时可以把它的值按 json 来解析：

key : ["item1", "item2", "item3"]

不过那样就得全部写在一行上。

我想我更倾向于自己解析的 mapConfig：

\# 注释

key : value

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

I was researching config file formats, here's a comparison.

YAML is massive.  I'm not sure there's a lightweight easy to build library we can integrate into our project.  Seems overkill.

JSON is tempting and I'm inclined to like it, but two main sticking points:

1) No comments!  How can you have a config file where you can't comment out a line to disable it?

2) Not very user friendly to have to "quote" all the strings, including the keys, and also have to remember the comma at the end of lines.

{

"key" : "value",

}

I suppose we could easily preprocess JSON reading the config file one line at a time, truncate the lines at any # character (and/or "//"?), concatenate them into a string and pass it to JSON, so you could go:

\# comment

"key" : "value",   # still have to remember the comma

"key2" : "value",   // comment like this or both

Boost has boost::program\_options.

We could read lines ourselves and feed them into a map&lt;string, string> mapConfig.

while (!eof)

read line

if '#' found, truncate line

split line at first ':' -> key, value

mapConfig.insert(key, value)

If we use the syntax:

\# comment

key : value

...and don't allow whitespace indenting before the keys, I guess we would be a subset of YAML and could switch to YAML someday if we need more complexity.

If we go with self parsed, that doesn't mean we can't use JSON on particular parameter values as needed.  If an option needs a list or more structured data, it could always parse its value as json:

key : ["item1", "item2", "item3"]

Although it has to be all on one line then.

I guess I'm leaning towards self parsed mapConfig:

\# comment

key : value

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=461.msg4646#msg4646>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/251/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: JSON-RPC password", BitcoinTalk, July 21, 2010. <https://bitcointalk.org/index.php?topic=461.msg4646#msg4646>
- **引用译文**：中本聪：《回复：JSON-RPC 密码》，BitcoinTalk 论坛，2010 年 7 月 21 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-07/251-re-json-rpc-password.md>

---

[← 上一帖](250-re-json-rpc-password.md) · [返回帖文索引](README.md) · [下一帖 →](252-re-json-rpc-password.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
