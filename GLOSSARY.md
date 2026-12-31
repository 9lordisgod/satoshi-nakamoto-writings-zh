# 术语表（英 → 简体中文）

本译文集统一采用的译法。"固定"表示全篇一致照用；其余为推荐译法。专业术语在每篇中首次出现时写作"中文（English）"，之后只用中文。

"固定"表示必须照用；其余为推荐译法，同一批内保持一致。首次出现写"中文（English）"，之后只用中文；"通用"列的词不必加英文括注。

## 1. 核心术语

| English | 中文 | 备注 |
| --- | --- | --- |
| Bitcoin（系统 / 项目 / 客户端） | Bitcoin | 软件名、项目名保留英文 |
| bitcoin / bitcoins（货币、单位） | 比特币 | 通用 |
| BTC | BTC | 原样 |
| blockchain / block chain | 区块链 | 通用 |
| block | 区块 | 通用 |
| block header | 区块头 |  |
| genesis block | 创世区块 |  |
| transaction / tx | 交易 | 通用 |
| double-spending / double spend / double-spent | 双重支付（double-spending） | 固定译法；不要用"双花" |
| to double-spend | 双重支付 | 动词也用"双重支付" |
| proof-of-work / PoW | 工作量证明（proof-of-work） | 固定 |
| proof-of-stake | 权益证明（proof-of-stake） |  |
| proof-of-burn | 销毁证明（proof-of-burn） |  |
| hash | 哈希 | 通用；动词也用"哈希"或"计算哈希" |
| hash rate / hashes per second / khash/s / Mhash/s | 哈希率 / 每秒哈希数 / khash/s | 单位原样 |
| SHA-256 | SHA-256 | 原样 |
| SHA-256 collision | SHA-256 碰撞 |  |
| nonce | nonce | 原样 |
| node | 节点 | 通用 |
| network node | 网络节点 |  |
| full node | 全节点 |  |
| peer / peer-to-peer / P2P | 对等节点 / 点对点（peer-to-peer，P2P） | "点对点"固定，不用"对等网络""端到端" |
| e-cash / electronic cash | 电子现金 |  |
| e-currency | 电子货币 |  |
| cryptocurrency | 加密货币 |  |
| trusted third party | 可信第三方 |  |
| trust / trust based / non-trust-based | 信任 / 基于信任的 / 不依赖信任的 |  |
| decentralized | 去中心化 | 通用 |
| distributed | 分布式 |  |
| central authority / central server / central database | 中央权威机构 / 中心服务器 / 中央数据库 |  |
| mint（铸造） | 铸造 / 铸币 |  |
| generate coins / generate blocks / generation | 生成比特币 / 生成区块 / 生成 | 中本聪时代尚无"挖矿"一词，他本人说 generate 时译"生成" |
| mine / miner / mining（他人用语） | 挖矿 / 矿工 / 挖矿 | 仅当原文是 mine/miner 时 |
| mining pool / pooled mining / pool | 矿池 |  |
| share（矿池份额） | 份额（share） |  |
| CPU power / computing power / hashpower | 算力 | 首次出现写"算力（CPU power）"以贴近原文 |
| hashcash / Hashcash | Hashcash | 原样 |
| timestamp server / timestamping | 时间戳服务器 / 时间戳 |  |
| Byzantine Generals Problem | 拜占庭将军问题 |  |
| longest chain | 最长链 |  |
| chain of blocks / the chain | 区块链 / 链 |  |
| branch / fork / split | 分支 / 分叉 / 分叉 |  |
| reorganise / reorg | 重组（reorg） |  |
| orphan block / stale block | 孤块 / 过时的区块 |  |
| difficulty | 难度 |  |
| difficulty adjustment / retarget / target | 难度调整 / 重新设定目标 / 目标值 |  |
| proof-of-work difficulty | 工作量证明难度 |  |
| confirmation / confirmed / unconfirmed / confirmations | 确认 / 已确认 / 未确认 / 确认数 |  |
| mature / maturation / immature | 成熟 / 成熟期 / 未成熟 |  |
| coinbase | coinbase 交易 | 原样 + "交易" |
| coinbase transaction | coinbase 交易 |  |
| input / output（交易） | 输入 / 输出 |  |
| script / scriptSig / scriptPubKey | 脚本 / `scriptSig` / `scriptPubKey` | 标识符用反引号 |
| public key / private key / key pair | 公钥 / 私钥 / 密钥对 |  |
| keypool / key pool | 密钥池 |  |
| digital signature / ECDSA / elliptic curve / ECC | 数字签名 / ECDSA / 椭圆曲线 / ECC |  |
| encryption / encrypt / passphrase | 加密 / 加密 / 口令 |  |
| Bitcoin address / address | 比特币地址 / 地址 | 通用 |
| IP address | IP 地址 |  |
| IP transactions | IP 交易 | 指直接按 IP 地址付款的交易 |
| wallet | 钱包 | 通用 |
| wallet.dat | `wallet.dat` | 原样 |
| backup | 备份 |  |
| change（找零） | 找零 |  |
| change address | 找零地址 |  |
| label / account / address book | 标签 / 账户 / 地址簿 |  |
| balance / credit | 余额 / 入账 | UI 列名 `Credit` 保留原文 |
| Simplified Payment Verification / SPV | 简化支付验证（SPV） |  |
| thin client / lightweight client | 轻量客户端 |  |
| client / server / daemon / bitcoind | 客户端 / 服务器 / 守护进程 / `bitcoind` |  |
| headless / CLI / command line | 无界面 / 命令行 |  |
| JSON-RPC | JSON-RPC | 原样 |
| getwork | getwork | 原样 |
| transaction fee / fee | 交易费 / 手续费 | "transaction fee"固定译"交易费" |
| free transaction / free of charge | 免费交易 / 免费 |  |
| priority / prioritized | 优先级 / 优先处理的 |  |
| block size / size limit | 区块大小 / 大小上限 |  |
| scale / scalability / get bigger | 扩容 / 可扩展性 / 变大 |  |
| bandwidth | 带宽 |  |
| broadcast / propagate / relay / flood | 广播 / 传播 / 中继 / 泛洪 |  |
| inventory | 清单（inventory） |  |
| connection / connect / disconnect | 连接 / 连接 / 断开连接 |  |
| port forwarding / firewall / NAT / proxy / TOR | 端口转发 / 防火墙 / NAT / 代理 / TOR |  |
| IRC bootstrapping / seed node | IRC 引导 / 种子节点 |  |
| alert / safe mode / alert system | 警报 / 安全模式 / 警报系统 |  |
| checkpoint | 检查点 |  |
| pruning / prune | 剪枝 |  |
| escrow | 托管（escrow） |  |
| DoS / denial of service / DoS attack | DoS / 拒绝服务 / DoS 攻击 |  |
| flood attack / spam flood | 泛洪攻击 / 垃圾交易泛洪 |  |
| attacker / honest nodes / good guys / bad guys | 攻击者 / 诚实节点 / 好人 / 坏人 |  |
| 51% attack / majority | 51% 攻击 / 多数 |  |
| one CPU one vote | 一 CPU 一票 |  |
| anonymity / anonymous / pseudonymous | 匿名性 / 匿名的 / 假名的（pseudonymous） |  |
| privacy | 隐私 |  |
| identity / identifiable | 身份 / 可识别身份的 |  |
| sock puppet | 马甲（sock puppet） |  |
| irreversible / non-repudiable / repudiation | 不可逆 / 不可抵赖 / 抵赖 |  |
| chargeback | 拒付（chargeback） |  |
| reversible | 可逆 |  |
| spam / spammer / botnet / zombie farm / zombie | 垃圾邮件 / 垃圾邮件发送者 / 僵尸网络 / 僵尸网络（zombie farm）/ 僵尸机器 | "zombie farm"与"botnet"都指僵尸网络，首次出现加英文 |
| pay-per-send e-mail | 付费发送邮件 |  |
| micropayment | 小额支付 |  |
| POW token | POW 令牌 |  |

## 2. 经济与货币

| English | 中文 | 备注 |
| --- | --- | --- |
| money supply / total circulation / circulation | 货币供应量 / 总流通量 / 流通量 |  |
| inflation / deflation | 通货膨胀 / 通货紧缩 |  |
| fiat currency / fiat money | 法定货币 |  |
| central bank | 央行 |  |
| debase / debasement | 贬值 / 贬损 | "debase the currency"→"让货币贬值" |
| fractional reserve / reserve | 部分准备金 / 准备金 |  |
| credit bubble | 信贷泡沫 |  |
| seigniorage | 铸币税 |  |
| deflationary / inflationary | 通缩的 / 通胀的 |  |
| price / value / market price | 价格 / 价值 / 市场价格 |  |
| intrinsic value / fair value | 内在价值 / 公允价值 |  |
| exchange（交易平台） | 交易所 |  |
| market | 市场 |  |
| liquidity | 流动性 |  |
| volatility | 波动性 |  |
| speculator / speculation | 投机者 / 投机 |  |
| stock / shares of common stock / dividend | 股票 / 普通股股份 / 股息 |  |
| collectible / commodity | 收藏品 / 商品 |  |
| Ponzi scheme / pyramid scheme / bubble | 庞氏骗局 / 金字塔骗局 / 泡沫 |  |
| divisible / divisibility | 可分割的 / 可分割性 |  |
| lost coins / dying bitcoins | 丢失的币 / 消失的比特币 |  |
| free money / giveaway | 白送的钱 / 赠币 |  |
| reward points / donation tokens | 积分 / 捐赠代币 |  |
| vending machine | 自动售货机 |  |
|merchant / seller / buyer / consumer / payee / payer / recipient | 商家 / 卖家 / 买家 / 消费者 / 收款方 / 付款方 / 接收方 |  |
| price discovery | 价格发现 |  |

## 3. 软件与开发

| English | 中文 | 备注 |
| --- | --- | --- |
| release / released / announce | 发布 / 已发布 / 宣布 |  |
| version / upgrade / downgrade | 版本 / 升级 / 降级 |  |
| release notes | 发布说明 |  |
| alpha / beta / experimental | alpha / beta / 实验性的 |  |
| open source / source code / code | 开源 / 源代码 / 代码 |  |
| license / MIT / GPL / X11 / copyright | 许可证 / MIT / GPL / X11 / 版权 |  |
| SVN / git / revision / trunk / patch / diff | SVN / git / 修订版（rev）/ 主干 / 补丁 / diff | rev 号保留：rev 110 |
| compile / build / linker / compiler | 编译 / 构建 / 链接器 / 编译器 |  |
| bug / crash / exception / error / assertion / memory leak | bug / 崩溃 / 异常 / 错误 / 断言 / 内存泄漏 | "bug"保留英文，不用"缺陷""漏洞" |
| overflow / integer overflow | 溢出 / 整数溢出 |  |
| vulnerability / exploit / attack | 漏洞 / 利用 / 攻击 |  |
| debug.log / log file | `debug.log` / 日志文件 |  |
| thread / multi-threaded / multi-core / multi-processor | 线程 / 多线程 / 多核 / 多处理器 |  |
| CPU / GPU / video card / graphics card / SSE2 / OpenCL / CUDA | CPU / GPU / 显卡 / 显卡 / SSE2 / OpenCL / CUDA |  |
| hashmeter | Hashmeter | 原样 |
| daemon | 守护进程 |  |
| setup program / installer / installer package / DEB package | 安装程序 / 安装包 / DEB 包 |  |
| system tray / autostart / boot | 系统托盘 / 开机自启 / 启动 |  |
| UI / GUI / dialog / menu / tab / checkbox | UI（界面）/ GUI / 对话框 / 菜单 / 标签页 / 复选框 |  |
| wxWidgets / GTK / D language | wxWidgets / GTK / D 语言 |  |
| BDB / Berkeley DB / database | BDB / Berkeley DB / 数据库 |  |
| test network / testnet | 测试网络 / testnet |  |
| restart / reset / initialise / bootstrap | 重启 / 重置 / 初始化 / 引导启动 |  |
| free software | 自由软件 |  |
| volunteer / contributor / developer | 志愿者 / 贡献者 / 开发者 |  |
| whitepaper / paper / design paper / spec | 白皮书 / 论文 / 设计论文 / 规范说明书 | "the paper"→"论文" |
| section 8 / section 9 | 第 8 节 / 第 9 节 |  |
| implementation | 实现 |  |
|interface | 接口 |  |

## 4. 专名、人名与项目（原样保留）

Hal Finney、Ray Dillinger（Bear）、James A. Donald、John Levine、Dustin D. Trammell、Nicholas Bohm、Martti Malmi（sirius-m）、Laszlo（laszlo）、Gavin Andresen（Gavin / gavinandresen）、theymos、Mike Hearn、New Liberty Standard（NewLibertyStandard）、Martien van Steenbergen、Michel Bauwens、Wei Dai、Nick Szabo、David Chaum、Adam Back

实际出现在帖文中的论坛用户名（全部原样保留，注意大小写）：gavinandresen、knightmb、jgarzik、satoshi、theymos、sirius-m、madhatter2、madhatter、NewLibertyStandard、lachesis、tcatm、nelisky、BioMike、Sabunir、llama、Xunie、Cdecker、laszlo、davidonpda、aidos、bytemaster、Hal、SmokeTooMuch、DataWraith、dkaparis、Vasiliev、RHorning、BitLex、Olipro、Insti、FreeMoney、gridecon、Ground Loop、eurekafag、m0mchil、nanotube、soultcer、Suggester、Karmicads、molybdenum、db、bdonlan、hugolp、singpolyma、BlackEye、nimnul、sgtstein、impossible7、Red、Joozero、kosovito、trebronics、kencausey、ArtForz、jimbobway、mizerydearia、torservers、pavelo、teknohog、ShadowOfHarbringer、lzsaver、kiba、Odin、ByteCoin、creighto、DiabloD3、joe、da2ce7、witchspace

项目与产品：Bitcoin、bitcointalk、Bitcoin Talk、SourceForge、metzdowd、P2P Foundation、P2P Research list、Cryptography Mailing List、bitcoin-list、DigiCash、e-gold、Ripple、b-money、bit gold、RPOW、Hashcash、Napster、Gnutella、Tor / TOR、I2P、Wikileaks、Slashdot、Wikipedia、Freenet、Pecunix、Firefox、Windows、Linux、Ubuntu、Debian、Gentoo、FreeBSD、Mac OS X、Wine、GCC、MinGW、Visual Studio、wxWidgets、GTK、Crypto++ / CryptoPP、Boost、OpenSSL、Internet Explorer、Visa、PayPal、MasterCard

中本聪本人：Satoshi Nakamoto → 首次出现写"中本聪（Satoshi Nakamoto）"（标题除外）；签名行保留原文。

## 5. 固定译法：邮件主题

| English | 中文 |
| --- | --- |
| Bitcoin P2P e-cash paper | 比特币 P2P 电子现金论文 |
| Bitcoin v0.1 released | Bitcoin v0.1 发布 |
| [bitcoin-list] Welcome | [bitcoin-list] 欢迎 |
| [bitcoin-list] Bitcoin v0.1.2 now available | [bitcoin-list] Bitcoin v0.1.2 现已可用 |
| [bitcoin-list] Bitcoin v0.1 Alpha release notes | [bitcoin-list] Bitcoin v0.1 Alpha 版发布说明 |
| [bitcoin-list] Bitcoin v0.1.3 | [bitcoin-list] Bitcoin v0.1.3 |
| [bitcoin-list] Problems | [bitcoin-list] 一些问题 |
| [bitcoin-list] Bitcoin v0.1.5 released | [bitcoin-list] Bitcoin v0.1.5 发布 |
| [bitcoin-list] Does Bitcoin Crash in Windows? | [bitcoin-list] Bitcoin 在 Windows 下会崩溃吗？ |
| [bitcoin-list] Bitcoin 0.2 released | [bitcoin-list] Bitcoin 0.2 发布 |
| [bitcoin-list] Bitcoin 0.3 released! | [bitcoin-list] Bitcoin 0.3 发布！ |
| [bitcoin-list] Alert: upgrade to bitcoin 0.3.6 | [bitcoin-list] 警报：请升级到 bitcoin 0.3.6 |
| [bitcoin-list] ALERT - we are investigating a problem | [bitcoin-list] 警报——我们正在调查一个问题 |
| [bitcoin-list] Bitcoin 0.3.18 is released | [bitcoin-list] Bitcoin 0.3.18 已发布 |
| [bitcoin-list] Bitcoin 0.3.19 is released | [bitcoin-list] Bitcoin 0.3.19 已发布 |
| [p2p-research] Bitcoin open source implementation of P2P currency | [p2p-research] Bitcoin：P2P 货币的开源实现 |
| [p2p-research] Bitcoin P2P e-currency v0.1 released | [p2p-research] Bitcoin P2P 电子货币 v0.1 发布 |

以 `Re: ` 开头的主题在前面加"回复："，其余照表：`Re: [bitcoin-list] Bitcoin v0.1.5 released` → `回复：[bitcoin-list] Bitcoin v0.1.5 发布`。

## 6. 固定译法：常见论坛线程标题

| English | 中文 |
| --- | --- |
| Welcome to the new Bitcoin forum! | 欢迎来到新的 Bitcoin 论坛！ |
| Repost: Bitcoin Maturation | 转载：比特币的成熟期 |
| Repost: Request: Make this anonymous? | 转载：请求：能让它匿名吗？ |
| Repost: How anonymous are bitcoins? | 转载：比特币有多匿名？ |
| Repost: Linux/UNIX compile | 转载：Linux/UNIX 下编译 |
| A few suggestions | 几点建议 |
| Questions about Bitcoin | 关于 Bitcoin 的几个问题 |
| 64bit support | 64 位支持 |
| TOR and I2P | TOR 与 I2P |
| Bitcoin crash when sending coins | 发送比特币时 Bitcoin 崩溃 |
| Payment server | 支付服务器 |
| Questions about Addresses | 关于地址的几个问题 |
| Proof-of-work difficulty increasing | 工作量证明难度在上升 |
| How divisible are bitcoins and other market/economic questions | 比特币能分割到多小，以及其他市场 / 经济问题 |
| Make your "we accept Bitcoin" logo | 制作你的"我们接受 Bitcoin"标志 |
| Bitcoin client and website translation | Bitcoin 客户端与网站翻译 |
| Simple to implement feature requests | 几个容易实现的功能请求 |
| DEB Package? | DEB 包？ |
| What's with this odd generation? | 这奇怪的生成是怎么回事？ |
| Setting up multiple bitcoin machines behind NAT | 在 NAT 后面架设多台比特币机器 |
| Number of connections | 连接数 |
| Post your static IP | 请留下你的固定 IP |
| Current Bitcoin economic model is unsustainable | 当前的比特币经济模型不可持续 |
| UI improvements | UI 改进 |
| Bitcoin Address Collisions | 比特币地址碰撞 |
| Command Line and JSON-RPC | 命令行与 JSON-RPC |
| URI-scheme for bitcoin | 比特币的 URI 方案 |
| New icon/logo | 新图标 / 标志 |
| Money Transfer Regulations | 资金转账监管 |
| On IRC bootstrapping | 关于 IRC 引导 |
| Exchange Methods | 兑换方式 |
| Website translations | 网站翻译 |
| JSON-RPC programming tips using labels | 用标签进行 JSON-RPC 编程的技巧 |
| Tracing a coin's lineage | 追溯一枚币的流转脉络 |
| CLI bitcoin generation | 用命令行生成比特币 |
| Share database blocks ? | 共享数据库区块？ |
| What is the incentive to collect transactions? | 收集交易的激励是什么？ |
| Transactions and Scripts | 交易与脚本 |
| Dying bitcoins | 正在消亡的比特币 |
| 0.3 almost ready -- please test the Mac version! | 0.3 即将就绪——请帮忙测试 Mac 版本！ |
| Bitcoin Faucet changes | 比特币水龙头（Faucet）的变动 |
| IPv6, headless client, and more | IPv6、无界面客户端等 |
| Major Meltdown | 大崩溃 |
| Slashdot Submission for 1.0 | 提交到 Slashdot 的 1.0 版本 |
| Bitcoin 0.3 released! | Bitcoin 0.3 发布！ |
| Anonymity | 匿名性 |
| Overflow bug SERIOUS | 溢出 bug，严重 |
| Automatic block validation | 自动区块验证 |
| Checking the block chain on load | 加载时检查区块链 |
| checkpointing the block chain | 为区块链设置检查点 |
| Difficulty: More nodes active, or faster nodes? | 难度：是活跃节点更多了，还是节点更快了？ |
| Hypothetical question on lost coins / transfers | 关于丢失的币 / 转账的假设性问题 |
| Development of alert system | 警报系统的开发 |
| auto backing up of wallet.dat | 自动备份 wallet.dat |
| Bitcoins are most like shares of common stock | 比特币最像普通股股份 |
| Bitcoin does NOT violate Mises' Regression Theorem | 比特币并不违反米塞斯的回归定理 |
| Always pay transaction fee? | 总是要付交易费吗？ |
| Auto-detect for 128-bit 4-way SSE2 | 自动检测 128 位 4 路 SSE2 |
| Switch to GPL | 改用 GPL |
| The case for removing IP transactions | 理由：移除 IP 交易 |
| Message Encryption as a built-in feature? | 把消息加密做成内置功能？ |
| How divisible are bitcoins - the technical side | 比特币能分割到多小——技术层面 |
| How To Make a Distributed BitCoin Escrow Service | 如何做一个分布式的 Bitcoin 托管服务 |
| I broke my wallet, sends never confirm now. | 我把钱包搞坏了，现在发出去的交易永远不被确认 |
| Prioritized transactions, and tx fees | 优先处理的交易与交易费 |
| Version 0.3.13, please upgrade | 0.3.13 版本，请升级 |
| [PATCH] increase block size limit | [补丁] 提高区块大小上限 |
| How to overthrow the GPU Oligarchs | 如何推翻 GPU 寡头 |
| The Niche List | 细分应用场景清单 |
| Key pool feature for safer wallet backup | 用于更安全备份钱包的密钥池功能 |
| Suggestion: Allow short messages to be sent together with bitcoins ? | 建议：允许在发送比特币时附带短消息？ |
| Multiple Wallets, one computer | 一台电脑，多个钱包 |
| Need OP_BLOCKNUMBER to allow "time" limited transactions | 需要 OP_BLOCKNUMBER 来支持带"时间"限制的交易 |
| Transaction / spam flood attack currently under way | 正在进行的交易 / 垃圾信息泛洪攻击 |
| OpenCL miner for the masses | 面向大众的 OpenCL 矿工 |
| New getwork | 新的 getwork |
| RFC: ship block chain 1-74000 with release tarballs? | RFC：随发行包一起分发第 1-74000 号区块链？ |
| New demonstration CPU miner available | 新的演示版 CPU 矿工已可用 |
| Cooperative mining | 合作挖矿 |
| Wikileaks contact info? | Wikileaks 的联系方式？ |
| JSON-RPC method idea: list transactions newer than a given txid | JSON-RPC 方法设想：列出晚于某个 txid 的交易 |
| BitDNS and Generalizing Bitcoin | BitDNS 与比特币的泛化 |
| Accounts example code | 账户功能示例代码 |
| Bitcoin and buffer overflow attacks | 比特币与缓冲区溢出攻击 |
| PC World Article on Bitcoin | 《PC World》关于 Bitcoin 的文章 |
| Added some DoS limits, removed safe mode (0.3.19) | 增加了一些 DoS 限制，移除了安全模式（0.3.19） |

其余标题按第 5 节的规则自由翻译。
