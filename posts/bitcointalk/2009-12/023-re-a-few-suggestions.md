# 回复：几点建议

> **原文标题**：Re: A few suggestions  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2009-12-14 17:15 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=12.msg67#msg67> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/23/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/#21> |
| 主题帖 | 几点建议（topic 12）· [本项目中该主题帖的首帖](015-re-a-few-suggestions.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=12.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/8/) |

---

## 译文

**[引用 madhatter2 的发言（December 14, 2009, 03:01:39 PM）](https://bitcointalk.org/index.php?topic=12.msg66#msg66)**

> 有人能在这里指点一下吗？
>
> g++ -c -O0 -Wno-invalid-offsetof -Wformat -g -D**_\_WXMAC\__** -DNOPCH -DBUILD\_MACOSX -I"/usr/include" -I"/usr/local/include/wx-2.8" -I"/usr/local/include" -I"/usr/local/boost\_1\_41\_0" -I"/sw/include/db4" -I"/usr/local/ssl/include" -I"/usr/local/lib/wx/include/mac-ansi-release-2.8" -o headers.h.gch headers.h
>
> ...
>
> ui.h:430: error: no matching function for call to 'wxTextCtrl::SetValue(const **std::basic\_string**&lt;char, std::char\_traits&lt;char>, std::allocator&lt;char> >&)'
>
> /usr/local/include/wx-2.8/wx/textctrl.h:303: note: candidates are: virtual void wxTextCtrlBase::SetValue(**const wxString&**)

看起来是 std::string 到 wxString 的隐式转换没有生效。这个转换到处都在用，必须让它能工作。

wxString 因为要同时支持 win32 的 16 位 wchar 和 8 位 ansi 双重编译而变复杂了。在 Windows 上，如果用的是 "unicode"（即 wchar）构建，也会遇到同样的问题：wxString 是 wchar，而 std::string 是 char。

多半是某个 wxWidgets 编译宏或构建配置的问题。你跑 "configure" 时用了哪些选项？

我不确定 _\_WXMAC\__ 是不是正确的宏。可能是 Mac Classic 支持把 wxString 搞复杂了，而我们只要 OSX。试试 _\_WXOSX\__（或见下文）

[http://docs.wxwidgets.org/stable/wx_cppconst.html](http://docs.wxwidgets.org/stable/wx_cppconst.html)

"wxWidgets 有两个面向 Mac OS 的移植。其中之一 wxMac 存在两个版本：Classic 和 Carbon。Classic 版是唯一能在 Mac OS 8 上工作的版本。Carbon 版既可以构建为 CFM，也可以构建为 Mach-O（一种二进制格式，类似 ELF），前者可能运行在 OS 9 下，而后者只能在 OS X 下运行。最后，还有一个新的 Cocoa 移植，只能在 OS X 下使用。总结一下：

* 如果你想测试所有 Mac 平台（classic 和 OS X），应当同时测试 _\_WXMAC\__ 和 _\_WXCOCOA\__。

* 如果你想测试 OS X 下任何 GUI 的 Mac 移植，用 _\_WXOSX\__。

* 如果你想测试 Mac OS X 下的任何移植，例如 wxGTK，还有 wxBase，用 _\_DARWIN\__"

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

**[Quote from: madhatter2 on December 14, 2009, 03:01:39 PM](https://bitcointalk.org/index.php?topic=12.msg66#msg66)**

> Can anyone shed some light here?
>
> g++ -c -O0 -Wno-invalid-offsetof -Wformat -g -D**_\_WXMAC\__** -DNOPCH -DBUILD\_MACOSX -I"/usr/include" -I"/usr/local/include/wx-2.8" -I"/usr/local/include" -I"/usr/local/boost\_1\_41\_0" -I"/sw/include/db4" -I"/usr/local/ssl/include" -I"/usr/local/lib/wx/include/mac-ansi-release-2.8" -o headers.h.gch headers.h
>
> ...
>
> ui.h:430: error: no matching function for call to 'wxTextCtrl::SetValue(const **std::basic\_string**&lt;char, std::char\_traits&lt;char>, std::allocator&lt;char> >&)'
>
> /usr/local/include/wx-2.8/wx/textctrl.h:303: note: candidates are: virtual void wxTextCtrlBase::SetValue(**const wxString&**)

It looks like the implicit conversion from std::string to wxString isn't working.  That's used everywhere, the conversion needs to work.

wxString is complicated by supporting win32's 16-bit wchar and 8-bit ansi dual-compile.  You can get that problem on Windows if the "unicode" (meaning wchar) build is used, so that wxString is wchar and std::string is char.

It's probably some wxWidgets compile defines or build configuration.  What "configure" options did you use?

I'm not sure _\_WXMAC\__ is the right define.  It may be the Mac Classic support that's complicating wxString, and we only want OSX.  Try _\_WXOSX\__ (or see below)

[http://docs.wxwidgets.org/stable/wx_cppconst.html](http://docs.wxwidgets.org/stable/wx_cppconst.html)

"There are two wxWidgets ports to Mac OS. One of them, wxMac, exists in two versions: Classic and Carbon. The Classic version is the only one to work on Mac OS version 8. The Carbon version may be built either as CFM or Mach-O (binary format, like ELF) and the former may run under OS 9 while the latter only runs under OS X. Finally, there is a new Cocoa port which can only be used under OS X. To summarize:

* If you want to test for all Mac platforms, classic and OS X, you should test both _\_WXMAC\__ and _\_WXCOCOA\__.

* If you want to test for any GUI Mac port under OS X, use _\_WXOSX\__.

* If you want to test for any port under Mac OS X, including, for example, wxGTK and also wxBase, use _\_DARWIN\__"

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=12.msg67#msg67>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/23/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: A few suggestions", BitcoinTalk, December 14, 2009. <https://bitcointalk.org/index.php?topic=12.msg67#msg67>
- **引用译文**：中本聪：《回复：几点建议》，BitcoinTalk 论坛，2009 年 12 月 14 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2009-12/023-re-a-few-suggestions.md>

---

[← 上一帖](022-re-a-few-suggestions.md) · [返回帖文索引](README.md) · [下一帖 →](024-re-a-few-suggestions.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
