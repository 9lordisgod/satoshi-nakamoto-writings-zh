# 中本聪思想导读：按主题阅读中本聪的邮件与帖文

> **本导读由本项目整理，不是中本聪本人所写。** 目的是帮助中文读者按主题找到中本聪本人的原话：每一条都链接到本项目的中文译文，每篇译文页面底部都附有英文原文与原始出处链接，便于核对。引号内为中本聪原话的译文摘录，并尽量附上英文原文。

## 怎么用这份导读

| 如果你想…… | 建议阅读 |
| --- | --- |
| 理解“比特币为什么这样设计” | 第 1、2 节（密码学邮件列表上的设计辩论），然后第 4 节 |
| 理解中本聪对安全、隐私、扩容的判断 | 第 3、5、6 节 |
| 了解早期开发史与中本聪的工程观 | 第 7、8、9 节，以及 [bitcoin-list 上的发布说明](emails/02-bitcoin-list/README.md) |
| 时间有限 | 每节标 ★ 的那一篇 |

## 时间线

| 时间 | 事件 | 对应文献 |
| --- | --- | --- |
| 2008-10-31 | 在密码学邮件列表发布白皮书 | [第 1 封](emails/01-cryptography-mailing-list/001-bitcoin-p2p-e-cash-paper.md) |
| 2008-11 ~ 12 | 与 James A. Donald、Hal Finney、Ray Dillinger 等的设计辩论 | [第 2 封](emails/01-cryptography-mailing-list/002-bitcoin-p2p-e-cash-paper.md) ~ [第 15 封](emails/01-cryptography-mailing-list/015-bitcoin-p2p-e-cash-paper.md) |
| 2009-01-08 | Bitcoin v0.1 发布 | [第 16 封](emails/01-cryptography-mailing-list/016-bitcoin-v0-1-released.md) |
| 2009-02-11 | 在 P2P 研究邮件列表与 P2P Foundation 介绍比特币 | [第 35 封](emails/03-p2p-research-list/035-bitcoin-open-source-implementation-of-p2p.md)、[Bitcoin：P2P 货币的开源实现](posts/p2p-foundation/001-bitcoin-open-source-implementation-of-p2p.md) |
| 2009-11-22 | 新的 Bitcoin 论坛（BitcoinTalk）开张 | [欢迎来到新的 Bitcoin 论坛！](posts/bitcointalk/2009-11/005-welcome-to-the-new-bitcoin-forum.md) |
| 2010-07-06 | Bitcoin 0.3 发布 | [[bitcoin-list] Bitcoin 0.3 发布！](emails/02-bitcoin-list/030-bitcoin-0-3-released.md) |
| 2010-08-15 | 1840 亿比特币溢出漏洞，全网紧急升级 | [[bitcoin-list] 警报——我们正在调查一个问题](emails/02-bitcoin-list/032-alert-we-are-investigating-a-problem.md)、[回复：溢出 bug，严重](posts/bitcointalk/2010-08/372-re-overflow-bug-serious.md) |
| 2010-12-05 | 呼吁 WikiLeaks 不要使用比特币 | [回复：Wikileaks 的联系方式？](posts/bitcointalk/2010-12/523-re-wikileaks-contact-info.md) |
| 2010-12-12 | 已知最后一篇 BitcoinTalk 帖文（0.3.19） | [增加了一些 DoS 限制，移除了安全模式（0.3.19）](posts/bitcointalk/2010-12/543-added-some-dos-limits-removed-safe-mode-0-3-19.md) |
| 2014-03-07 | 已知最后一次公开表态："I am not Dorian Nakamoto." | [Bitcoin：P2P 货币的开源实现](posts/p2p-foundation/004-bitcoin-open-source-implementation-of-p2p.md) |

---

## 1. ★ 为什么需要比特币：对“信任”的批判

[Bitcoin：P2P 货币的开源实现](posts/p2p-foundation/001-bitcoin-open-source-implementation-of-p2p.md) 是理解中本聪动机最直接的一篇。开篇即是那句被引用最多的话：

> The root problem with conventional currency is all the trust that's required to make it work.
> 传统货币的根本问题，在于要让它运转起来所需要的那些信任。

接着他用一代人之前“分时系统 → 强加密”的类比说明比特币想做的事：让货币“以他人物理上无法访问的方式被保护起来，无论出于什么理由、无论借口多好”。同帖还有他对“双重支付”与“数字签名能解决什么、不能解决什么”的最简表述。

相关文献：

- [第 36 封](emails/03-p2p-research-list/036-bitcoin-open-source-implementation-of-p2p.md)：与 David Chaum 匿名电子现金的异同。“Chaum 式系统的致命弱点就是那台中央服务器：公司关门，货币也随之消亡。”（That was the Achilles heel of Chaumian systems; when the central company shut down, so did the currency.）
- [第 4 封](emails/01-cryptography-mailing-list/004-bitcoin-p2p-e-cash-paper.md)：面对“你在密码学里找不到政治问题的解法”时的回答：“我们可以在军备竞赛中赢下一场重要战役，为自由争取到一块能守上几年的新领地。”
- [第 12 封](emails/01-cryptography-mailing-list/012-bitcoin-p2p-e-cash-paper.md)：“如果我们能把它讲清楚，这对自由意志主义者的观点是很有吸引力的。不过我更擅长写代码，不太擅长措辞。”
- [第 17 封](emails/01-cryptography-mailing-list/017-bitcoin-v0-1-released.md)：十年之约——“如果 10 年后我们还没有以某种方式用上电子货币，我会感到意外”；以及关于“自我实现的预言”与应用场景的设想。

## 2. ★ 共识是怎样达成的：工作量证明链

2008 年 11 月的密码学邮件列表上，James A. Donald 追问“谁来维护全局一致的账本”，Hal Finney 追问“交易没广播到所有节点怎么办”。中本聪的回答构成了比特币共识机制最原始、最完整的口头阐述。

- [第 7 封](emails/01-cryptography-mailing-list/007-bitcoin-p2p-e-cash-paper.md) ★：工作量证明链就是同步问题的解。“每个节点都通过把它纳入自己的工作量证明，来为自己'先看到哪笔交易'的立场投票。”（each node votes for its viewpoint of which transaction it saw first by including it in its proof-of-work effort）
- [第 6 封](emails/01-cryptography-mailing-list/006-bitcoin-p2p-e-cash-paper.md)：最长链规则为什么不容例外——“即便在场每个人都看见了这些鬼把戏，也没法利用这一点”；“必须严格坚持最长链永远被视为有效链”。
- [第 11 封](emails/01-cryptography-mailing-list/011-bitcoin-p2p-e-cash-paper.md)：用“拜占庭将军破解 Wi-Fi 密码”的比喻重述同一机制。
- [第 8 封](emails/01-cryptography-mailing-list/008-bitcoin-p2p-e-cash-paper.md)：两个区块同时出现怎么办。“交易不得不多等一两个周期才能进入区块，这不算什么问题。”
- [第 12 封](emails/01-cryptography-mailing-list/012-bitcoin-p2p-e-cash-paper.md)：节点只需要为“当前最佳分支”维护待处理交易池；重组“预计会很少见而且很浅”。
- [第 13 封](emails/01-cryptography-mailing-list/013-bitcoin-p2p-e-cash-paper.md)：中本聪最锋利的一段话：“我们并不'监视'双重支付以拉响警报、抓住作弊者。我们只是裁决哪一笔支付是有效的。”
- [Bitcoin：P2P 货币的开源实现](posts/p2p-foundation/003-bitcoin-open-source-implementation-of-p2p.md)：三句话版本——“它是一个全局的分布式数据库，在多数节点同意、并遵循一套规则的前提下向其中追加数据”。

## 3. 安全模型：攻击者能做什么、不能做什么

- [第 3 封](emails/01-cryptography-mailing-list/003-bitcoin-p2p-e-cash-paper.md) ★：回应 John Levine 的“僵尸网络”质疑。“真正的条件是：所有好人加起来的 CPU 算力，超过任何一个单独的攻击者。”以及为什么攻击者“并不能立刻发财”——他至多像空头支票一样撤回自己花出去的钱。
- [第 10 封](emails/01-cryptography-mailing-list/010-bitcoin-p2p-e-cash-paper.md)：“即时不可抵赖并不是一个功能，但它仍然比现有系统快得多。纸质支票可以在一两周后才退票，信用卡交易可以在 60 到 180 天内被拒付。比特币交易在一两个小时内就能充分不可逆。”
- [第 14 封](emails/01-cryptography-mailing-list/014-bitcoin-p2p-e-cash-paper.md)：“证明一个人是'真实'的凭证，是提供 CPU 算力的能力。”以及为什么收款方只需等 5 到 10 个区块。
- [回复：匿名性](posts/bitcointalk/2010-07/172-re-anonymity.md)：如果互联网被彻底分割成两半会怎样。“很难想象互联网会被密不透风地分割开来。”
- [回复：正在消亡的比特币](posts/bitcointalk/2010-06/131-re-dying-bitcoins.md)：丢失的币。“丢失的币只会让其他所有人的币略微升值。就当是捐给了所有人。”他还估算了私钥被暴力破解的前提：“计算机得再快上约 2^200 倍，这才开始成为问题。”

## 4. ★ 货币政策：2100 万、通缩与“铸币税”

- [第 5 封](emails/01-cryptography-mailing-list/005-bitcoin-p2p-e-cash-paper.md) ★：回应 Ray Dillinger 的“35% 通胀”质疑。“新币不断产生，意味着货币供应量会按既定计划增加，但这并不必然导致通货膨胀。”如果供应量增速与使用人数增速相同，价格保持稳定；若赶不上需求，则出现通货紧缩。
- [第 9 封](emails/01-cryptography-mailing-list/009-bitcoin-p2p-e-cash-paper.md)：如果有人不喜欢通胀式激励，可以改用交易费——“让每笔交易的输出比输入少 1 美分”。
- [第 16 封](emails/01-cryptography-mailing-list/016-bitcoin-v0-1-released.md)：v0.1 发布公告，首次完整给出 21,000,000 的总量与“每 4 年减半”的发放表。
- [第 36 封](emails/03-p2p-research-list/036-bitcoin-open-source-implementation-of-p2p.md)：“货币供应量是有限的。流通量将是 21,000,000 枚。交易只是转移所有权。”
- [Bitcoin：P2P 货币的开源实现](posts/p2p-foundation/003-bitcoin-open-source-implementation-of-p2p.md)：为什么没有央行来调节供应。“在这个意义上，它更像一种贵金属：不是通过改变供应量来保持价值不变，而是供应量预先确定、由价值来变化。”
- [回复：当前的比特币经济模型不可持续](posts/bitcointalk/2010-02/065-re-current-bitcoin-economic-model-is.md)：价格与生产成本。“任何商品的价格都趋向于向生产成本靠拢。”
- [回复：比特币最像普通股股份](posts/bitcointalk/2010-08/427-re-bitcoins-are-most-like-shares-of-common-stock.md)：“比特币没有股息，也没有未来分红的可能，所以不像股票。更像收藏品或商品。”
- [回复：比特币并不违反米塞斯的回归定理](posts/bitcointalk/2010-08/428-re-bitcoin-does-not-violate-mises-regression.md)：著名的“思想实验”——一种像黄金一样稀有的灰色基础金属，唯一“魔力”是“可以通过通信信道传输”。

## 5. 隐私与匿名

- [第 11 帖](posts/bitcointalk/2009-11/011-re-repost-how-anonymous-are-bitcoins.md) ★：“比特币地址本质上是不带任何身份信息的随机数。”以及“能否匿名或使用假名，取决于你是否把能识别身份的信息与你使用的比特币地址关联起来”；为更好的隐私，地址最好只用一次。
- [第 14 封](emails/01-cryptography-mailing-list/014-bitcoin-p2p-e-cash-paper.md)：“它不是'用假名标识人'意义上的假名性，但至少有一点假名性：对一枚币的下一次操作可以被认定来自它的所有者。”
- [回复：追溯一枚币的流转脉络](posts/bitcointalk/2010-05/108-re-tracing-a-coin-s-lineage.md)：中本聪承诺让“你的比特币地址”窗口在每次收款后自动更换。
- [回复：理由：移除 IP 交易](posts/bitcointalk/2010-09/455-re-the-case-for-removing-ip-transactions.md)：为什么主张移除按 IP 付款。“这是一块很大的攻击面，却没人在用，没必要默认打开。”
- [回复：提交到 Slashdot 的 1.0 版本](posts/bitcointalk/2010-07/167-re-slashdot-submission-for-1-0.md)：“我们不想以'匿名'作为卖点。”

## 6. 扩容、手续费与轻客户端

- [第 2 封](emails/01-cryptography-mailing-list/002-bitcoin-p2p-e-cash-paper.md) ★：回应“它扩展不到那个规模”。“早在网络接近那个规模之前，用户就可以安全地使用简化支付验证（SPV）来检查双重支付，这只需要保存区块头链。”以及那笔著名的带宽账：Visa 的交易量约等于每天 100GB，“也就是 12 张 DVD 或 2 部高清电影”。
- [回复：呃……我的比特币去哪儿了？](posts/bitcointalk/2010-05/105-re-ummmm-where-did-my-bitcoins-go.md)：SPV 何时登场。“如果网络变得非常大，比如超过 10 万个节点，我们就用这个办法让普通用户不必运行完整节点……就像 Usenet 网络整合的过程那样。”
- [回复：收集交易的激励是什么？](posts/bitcointalk/2010-06/122-re-what-is-the-incentive-to-collect-transactions.md)：往区块里多装交易不会拖慢生成速度——“生成时只对区块头做哈希，而区块头的大小是固定的”。
- [回复：总是要付交易费吗？](posts/bitcointalk/2010-09/441-re-always-pay-transaction-fee.md)：2010 年 9 月的实测数据——“每块平均 2 笔交易，每天 400 笔”——以及对手续费的判断：“离阈值还远得很。”
- [回复：正在进行的交易 / 垃圾信息泛洪攻击](posts/bitcointalk/2010-11/505-re-transaction-spam-flood-attack-currently-under.md)：面对垃圾交易泛洪攻击，引入“优先级”（priority）规则。
- [回复：[补丁] 提高区块大小上限](posts/bitcointalk/2010-10/485-re-increase-block-size-limit.md)：提高区块大小上限可以分阶段进行，“到那个区块高度到来、规则生效时，旧版本早已被淘汰”。

## 7. ★ 脚本与“一开始就要设计好”

- [第 126 帖](posts/bitcointalk/2010-06/126-re-transactions-and-scripts-dup-hash160.md) ★：中本聪关于协议设计最重要的一段话。“比特币的性质决定了：一旦 0.1 版发布，核心设计在其整个生命周期内就已成定局。”因此他设计了对“我能想到的所有交易类型”的通用支持——脚本就是“一个可求值为真或假的谓词”——托管交易、保证金合约、第三方仲裁、多方签名等等，“都得在一开始就设计进去，以确保将来是可能的”。同一帖还有那句争议不断的：“我不相信再做一个兼容的 Bitcoin 实现会是个好主意……那对网络会是一种威胁。”
- [回复：BitDNS 与比特币的泛化](posts/bitcointalk/2010-12/533-re-bitdns-and-generalizing-bitcoin.md)：BitDNS 与“合并挖矿”的构想——“既然你在生成比特币，何不同时用同一份工作换一些免费的域名呢？”
- [第 37 封](emails/03-p2p-research-list/037-bitcoin-open-source-implementation-of-p2p.md)：比特币是“可编程 P2P 社会货币”的第一步；“你要么给它看某个东西的密码学证明，要么它就不理你。”

## 8. 挖矿的演进：从 CPU 到 GPU、矿池与 getwork

- [工作量证明难度在上升](posts/bitcointalk/2010-02/043-proof-of-work-difficulty-increasing.md)：第一次难度自动调整（2009-12-30）。“难度与全网的总投入成正比地调整。”
- [回复：最快的计算机生成比特币有多快？](posts/bitcointalk/2010-06/135-re-how-fast-do-the-fastest-computers-generate.md)：“每处理器约 400 khash/s 是典型值”的时代。
- [回复：如何推翻 GPU 寡头](posts/bitcointalk/2010-10/479-re-how-to-overthrow-the-gpu-oligarchs.md)：澄清 extraNonce 与区块头的关系——“区块的内容会拖慢你的哈希速度，这是一个需要扼杀在萌芽里的误解。”
- [回复：合作挖矿](posts/bitcointalk/2010-11/517-re-cooperative-mining.md)：合作挖矿（矿池）的分配方案。
- [新的 getwork](posts/bitcointalk/2010-11/507-new-getwork.md)：新版 getwork 接口——让 GPU 挖矿程序与 Bitcoin 节点彻底解耦。

## 9. 作为一个开源项目：发布、事故与治理

- 发布与迭代：[第 16 封](emails/01-cryptography-mailing-list/016-bitcoin-v0-1-released.md)、[[bitcoin-list] Bitcoin v0.1 Alpha 版发布说明](emails/02-bitcoin-list/021-bitcoin-v0-1-alpha-release-notes.md)（Alpha 发布说明）、[[bitcoin-list] Bitcoin v0.1.5 发布](emails/02-bitcoin-list/025-bitcoin-v0-1-5-released.md)、[[bitcoin-list] Bitcoin 0.2 发布](emails/02-bitcoin-list/029-bitcoin-0-2-released.md)、[[bitcoin-list] Bitcoin 0.3 发布！](emails/02-bitcoin-list/030-bitcoin-0-3-released.md)。
- 事故响应：[[bitcoin-list] 警报：请升级到 bitcoin 0.3.6](emails/02-bitcoin-list/031-alert-upgrade-to-bitcoin-0-3-6.md) 与 [[bitcoin-list] 警报——我们正在调查一个问题](emails/02-bitcoin-list/032-alert-we-are-investigating-a-problem.md)（2010 年 8 月的紧急警报：“在问题解决之前，不要信任 15.08.2010 17:05 UTC 之后发生的任何交易”）、[回复：溢出 bug，严重](posts/bitcointalk/2010-08/372-re-overflow-bug-serious.md)（修复细节）、[回复：警报系统的开发](posts/bitcointalk/2010-08/416-re-development-of-alert-system.md)（关于警报密钥的权限有多大：“它最多只能暂时禁用六个 json-rpc 命令……所有节点继续运行和生成，网络不会宕机。”）、[回复：RFC：随发行包一起分发第 1-74000 号区块链？](posts/bitcointalk/2010-11/520-re-rfc-ship-block-chain-1-74000-with-release.md)（关于数据库检查点与初始区块下载性能的讨论）。
- 对项目节奏的态度：[第 523 帖](posts/bitcointalk/2010-12/523-re-wikileaks-contact-info.md) ★——当有人提议“让 WikiLeaks 用比特币，我愿意承担一切后果”时，中本聪写道：“不，别'来吧'。这个项目需要慢慢成长，软件才能在这个过程中被不断加强。”六天后的 [回复：《PC World》关于 Bitcoin 的文章](posts/bitcointalk/2010-12/542-re-pc-world-article-on-bitcoin.md)：“WikiLeaks 捅了马蜂窝，蜂群正朝我们飞来。”
- 对宣传的克制：[回复：提交到 Slashdot 的 1.0 版本](posts/bitcointalk/2010-07/167-re-slashdot-submission-for-1-0.md)（“给普通读者写这个东西的说明太难了。没有任何可以类比的东西。”）、[回复：他们想删除 Wikipedia 的条目](posts/bitcointalk/2010-07/249-re-they-want-to-delete-the-wikipedia-article.md)（维基百科条目之争；以及他对比特币源流的定位：“比特币是 Wei Dai 的 b-money 提案和 Nick Szabo 的 Bitgold 提案的一种实现”）。
- 最后的声音：[增加了一些 DoS 限制，移除了安全模式（0.3.19）](posts/bitcointalk/2010-12/543-added-some-dos-limits-removed-safe-mode-0-3-19.md)（0.3.19：增加 DoS 限制、移除安全模式）、[Bitcoin：P2P 货币的开源实现](posts/p2p-foundation/004-bitcoin-open-source-implementation-of-p2p.md)。

## 10. 中本聪谈自己的工作方式

- [第 6 封](emails/01-cryptography-mailing-list/006-bitcoin-p2p-e-cash-paper.md)：“其实我的顺序是反过来的。我得先把所有代码写完，才能说服自己每个问题都能解决，然后才写了论文。”
- [第 15 封](emails/01-cryptography-mailing-list/015-bitcoin-p2p-e-cash-paper.md)：“我相信在过去一年半编写它的过程中，我已经把所有这些小细节都处理过了，而且这类细节非常多。”
- [第 12 封](emails/01-cryptography-mailing-list/012-bitcoin-p2p-e-cash-paper.md)：“我更擅长写代码，不太擅长措辞。”

---

> 本导读中的链接均指向本项目的中文译文。如发现引文与原文有出入，欢迎[提交修正](CONTRIBUTING.md)。
