# 中本聪文集 · 简体中文全译

**Satoshi Nakamoto — the complete emails and forum posts, in Simplified Chinese**

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
![39 emails](https://img.shields.io/badge/emails-39-d4a017.svg)
![543 forum posts](https://img.shields.io/badge/forum%20posts-543-d4a017.svg)
![259 threads](https://img.shields.io/badge/threads-259-d4a017.svg)

> 中本聪（Satoshi Nakamoto）公开留下的全部 **39 封邮件**与 **543 篇论坛帖文**的简体中文翻译，按邮件列表 / 论坛 / 月份分目录整理；每篇都附有原始出处链接、英文原文和可直接使用的引用格式。
>
> 原文来源：[中本聪研究所（Satoshi Nakamoto Institute）· The Complete Satoshi](https://satoshi.nakamotoinstitute.org/)。

## 为什么要做这个项目

中本聪从不接受采访。他的思想几乎全部留存在 2008 年 10 月到 2010 年 12 月间的邮件列表发言与论坛帖文里——从白皮书发布、与密码学家的设计辩论，到客户端的每一次发布与事故处置。这些文本是理解比特币设计意图的第一手材料。

对中国开发者来说，它们有两道门槛：其一，原文散落在多个邮件列表存档与论坛里，查找不易；其二，没有完整可靠的中文版本——中本聪研究所网站的简体中文界面只翻译了站点导航，**邮件与帖文的正文仍是英文**。

本项目把它们完整译成中文，并整理成便于阅读、检索与引用的形式，希望中文开发者能用自己的语言读到中本聪本人的原话。

## 仓库结构

```
.
├── GUIDE.md                 中本聪思想导读：按主题的阅读路线（推荐入口）
├── GLOSSARY.md              术语表（英 → 中）
├── SOURCES.md               来源、许可与引用格式
├── CONTRIBUTING.md          如何报告错误 / 提交修正
├── LICENSE                  CC BY-SA 4.0
├── emails/                  39 封邮件
│   ├── 01-cryptography-mailing-list/   18 封 · 2008-10 ~ 2009-01 · 白皮书发布与设计辩论
│   ├── 02-bitcoin-list/                 16 封 · 2008-12 ~ 2010-12 · 发布说明与紧急警报
│   └── 03-p2p-research-list/            5 封 · 2009-02 · 面向 P2P 研究社区的介绍
└── posts/                   543 篇论坛帖文
    ├── bitcointalk/         539 篇 · 2009-11 ~ 2010-12 · 按月份分目录，另有按主题帖的索引（259 个主题帖）
    └── p2p-foundation/      4 篇 · 2009-02 ~ 2014-03
```

## 从哪里开始

- **第一次读** → [导读（GUIDE.md）](GUIDE.md)：十条主题路线，每条都链接到中本聪本人的原话。
- **系统通读** → [邮件总索引](emails/README.md) · [帖文总索引](posts/README.md) · [BitcoinTalk 按主题帖索引](posts/bitcointalk/README.md)
- **最常被引用的几篇**：
  1. [白皮书发布邮件（2008-10-31）](emails/01-cryptography-mailing-list/001-bitcoin-p2p-e-cash-paper.md) —— 中本聪向密码学邮件列表介绍比特币的那封信，附白皮书摘要
  2. [P2P Foundation 发布帖（2009-02-11）](posts/p2p-foundation/001-bitcoin-open-source-implementation-of-p2p.md) —— “传统货币的根本问题，在于要让它运转起来所需要的那些信任。”
  3. [第 7 封：工作量证明链就是同步问题的解](emails/01-cryptography-mailing-list/007-bitcoin-p2p-e-cash-paper.md) —— 回答 James A. Donald 关于全局一致账本如何维护的追问
  4. [第 14 封：安全模型与商家保护](emails/01-cryptography-mailing-list/014-bitcoin-p2p-e-cash-paper.md) —— “证明一个人是真实的凭证，是提供 CPU 算力的能力。”
  5. [第 5 封：通胀、通缩与货币供应量](emails/01-cryptography-mailing-list/005-bitcoin-p2p-e-cash-paper.md) —— “新币不断产生……并不必然导致通货膨胀。”
  6. [核心设计已成定局：脚本与交易类型的通用性](posts/bitcointalk/2010-06/126-re-transactions-and-scripts-dup-hash160.md) —— “一旦 0.1 版发布，核心设计在其整个生命周期内就已成定局。”
  7. [简化支付验证（SPV）与网络规模化](posts/bitcointalk/2010-05/105-re-ummmm-where-did-my-bitcoins-go.md) —— “如果网络变得非常大，比如超过 10 万个节点……”
  8. [呼吁 WikiLeaks 不要使用比特币（2010-12-05）](posts/bitcointalk/2010-12/523-re-wikileaks-contact-info.md) —— “这个项目需要慢慢成长，软件才能在这个过程中被不断加强。”

## 每篇页面的体例

```
# 中文标题
元数据（原文标题、作者、渠道、时间）+ 来源链接表（原始出处 / SNI 存档 / 讨论串 / 回复对象或主题帖）
## 译文
<details> 原文（English）—— 折叠的英文原文
## 来源与引用 —— 可直接复制的两条引用格式（原文 / 译文）
上一篇 · 返回索引 · 下一篇
```

- 文件名以 **SNI 存档编号**开头（例如 `emails/01-cryptography-mailing-list/001-…` 对应 [SNI 邮件 #1](https://satoshi.nakamotoinstitute.org/emails/cryptography/1/)，`posts/bitcointalk/2010-06/126-…` 对应 [SNI 帖文 #126](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/126/)），便于与原文互相印证。
- 引用他人来信或发言的段落以 `>` 引用块呈现，并注明引用自谁；译文同样翻译这些被引用的内容，以便理解中本聪回答的语境。
- 代码、命令、URL、人名与论坛用户名、软件界面标签原样保留；专业术语首次出现时写“中文（English）”，全篇译法见[术语表](GLOSSARY.md)。

## 来源、许可与引用

- 原文版权归其各自权利人所有；档案来源 [Satoshi Nakamoto Institute](https://satoshi.nakamotoinstitute.org/) 采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。
- 本仓库的全部内容（译文、导读、术语表、索引以及所附英文原文）同样以 **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)** 发布：转载或演绎时请署名**中本聪（Satoshi Nakamoto）**、**Satoshi Nakamoto Institute** 与**本项目**，并以相同许可共享。详见 [SOURCES.md](SOURCES.md)。
- 每篇页面底部都给出了“引用原文”与“引用译文”两条现成的引用格式。

## 状态与免责声明

- 本项目是**独立的社区翻译项目**，与中本聪研究所（SNI）没有隶属或合作关系，也未经其审阅或背书。
- 译文由 **AI 辅助完成**，并经过自动化一致性检查（逐篇比对段落数、引用层级、链接、数字与代码块）以及人工抽样校对。错误仍在所难免，**用于研究、写作或法律用途时请以英文原文为准**，并在引用中给出原始出处。
- 发现问题请[提交 Issue](https://github.com/9lordisgod/satoshi-nakamoto-writings-zh/issues) 或参照 [CONTRIBUTING.md](CONTRIBUTING.md) 提交修正。
- 本仓库只是历史文献的翻译，不构成任何投资建议。

## English

The complete public writings of Satoshi Nakamoto — 39 mailing-list emails and 543 forum posts (BitcoinTalk and P2P Foundation), archived by the [Satoshi Nakamoto Institute](https://satoshi.nakamotoinstitute.org/) — translated into Simplified Chinese and organised by mailing list, forum and month. Every page carries the original-source link, the SNI archive link, the English original (collapsed) and a ready-to-use citation. An unofficial community translation, released under CC BY-SA 4.0; not affiliated with the Satoshi Nakamoto Institute.
