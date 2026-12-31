# 回复：Bitcoin 看门狗服务

> **原文标题**：Re: Bitcoin Watchdog Service  
> **作者**：中本聪（Satoshi Nakamoto）  
> **发表渠道**：BitcoinTalk 论坛  
> **发表时间**：2010-08-12 21:34 UTC

| 来源 | 链接 |
| --- | --- |
| 原始出处（发布平台存档） | <https://bitcointalk.org/index.php?topic=691.msg8922#msg8922> |
| 中本聪研究所（Satoshi Nakamoto Institute）存档 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/350/> |
| SNI 讨论串 | <https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/162/#7> |
| 主题帖 | Bitcoin 看门狗服务（topic 691）· [本项目中该主题帖的首帖](350-re-bitcoin-watchdog-service.md) · [BitcoinTalk 原始主题帖](https://bitcointalk.org/index.php?topic=691.0) · [SNI 讨论串](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/162/) |

---

## 译文

确实，很可能会有用拨号调制解调器或卫星天线上网的人。更少见的是那种既用着这些、又有出故障的有线网络的人。但如果这部分用户的规模大到足以造成影响，那么一百万人里总会有一位接入了多条线路的极客。

ISP 网络中断只波及你所在的局部地区。如果你仍能与世界其他地方通信，受影响的大概只有全世界的 1/1000 或更少。这个片区内的区块生成会变成每个区块要花上好几个小时。

我更倾向于这个方案：监控收到的区块的频率是否降得过低。这能覆盖很大范围内的各种可能性。

---

<details>
<summary>原文（English）—— 来自中本聪研究所 The Complete Satoshi 存档</summary>

True, there would probably be someone with a dial-up modem or satellite dish internet.  Rarer would be someone who has both that and the wired internet that has the outage, but if it's a big enough segment to matter, out of a million people there's bound to be a multi-home geek.

ISP network cuts are just your local area.  If you still have communication with the rest of your area, it would probably be something like 1/1000 of the world or less.  Block generation in the segment would take several hours per block.

I favour the plan to monitor if the frequency of blocks received drops too slow.  That covers a large range of possibilities.

</details>

---

## 来源与引用

- **原始出处**：<https://bitcointalk.org/index.php?topic=691.msg8922#msg8922>
- **存档来源**：The Complete Satoshi，Satoshi Nakamoto Institute（中本聪研究所），<https://satoshi.nakamotoinstitute.org/posts/bitcointalk/350/>，许可 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **引用原文（英文）**：Satoshi Nakamoto, "Re: Bitcoin Watchdog Service", BitcoinTalk, August 12, 2010. <https://bitcointalk.org/index.php?topic=691.msg8922#msg8922>
- **引用译文**：中本聪：《回复：Bitcoin 看门狗服务》，BitcoinTalk 论坛，2010 年 8 月 12 日。简体中文译文见 *satoshi-nakamoto-writings-zh*（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：<https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/posts/bitcointalk/2010-08/350-re-bitcoin-watchdog-service.md>

---

[← 上一帖](349-bugfixes-in-svn-rev-130.md) · [返回帖文索引](README.md) · [下一帖 →](351-re-having-problems-specifing-datadir.md)

> **说明**：本译文为社区非官方翻译，与中本聪研究所（SNI）无关联。译文由 AI 辅助完成并经校对，如有错误欢迎[提交修正](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/blob/main/CONTRIBUTING.md)。原文版权归其各自权利人所有；SNI 整理的存档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可，本译文亦以同一许可发布。
