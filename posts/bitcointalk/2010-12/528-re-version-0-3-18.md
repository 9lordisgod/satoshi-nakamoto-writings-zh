# 回复：0.3.18 版本

> **原文标题**：Re: Version 0.3.18  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-12-09 14:37 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=2162.msg28533#msg28533> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/528/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/254/#37> |
| 主题帖 | 0.3.18 版本（topic 2162）· [本项目中该主题帖的首帖](526-version-0-3-18.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=2162.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/254/) |

---

## 译文

新的交易模板可以按需添加。几天之内，就会有大量 GPU 算力接受它并在它上面工作。*远远早于*出现足够多懂得如何接收并解析这种新交易的客户端之前，网络支持就会完全到位。

时间戳哈希现在就已经可以做到：

txin: 0.01

txout: 0.00  &lt;appid, hash> OP\_CHECKSIG

fee: 0.01

如果有像 BitDNS 这样真正准备开始插入哈希的实际应用出现，我们随时可以为时间戳添加一个专门的交易模板。

我很喜欢 Hal Finney 那个对用户友好的时间戳想法：把文件的哈希转换成一个比特币地址，然后向它支付 0.01：

**[引用 Hal 的发言（December 05, 2010, 11:43:56 PM）](https://bitcointalk.org/index.php?topic=2077.msg27173#msg27173)**

> 我想到了一个简单的办法，可以实现我上面提到的时间戳概念。对你想加时间戳的文件运行 sha1sum，把结果转换成一个 Bitcoin 地址，比如通过 [http://blockexplorer.com/q/hashtoaddress](http://blockexplorer.com/q/hashtoaddress) 来转换。然后向该地址支付一笔小额付款。
>
> 这笔钱将永远丢失，因为没有办法再把它花出去，但这个时间戳 Bitcoin 地址会留在区块链里，作为这份文件存在过的记录。
>
> 我明白，这恐怕算不上对 Bitcoin 分布式数据库的合理使用，但没有什么能阻止人们这么做，所以我们应该意识到它可能会发生。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

New transaction templates can be added as needed.  Within a few days, there will be plenty of GPU power that accepts and works on it.  Network support will be thorough *long before* there'll be enough clients who understand how to receive and interpret the new transaction.

Timestamp hashes are still already possible:

txin: 0.01

txout: 0.00  &lt;appid, hash> OP\_CHECKSIG

fee: 0.01

If there's an actual application like BitDNS getting ready to actually start inserting hashes, we can always add a specific transaction template for timestamps.

I like Hal Finney's idea for user-friendly timestamping.  Convert the hash of a file to a bitcoin address and send 0.01 to it:

**[Quote from: Hal on December 05, 2010, 11:43:56 PM](https://bitcointalk.org/index.php?topic=2077.msg27173#msg27173)**

> I thought of a simple way to implement the timestamp concept I mentioned above. Run sha1sum on the file you want to timestamp. Convert the result to a Bitcoin address, such as via [http://blockexplorer.com/q/hashtoaddress](http://blockexplorer.com/q/hashtoaddress) . Then send a small payment to that address.
>
> The money will be lost forever, as there is no way to spend it further, but the timestamp Bitcoin address will remain in the block chain as a record of the file's existence.
>
> I understand that this is arguably not a good use of the Bitcoin distributed database, but nothing stops people from doing this so we should be aware that it may be done.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=2162.msg28533#msg28533>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/528/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Version 0.3.18", BitcoinTalk, December 9, 2010. <https://bitcointalk.org/index.php?topic=2162.msg28533#msg28533>
- **引用译文**：中本聪：《回复：0.3.18 版本》，BitcoinTalk 论坛，2010 年 12 月 9 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-12/528-re-version-0-3-18.md>

---

[← 上一帖](527-re-json-rpc-method-idea-list-transactions-newer.md) · [返回帖文索引](README.md) · [下一帖 →](529-re-version-0-3-18.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
