# 回复：[补丁] 自动区块验证

> **原文标题**：Re: [PATCH] Automatic block validation  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-16 15:25 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=832.msg9754#msg9754> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/389/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/188/#3> |
| 主题帖 | [补丁] 自动区块验证（topic 832）· [本项目中该主题帖的首帖](389-re-automatic-block-validation.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=832.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/188/) |

---

## 译文

那种做法太难了。

我们需要触发一次重组（reorg），把无效的链断开。

这种代码几乎很少有机会被测试，而且相当复杂，所以简单又安全的方案最好。

我原本想的是这样。（还没测试过）它会检查主链上的所有区块。如果发现坏的，就把那条链的所有 bnChainWork 设为 0，让它再也当不上最佳链，同时把最佳链的工作量降回到分叉点那一层，这样分叉点之后的任何新区块都会触发一次重组。（不真正执行重组，它改不了 pindexBest）

这还不完美。它仍需要收到一个有效区块才能触发重组。

或许可以在检查之后直接发起一次 AddToBlockIndex 或 Reorganize，但那要求细致得多。我也许应该把 AddToBlockIndex 中设置新最佳区块的那部分单独拆出来。最后我多半会那样做，而不是用下面这段代码。

`代码：`
```
bool CTxDB::LoadBlockIndex()
{
    ...

    // Verify blocks in the main chain
    vector<CBlockIndex*> vChain;
    for (CBlockIndex* pindex = pindexBest; pindex && pindex->pprev; pindex = pindex->pprev)
    {
        vChain.push_back(pindex);
        CBlock block;
        if (!block.ReadFromDisk(pindex))
            return error("LoadBlockIndex() : block.ReadFromDisk failed");
        if (!block.CheckBlock())
        {
            bnBestChainWork = pindex->pprev->bnChainWork;
            foreach(CBlockIndex* pindex2, vChain)
                pindex2->bnChainWork = 0;
        }
    }

    return true;
}
```

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

That's a difficult approach.

We need to cause a reorg, which will disconnect the invalid chain.

This is code that will rarely ever get tested, and is fairly intricate, so something simple and safe is best.

Here's what I was thinking of.  (I haven't tested this yet)  It checks all the blocks in the main chain.  If it finds a bad one, it sets all that chain's bnChainWork to 0 so it can't win best chain again, and it reduces best chain work to the fork level so any new block after the fork will cause a reorg.  (It can't change pindexBest without actually doing a reorg)

This isn't perfect yet.  It still needs to receive one valid block to trigger the reorg.

It would probably be possible to initiate an AddToBlockIndex or Reorganize after the check, but it would require a lot more careful attention.  I probably should break out part of AddToBlockIndex that sets the new best block.  I'll probably end up doing that instead of the code below.

`Code:`
```
bool CTxDB::LoadBlockIndex()
{
    ...

    // Verify blocks in the main chain
    vector<CBlockIndex*> vChain;
    for (CBlockIndex* pindex = pindexBest; pindex && pindex->pprev; pindex = pindex->pprev)
    {
        vChain.push_back(pindex);
        CBlock block;
        if (!block.ReadFromDisk(pindex))
            return error("LoadBlockIndex() : block.ReadFromDisk failed");
        if (!block.CheckBlock())
        {
            bnBestChainWork = pindex->pprev->bnChainWork;
            foreach(CBlockIndex* pindex2, vChain)
                pindex2->bnChainWork = 0;
        }
    }

    return true;
}
```

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=832.msg9754#msg9754>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/389/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: [PATCH] Automatic block validation", BitcoinTalk, August 16, 2010. <https://bitcointalk.org/index.php?topic=832.msg9754#msg9754>
- **引用译文**：中本聪：《回复：[补丁] 自动区块验证》，BitcoinTalk 论坛，2010 年 8 月 16 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/389-re-automatic-block-validation.md>

---

[← 上一帖](388-re-tcatm-s-4-way-sse2-for-linux-32-64-bit-is-in.md) · [返回帖文索引](README.md) · [下一帖 →](390-blocks-minus-1.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
