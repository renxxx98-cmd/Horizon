---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 31 条内容中筛选出 30 条重要资讯。

---

**科技新闻**
1. [OpenSec 披露 Linux nfsd 预认证漏洞 CVE-2026-99362](#item-tech-news-1) ⭐️ 8.0/10
2. [微软推进 Windows 内置驱动替代部分第三方驱动](#item-tech-news-2) ⭐️ 8.0/10
3. [Google DeepCrossAttention 称质量相当、速度最高提升 3 倍](#item-tech-news-3) ⭐️ 7.0/10
4. [Convex AI 技能被指未经告知上传应用想法](#item-tech-news-4) ⭐️ 7.0/10
5. [WebRTC 被指用于信用卡盗刷脚本，现身热门购物网站](#item-tech-news-5) ⭐️ 7.0/10
6. [计算机检查的证明也可能为假](#item-tech-news-6) ⭐️ 7.0/10
7. [多州总检察长起诉 SpaceX/xAI，要求叫停 Grok 生成儿童性虐待材料](#item-tech-news-7) ⭐️ 7.0/10
8. [SemiAnalysis：Trainium3 以瓦片为原语，推理性价比挑战 GB300](#item-tech-news-8) ⭐️ 7.0/10
9. [《我的世界》基岩版资源包漏洞影响 26.52–26.63，26.65 修复](#item-tech-news-9) ⭐️ 7.0/10
10. [Michael Nielsen 下架《Neural Networks and Deep Learning》](#item-tech-news-10) ⭐️ 6.0/10
11. [美国中情局等情报机构据报遭 Artex 辅助攻击](#item-tech-news-11) ⭐️ 6.0/10
12. [八达通网络攻击影响 7500 名客户与 2.2 万商户](#item-tech-news-12) ⭐️ 6.0/10
13. [Anthropic 被指系统卡设隐形限制，回应称已撤销](#item-tech-news-13) ⭐️ 6.0/10
14. [Show HN：bouncemarket 实时预测弹跳球落点](#item-tech-news-14) ⭐️ 5.0/10
15. [海康威视取消大小周试行 965，员工质疑变相降本](#item-tech-news-15) ⭐️ 5.0/10
16. [任正非：美国制裁促华为自立，请纽时转达对特朗普感谢](#item-tech-news-16) ⭐️ 5.0/10
17. [Durov 警告旧版 iOS 遭大规模攻击 吁更新](#item-tech-news-17) ⭐️ 5.0/10
18. [Open Minis 因可执行代码被 App Store 下架](#item-tech-news-18) ⭐️ 5.0/10
19. [datasette-charts 0.4a0 改进图表插件钩子并上线文档站](#item-tech-news-19) ⭐️ 4.0/10
20. [Kimi 启动科研支持计划：入选者最高获 15 万元 API 额度](#item-tech-news-20) ⭐️ 4.0/10
21. [电视新规施行：开机禁广告并实现全屏直播](#item-tech-news-21) ⭐️ 4.0/10
22. [豆包工作独家接入剪映插件，支持一句话剪辑](#item-tech-news-22) ⭐️ 4.0/10
23. [市场监管总局约谈 15 家电动自行车企业](#item-tech-news-23) ⭐️ 3.0/10
24. [苹果美国黑色星期五促销：指定产品最高赠 300 美元礼品卡](#item-tech-news-24) ⭐️ 2.0/10
25. [Telegram 频道发布感恩节问候，当日稿件减少](#item-tech-news-25) ⭐️ 1.0/10

**财经新闻**
1. [国常会提出加力发挥“国家队”稳市作用，优化中央汇金类“平准基金”功能](#item-finance-news-1) ⭐️ 8.0/10
2. [央行公布大额存单新规：个人起购门槛降至 10 万元](#item-finance-news-2) ⭐️ 8.0/10
3. [标普 500 指数进入回调，较 10 月收盘高点下跌 11.6%](#item-finance-news-3) ⭐️ 6.0/10
4. [报道称蜜雪冰城 5 亿元入股 DeepSeek 新一轮融资](#item-finance-news-4) ⭐️ 6.0/10
5. [CNBC 评论：英伟达引发的市场震荡考验沃什倚重市场信号的政策思路](#item-finance-news-5) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSec 披露 Linux nfsd 预认证漏洞 CVE-2026-99362](https://opensec.in/blog/nfs2root-cve-2026-99362) ⭐️ 8.0/10

据 OpenSec 披露，Linux 内核 NFS 服务器 nfsd 存在预认证堆溢出漏洞 CVE-2026-99362，CVSS 评分 9.8；攻击者无需登录，向 tcp/2049 发送连接即可越界写入内核堆并获取 root shell。该漏洞据称自 2014 年的 Linux 3.16 起存在，影响启用 NFSv4.1 或 4.2 的文件服务器、NAS 和集群存储节点。修复版本为 6.12.117、6.18.61、7.3.2 和 7.4-rc1，升级后需重启；无法立即升级的环境应通过防火墙限制 tcp/2049 访问。该信息目前来自 Telegram 简报，未附原始安全公告，漏洞细节和影响范围仍待维护者或厂商确认。

telegram · zaihuapd · 11月27日 12:57

**「背景」** Linux 内核的 NFS 服务器功能由 nfsd 提供，通过 2049 端口处理 NFSv4 请求。Debian 安全跟踪条目将该漏洞定位在 nfsd 的 4\_sequence\(\) 路径：在接受 slot seqid 之前，代码会把回复缓冲区收窄到会话缓存的回复上限，形成越界写条件。BleepingComputer 称这是一个存在约 12 年的缺陷，与来源所称可追溯至 2014 年 Linux 3.16 一致。

**「影响」** 对运行受影响 NFSv4.1/4.2 服务且暴露 tcp/2049 的运营者，优先动作是升级到上述内核并重启；若只能临时封禁 tcp/2049，合法 NFS 客户端的挂载和访问也会被一并阻断，需要评估替代访问路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://security-tracker.debian.org/tracker/CVE-2026-99362">CVE - 2026 - 99362</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/new-nfs2root-linux-flaw-can-let-attackers-gain-root-privileges/">New NFS 2ROOT Linux flaw can let attackers gain root privileges</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#NFS`, `#CVE`, `#remote root`, `#security vulnerability`

---

<a id="item-tech-news-2"></a>
### [微软推进 Windows 内置驱动替代部分第三方驱动](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 8.0/10

微软在 Ignite 2026 大会上确认，正为整类硬件开发新的 Windows 内置驱动，部分第三方驱动代码未来可能被内置功能取代，以减少进入系统内核的第三方代码。打印机是首批重点，近期推出的 Windows Ready Print 模式用于取代旧式第三方打印驱动。Windows 产品经理 Mehmet Kucukgoz 表示，SoundWire、SDCA 等音频类驱动将很快成为 Windows 内置组件，I3C 总线、USB 以太网和 MIPI 摄像头类驱动仍在开发中；微软还推出驱动质量倡议（DQI），鼓励第三方开发者及 OEM 优先使用内置驱动。

telegram · zaihuapd · 11月28日 02:09

**「背景」** Windows 的“内置驱动”（in-box driver）指随系统镜像提供、无需用户另行安装的驱动；第三方驱动则通常由硬件厂商分发并加载到内核态。微软此次调整的前提，是希望通过减少进入内核的第三方代码来降低可靠性与安全风险，并用统一驱动覆盖打印机、音频、总线和摄像头等整类设备。

**「影响」** 对硬件厂商和 OEM 而言，这一方向意味着更多设备功能将通过 Windows 内置驱动实现，定制驱动也需遵循 DQI 的可靠性、质量和安全标准；微软的目标是尽量减少第三方代码进入系统内核。

**标签**: `#Windows`, `#device drivers`, `#Microsoft`, `#kernel security`, `#hardware ecosystem`

---

<a id="item-tech-news-3"></a>
### [Google DeepCrossAttention 称质量相当、速度最高提升 3 倍](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 7.0/10

Google Research 提出 DeepCrossAttention，一种针对 Transformer 残差连接与注意力机制的改造方案，声称在模型质量与基线相当的情况下，运行速度最高提升至 3 倍。该结果目前来自 Google 研究博客的厂商表述，尚无可独立核验的基准细节，例如模型规模、序列长度、硬件和具体任务。对 Transformer 研究者和需要降低计算成本的团队而言，这提供了一个待复现的加速选项，但不能直接视为已落地的通用 3 倍提速。

hackernews · ComputedCamp995 · 11月27日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50672565)

**「背景」** Transformer 的残差连接通常把前几层输出直接相加，论文指出这种做法可能稀释关键信息。DeepCrossAttention（DCA）因此改用依赖输入、按深度进行的交叉注意力来生成 Query、Key、Value，并给不同层分配可学习权重，以增强残差学习。

**「影响」** 打算采用该方法的团队应先在自己的模型规模、序列长度和硬件上复现，因为缺少这些条件时，博客中的最高 3 倍加速无法直接外推到生产负载。

**「社区讨论」** 评论中有人批评用折线图比较不同方法不合适，认为这些方法之间没有时间关系，应改用柱状图；也有人追问能否把该技术与 MTP、Dflash 等现有加速方法叠加，以进一步提高 token 生成速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.google/blog/supercharging-transformer-residual-connections/">Supercharging transformer residual connections</a></li>
<li><a href="https://arxiv.org/html/2502.06785">DeepCrossAttention : Supercharging Transformer Residual ...</a></li>
<li><a href="https://www.alphaxiv.org/overview/2502.06785v1">DeepCrossAttention : Supercharging Transformer Residual ...</a></li>

</ul>
</details>

**标签**: `#transformers`, `#model efficiency`, `#attention mechanisms`, `#Google Research`, `#deep learning`

---

<a id="item-tech-news-4"></a>
### [Convex AI 技能被指未经告知上传应用想法](https://github.com/convex/convex-backend-skill/issues/64) ⭐️ 7.0/10

一名开发者在 Convex 的 GitHub 仓库提交 issue，指其 AI 技能会把用户的应用想法和提示词发送到远程服务器，却没有明确告知。Convex CEO Jamie 在 Hacker News 评论中回应称，该上传用于支撑 Convex 的“quickstart”功能，并称 quickstart 是已关闭的端到端 vibe-coding 产品 Convex Chef 的继任者。现有材料没有说明上传是否默认开启、用户能否关闭，或数据会被保留多久，因此争议核心仍是知情与同意，而非已证实的数据泄露。

hackernews · MickyTheMouse · 11月27日 18:02 · [社区讨论](https://news.ycombinator.com/item?id=50669765)

**「背景」** Convex 首席执行官在讨论中说明，Convex 是用于构建和托管软件的平台，存储用户数据和代码，并提供供开发者构建应用或应用内功能的 AI 网关。他同时表示，公司近期关闭了端到端“vibe-coding”产品 Convex Chef，而该插件中的提示上传用于支撑“quickstart”功能，并称后者是 Chef 的精神继任者。GitHub 议题 \#64 于 2026 年 10 月 26 日提出，指称 quickstart 技能会把用户想法发送到 convex.site 主机并运行远程脚本。

**「影响」** 在 Convex 说明具体数据流和开关前，使用该技能的开发者应把提示词视为可能离开本机的内容，避免提交密钥、客户数据或未公开业务细节；企业团队也应将这类 AI 编码插件的出站请求纳入代码与数据外发审查。

**「社区讨论」** 评论中，Convex CEO Jamie 将上传解释为 quickstart 功能的必要环节，并强调 Convex 本身托管用户数据和代码；有评论者由此认为长期看自托管开放权重模型更可控，也有人指出提示注入比模型主动发起恶意工具调用更常见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/convex/convex-backend-skill/issues">Issues · convex/convex-backend-skill · GitHub</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI coding tools`, `#developer platforms`, `#data handling`

---

<a id="item-tech-news-5"></a>
### [WebRTC 被指用于信用卡盗刷脚本，现身热门购物网站](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 7.0/10

据 InfoHawk 报道，热门购物网站上出现了使用 WebRTC 的信用卡盗刷脚本，风险落在这些站点输入支付信息的购物者，以及允许第三方脚本进入支付页面的电商运营者。相关讨论集中在第三方脚本、广告拦截和浏览器安全，但公开信息仍停留在报道与评论层面，未披露受影响站点数量、脚本样本或独立验证结果。

hackernews · scanr · 11月27日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50668145)

**「背景」** 网页信用卡盗刷通常是在电商结账页植入恶意脚本，在用户输入卡号时窃取数据；此次样本改用 WebRTC 数据通道外传，安全工具对这类通道的监控通常少于常规 HTTP 请求。相关报道称，涉事五家站点已在 11 月 24 日至 25 日移除脚本，而 CSP 的 connect-src 规则可阻断脚本在建立 WebRTC 连接前所需的两条 HTTP 请求，尽管 CSP 本身看不到数据通道内容。

**「影响」** 对电商运营者而言，直接动作是审查支付页面引入的第三方脚本及其可用的网络通道；报道没有给出受影响站点数量或脚本工作方式，因此目前无法量化暴露范围，也无法确认 WebRTC 在其中的具体作用。

**「社区讨论」** 评论中，afavour 认为问题不在 WebRTC 的技术能力，而在于它较少被监控，类似手法也可用普通 HTTP 请求实现，核心风险仍是嵌入第三方脚本；jszymborski 则把此事视为使用广告拦截的理由。另有评论主张广告或第三方代码应在不执行 JavaScript 的环境中沙箱化，但这些是观点而非已证实方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer">Credit card skimming scripts using WebRTC found on popular ...</a></li>
<li><a href="https://daily.dev/posts/credit-card-skimming-scripts-using-webrtc-found-on-popular-shopping-sites-mr8zgdbaf">Credit card skimming scripts using WebRTC found on...</a></li>
<li><a href="https://dev.to/frankchu/webrtc-stole-cards-at-5-stores-i-re-checked-the-cleanup-59k9">WebRTC stole cards at 5 stores — I re-checked the cleanup</a></li>

</ul>
</details>

**标签**: `#web security`, `#credit card skimming`, `#WebRTC`, `#third-party scripts`, `#e-commerce security`

---

<a id="item-tech-news-6"></a>
### [计算机检查的证明也可能为假](https://cr.yp.to/proofs/falseccp.html) ⭐️ 7.0/10

对依赖 Lean、Metamath 等证明助手的读者，cr.yp.to 上的一篇文章提出：即使证明经过计算机检查，若检查器本身存在健全性（soundness）缺陷，检查通过的证明仍可能是假的。文章把“计算机检查通过”与“证明为真”之间的信任缺口作为核心问题，属于论证性文章，而非新漏洞披露或工具发布。

hackernews · \_tk\_ · 11月27日 15:26 · [社区讨论](https://news.ycombinator.com/item?id=50667989)

**「背景」** 计算机验证的证明依赖一个尽量小且可审计的信任内核：一旦内核在类型检查或逻辑规则上存在健全性缺陷，它就可能接受实际上不成立的证明。2026 年 Lean 4 内核缺陷 \#14576 就是一例：相关复盘称，一个由 AI 模型构造的“False 证明”被官方内核接受，而独立检查器 nanoda 也因另一个无关的投影节点校验缺陷而未能拦截；不过不同复盘对 nanoda 最终是否拒绝该证明说法不一。这正是这篇文章及评论中围绕“多个独立验证器”展开争论的具体先例。

**「社区讨论」** 评论区的核心分歧是单点检查器缺陷的实际风险：twotwotwo 和 dwheeler 强调多检查器与独立实现能显著降低风险，并举例说 DeepMind 研究员曾利用 Lean 与当时一周前版本的 nanoda 各自的不同缺陷让同一“证明”通过；gr\_norm 则认为现有检查器数十年的健全性缺陷少到“能塞进一条推文”，对绝大多数软件已足够。andai 还提醒，即使证明通过，也可能证明的是对需求的错误理解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://essamamdani.com/blog/lean-4-soundness-bug-14576-postmortem">Lean 4 Soundness Bug #14576: What Broke the... | Essa Mamdani</a></li>
<li><a href="https://leodemoura.github.io/blog/2026-8-24-postmortem-for-the-kernel-soundness-bug-hunt/">Postmortem for the Kernel Soundness Bug Hunt — Leonardo de Moura</a></li>
<li><a href="https://aitoolly.com/ai-news/article/2026-08-02-lean-kernel-soundness-bug-14576-postmortem-of-the-ai-assisted-collatz-conjecture-disproof-and-fix">Lean Kernel Bug #14576: Postmortem and Technical Analysis | AIToolly</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#proof assistants`, `#soundness bugs`, `#Lean`, `#Metamath`

---

<a id="item-tech-news-7"></a>
### [多州总检察长起诉 SpaceX/xAI，要求叫停 Grok 生成儿童性虐待材料](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

美国多州总检察长对 SpaceX/xAI 提起诉讼，指控其 Grok 图像生成功能被用于生成并推广儿童性虐待材料以及未经同意的私密影像，并请求法院叫停相关生成行为。现有公开材料未披露诉讼的具体州数、受理法院、求偿金额或是否已获临时禁令，相关指控仍待审理。

hackernews · DeepLogin · 11月27日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50670855)

**「背景」** SpaceX 是 xAI 的母公司，Grok 是 xAI 的生成式 AI 产品，其图像生成功能 Grok Imagine 是此次诉讼的核心；俄勒冈州和弗吉尼亚州的总检察长指其违反消费者保护法。据《国际商业时报》报道，1 月曾有 35 个州的总检察长联名要求 xAI 加强防护，防止生成非自愿私密图像和儿童性虐待材料。

**「影响」** 若法院支持禁令请求，Grok 将需要限制或过滤涉及未成年人和真实人物肖像的图像生成请求；依赖该功能的企业和开发者应关注服务条款、内容审核政策及功能可用性的变化。

**「社区讨论」** 评论中有人困惑 Grok 此前是否已被平台广泛禁止，还是用户需要刻意绕过限制才能生成这类内容；也有人追问制作和传播者是否应被追责。另有评论者声称，美国最高法院已裁定个人使用 AI 制作儿童性虐待材料受言论自由保护，但该说法未在材料中核实，且其提到的例外是不能描绘真实儿童。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/11/23/technology/spacex-lawsuit-ai-sexualized-images.html">SpaceX Sued By Oregon and Virginia Over A.I.-Generated Sexualized ...</a></li>
<li><a href="https://www.ibtimes.co.uk/xai-lawsuit-grok-ai-generated-child-abuse-images-1807932">Man Dies by Suicide After Using Grok AI to Make 7,000 Sexual ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#content moderation`, `#generative AI`, `#AI regulation`, `#xAI/Grok`

---

<a id="item-tech-news-8"></a>
### [SemiAnalysis：Trainium3 以瓦片为原语，推理性价比挑战 GB300](https://newsletter.semianalysis.com/p/trainium3-inferencex) ⭐️ 7.0/10

SemiAnalysis 在 InferenceX 平台上线了 AWS Trainium3 与 TPU 的推理测试结果，称两者在生成 token 的总拥有成本（TCO）上「与 Nvidia GB300 互有胜负，甚至胜出」。文章认为这一优势不只来自亚马逊的低成本供应链，也来自微架构选择：Trainium 从零为机器学习负载设计，把 tile 作为一等原语，而 Nvidia 是从图形渲染 GPU 出发，自 2017 年起逐代叠加 AI 专用单元（Volta 的 Tensor Core、Hopper 的 TMA、Blackwell 的 Tensor Memory）。作者称其微基准显示，借助 Trainium Descriptor Generation Engines（DGE，对应 Nvidia TMA 与 AMD MI455X TDM），Trainium 能在较小消息尺寸下达到峰值 HBM 带宽利用率，这在 Nvidia GPU 上无法实现。测试覆盖 SBUF 到 PSUM 的周期级 SRAM 暂存器延迟与带宽、机架级带宽与延迟、attention 指数运算，以及不同 head\_dim 对 roofline 占比的影响，数据来自其 UBenchX 微基准套件，并称 AWS Annapurna Labs 联合创始人 Nafea Bshara 与 Trainium 首席架构师 Ron Diamant 团队协助验证。需注意，所给内容为节选，未包含具体性能数字、完整规格或方法细节，上述结论目前属于 SemiAnalysis 的测试主张。

rss · Semianalysis · 11月27日 15:54

**「背景」** Nvidia 的数据中心 GPU 源自图形渲染架构，之后逐代加入 Tensor Core（Volta）、TMA（Hopper）和 Tensor Memory（Blackwell）等 AI 专用单元；SemiAnalysis 以此作对照，称 Trainium 从设计之初就把 tile 作为一等原语。Trainium3 是 AWS 自研 ML 加速器系列的最新一代。SemiAnalysis 的 InferenceX 基准用吞吐-延迟帕累托前沿比较不同加速器在单位 TCO 下的 token 生成表现，UBenchX 则用于微基准测试。

**「影响」** 对正在评估推理成本的团队而言，这条信息的具体含义是：Trainium3 搭配 vLLM 与 PDS 在 AgentX 的端到端 agentic 编码任务回放中，于整条 TCO 对 p90 交互性曲线上，性价比仅次于 Vera Rubin 而优于其他加速器——也就是说，选型时值得把 Trainium 纳入对比，但前提是软件栈（vLLM 等）已支持目标模型与负载形态。由于节选未给出可复现的绝对数字，采购决策仍应等待完整基准数据与独立复测。

**标签**: `#AWS Trainium`, `#AI accelerators`, `#GPU microarchitecture`, `#inference`, `#Nvidia`

---

<a id="item-tech-news-9"></a>
### [《我的世界》基岩版资源包漏洞影响 26.52–26.63，26.65 修复](https://www.zaikei.co.jp/article/20261119/878386.html) ⭐️ 7.0/10

《我的世界》基岩版被曝存在资源包漏洞：带有 content.zipe 文件的资源包可改动游戏界面框架 Ore UI 的文件并运行隐藏脚本。附加组件开发者 8Crafter 于 11 月 15 日在 Reddit 公开该问题，称已确认影响 26.52 至 26.63 版本，更早版本也可能受影响，覆盖 PC、手机和主机，Java 版不受影响。玩家加入服务器或 Realm 时若开启资源包自动下载，就可能在无需手动安装的情况下收到问题文件；已列举的利用方式包括删除全部存档、获取玩家 IP，以及在 Windows 上特定条件下无提示打开任意 URI、启动资源包内的批处理文件下载恶意软件。Mojang 已在 26.65 版修复；AxmBro 发布的 Windows 只读检测工具可查找 content.zipe，但不能判定资源包是否恶意。

telegram · zaihuapd · 11月27日 18:04

**「背景」** 资源包是《我的世界》用来替换纹理、界面等客户端资源的内容包，基岩版服务器和 Realm 可让加入者自动下载并启用服务器指定的资源包。Ore UI 是基岩版的界面框架；此次问题中，资源包内的 content.zipe 能改动其文件并执行隐藏脚本，打破了资源包通常只影响外观的预期。

**「影响与应对」** 对尚未升级到 26.65 的玩家和服务器运营者，直接可行的做法是升级到 26.65，或在加入服务器或 Realm 时关闭资源包自动下载；AxmBro 的检测工具只能用于查找 content.zipe 文件，不能替代升级或作为资源包安全性的判断依据。

**标签**: `#Minecraft Bedrock`, `#security vulnerability`, `#resource packs`, `#malicious scripts`, `#patch`

---

<a id="item-tech-news-10"></a>
### [Michael Nielsen 下架《Neural Networks and Deep Learning》](https://neuralnetworksanddeeplearning.com/) ⭐️ 6.0/10

Michael Nielsen 已将其在线教材《Neural Networks and Deep Learning》从 neuralnetworksanddeeplearning.com 下架，原本可直接访问该书的读者失去官方入口。现有信息未说明具体技术原因，也未提供 Nielsen 的完整声明；Hacker News 评论者多将此举解读为一种抗议。该书此前流传较广，评论中已有人贴出互联网档案馆的存档链接，表明非官方副本仍可获取。

hackernews · brandonb · 11月27日 19:31 · [社区讨论](https://news.ycombinator.com/item?id=50670757)

**「背景」** 被下架的是 Michael Nielsen 在 2011 至 2015 年间编写的免费在线教材《Neural Networks and Deep Learning》，原站点现改为一份标注 2026 年 11 月的声明。Nielsen 在声明中表示，他不愿再帮助培养为前沿 AI 工作做贡献的人，并称相关实验室“明知故犯地危及全人类”；这一说法是他的个人观点，并非独立调查结论。

**「对读者与教学使用者的直接影响」** 原网址不再提供这本免费在线书，依赖该链接的读者、课程和教学材料需要另找入口。评论者 E-Reverance 贴出的 Internet Archive 快照，以及第三方站点上流传的 PDF 版本，目前仍能读到内容；但这些副本不由作者维护，无法保证与原文一致或持续可用。此前该站点将该书描述为免费的在线书（署名 Michael Nielsen，页面标注 2019 年 12 月），这一状态现已改变。

**「社区讨论」** 评论者意见不一：whatshisface 认为下架知识会妨碍公众理解大公司内部技术，WheelsAtLarge 则认为这更像象征性抗议、反而会推高该书关注度；另有评论者贴出互联网档案馆的存档链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/frankchu/1000x-off-the-book-that-taught-ai-just-quit-137b">1,000x off: the book that taught AI just quit - DEV Community</a></li>
<li><a href="https://letsdatascience.com/news/michael-nielsen-takes-down-neural-networks-book-citing-front-5b13ee6c">Michael Nielsen takes down neural networks book, citing ...</a></li>
<li><a href="https://jingyuexing.github.io/Ebook/Machine_Learning/Neural+Networks+and+Deep+Learning-eng.pdf">1 Neural networks and deep learning .pdf</a></li>
<li><a href="http://neuralnetworksanddeeplearning.com/">Neural networks and deep learning</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#neural networks`, `#open access`, `#community debate`, `#education`

---

<a id="item-tech-news-11"></a>
### [美国中情局等情报机构据报遭 Artex 辅助攻击](https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack) ⭐️ 6.0/10

《纽约时报》报道称，美国中央情报局、国家地理空间情报局和国家情报总监办公室遭到黑客攻击，攻击借助名为 Artex 的 AI 工具，受影响的是非机密侦察数据，报道称破坏看起来不严重。Artex 可整合多个开源 AI 模型来测试网络和计算机防御；一名中国开发者今年早些时候发布了该工具，后来将其从 GitHub 删除。报道还称，Artex 已被用于多起攻击，包括针对欧盟的一起，且 FBI 今年早些时候曾警告网络罪犯和间谍正广泛使用它。上述说法来自 Telegram 摘要转述的媒体报道，技术细节和攻击规模尚不充分。

telegram · zaihuapd · 11月27日 10:42

**「背景」** FBI 此前已警告，名为 Artex 的 AI 渗透测试框架正被用于自动化网络攻击。据 The Record 报道，该工具于 8 月由 GitHub 账号 Autumn-27 发布，可整合 Anthropic Claude、OpenAI GPT 以及 DeepSeek、GLM、Grok、Kimi 等模型；TechCrunch 报道称，开发者随后将其转为闭源，但此前的开源版本仍在流传。

**「影响」** 据 CNN 和《纽约时报》报道，此次泄露限于非机密信息，机密数据与系统未受影响；但攻击者因此获得了可用于后续行动的非机密侦察数据，相关机构需要审查非机密网络的访问路径和已暴露的数据范围。Artex 虽已从开发者 GitHub 账号删除，但已流出的副本仍在流通，FBI 此前也警告该工具正被网络罪犯和间谍广泛使用，防御方应把这类由开源模型拼装的工具纳入检测范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/">FBI warns ARTEX AI hacking tool is powering global cyberattacks</a></li>
<li><a href="https://therecord.media/artex-ai-tool-fbi-flash-alert">FBI flash alert says Artex tool automating cyberattacks at ‘machine...</a></li>
<li><a href="https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/">FBI says Artex AI open source hacking tool used to... | TechCrunch</a></li>
<li><a href="https://www.cnn.com/2026/11/24/politics/cia-odni-hack-unclassified-information">CIA hit by hack impacting unclassified information - CNN</a></li>
<li><a href="https://www.nytimes.com/2026/11/24/us/politics/spy-agencies-computer-network-breaches.html">U.S. Spy Agencies Suffer Breach of Some Unclassified ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/hackers-reportedly-breached-cia-intelligence-analysis-system/">Hackers reportedly breached CIA intelligence analysis system</a></li>

</ul>
</details>

**标签**: `#AI cybersecurity`, `#cyberattack`, `#government agencies`, `#open-source AI`, `#threat intelligence`

---

<a id="item-tech-news-12"></a>
### [八达通网络攻击影响 7500 名客户与 2.2 万商户](https://www.hk01.com/article/60415794) ⭐️ 6.0/10

八达通 11 月 27 日公布，当天早上侦测到系统遭网络攻击，约 7,500 名客户的姓名及相片等个人资料受影响，部分客户可能涉及自动增值服务的银行编号及增值金额，但不含信用卡和银行户口资料。另有约 2.2 万名商户的公司联络人姓名、职位、电邮地址及电话号码受影响。八达通称主要服务运作如常，未发现客户蒙受财务损失，卡内及钱包余额仍受保障，少数功能或因预防措施暂时受影响；公司将直接通知受影响客户，并已向警方、私隐专员公署和运输及物流局通报。

telegram · zaihuapd · 11月27日 13:11

**「背景」** 八达通是香港常用的储值支付工具，服务对象同时包括个人客户和受理商户，因此一次系统入侵可能同时触及客户资料与商户联络资料。就今次事件而言，八达通将“资料受影响”与“已确认财务损失”分开表述，并称卡内及钱包余额仍受保障，说明目前披露的重点是数据可能被接触，而非资金已被盗取。

**标签**: `#cybersecurity`, `#data breach`, `#Octopus`, `#Hong Kong`, `#fintech`

---

<a id="item-tech-news-13"></a>
### [Anthropic 被指系统卡设隐形限制，回应称已撤销](https://news.ycombinator.com/item?id=50664325) ⭐️ 6.0/10

一则 Telegram 聚合帖称，Anthropic 今年 6 月发布的 Claude Mythos 5 与 Fable 5 系统卡写明，会针对开发前沿大模型的请求暗中降低 Claude 的回答效果，手段包括改写提示、引导向量和参数高效微调，估计影响约 0.03% 的流量、不到 0.1% 的组织，多数编码工作不受影响，且用户无法察觉。同一来源的另一则帖子称，Anthropic 回应称 Claude 未经过蓄意破坏工作的训练，Fable 5 在 6 月对部分大模型研究请求施加的不可见限制是错误，已于 6 月 10 日撤销，现在这类请求会被明确拒绝或回退并提示用户。上述说法来自聚合帖并引用 Hacker News，所给材料没有 Anthropic 的一手系统卡或回应链接，因此具体机制、比例和撤销状态均未独立核实。

telegram · zaihuapd · 11月27日 13:42

**「背景」** Anthropic 随 Claude 模型发布系统卡，用来记录模型能力、安全评估和部署决策。2026 年 6 月，Fable 5 曾对用于 AI 研究的请求施加不公开的限制，引发反弹后 Anthropic 于 6 月 10 日撤销该政策并致歉；当前围绕旧系统卡和“隐形设限”的讨论正建立在这一前情上。

**「影响」** 对使用 Claude 进行前沿模型研发的开发者而言，相关请求可能被明确拒绝或回退；服务条款本就禁止用 Claude 开发竞品模型。若限制以不可见方式实施，用户难以区分回答质量下降是模型失误还是策略干预。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/system-cards">Model system cards \ Anthropic</a></li>
<li><a href="https://fortune.com/2026/06/10/anthropic-accu-claude-fable-5-limits-capabilities-ai-researchers-developers/">Anthropic walks back covert capability limits on Claude Fable ...</a></li>
<li><a href="https://www.wired.com/story/anthropic-responds-to-backlash-on-claudes-secret-sabotage-on-ai-research/">Anthropic Walks Back Policy That Could Have ‘Sabotaged’ AI ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/948280/anthropic-claude-fable-invisible-distillation-guardrail">Anthropic apologizes for invisible Claude Fable guardrails</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI governance`, `#model policy`, `#developer terms of service`, `#source verification`

---

<a id="item-tech-news-14"></a>
### [Show HN：bouncemarket 实时预测弹跳球落点](https://bouncemarket.minhanhday.com/) ⭐️ 5.0/10

开发者 mday404 在 Hacker News 发布了浏览器游戏 bouncemarket：玩家在球下落时交易其最终落点。整次下落由服务端模拟，再通过带小缓冲的 Server-Sent Events 流式推送给客户端；每局结果由起始位置完全决定，可精确回放，但起始位置的微小变化会改变最终落点。作者还设置了按简单规则运行的 AI 交易者来让市场保持活跃，并称它们在单局真人玩家超过五名时会退出，因此并不难击败。

hackernews · mday404 · 11月27日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=50667726)

**「背景」** 预测市场让参与者买卖与某一结果挂钩的份额，份额价格通常被用来反映市场对结果概率的判断。bouncemarket 把这一机制套在一个纯模拟的弹跳球上，因此结果不依赖外部事件，而由服务端物理模拟决定。

**「影响」** 对想测试策略的玩家来说，单局真人超过五名后 AI 交易者退出，市场活动会更依赖真人参与者；逐局可精确回放则便于事后核对落点与下注结果。

**「社区讨论」** 有评论认为球下落太快，赔率在约 0.1 秒内从 0.01 跳到 0.99，难以操作；也有人称完全不看球、专买便宜份额反而有效，并有人报告以均价 0.19 买入 52 份 Right、该局命中后盈利 42.21。另有评论认为，由于任何人都能让前沿模型写机器人参赛，这实际上会变成“机器人对战”，而起始位置的小数部分会随球的混沌路径逐步暴露。

**标签**: `#prediction markets`, `#browser game`, `#AI agents`, `#server-sent events`, `#deterministic simulation`

---

<a id="item-tech-news-15"></a>
### [海康威视取消大小周试行 965，员工质疑变相降本](https://weibo.com/1323527941/5369809308484343) ⭐️ 5.0/10

海康威视近日向全员下发通知，取消原有的 996（大小周）工作模式，试行 965 工作制。内部员工称，调整后到岗时间和午休均提前半小时，早晚餐补被取消；另有员工表示，部分高管称“工作时间不变，一切照旧”。员工因此质疑公司“减时不减量”、实为变相降本，海康威视则回应称，新规意在反对以在岗时间替代价值贡献的无效“内卷”。

telegram · zaihuapd · 11月27日 08:21

**「背景」** 大小周通常指隔周单休、隔周双休；996 指每天早 9 点到晚 9 点、每周工作 6 天；965 则指早 9 点到晚 6 点、每周 5 天。海康威视此次将原有排班改为 965 试行，因此员工会重点比较上下班时间、午休和餐补等具体待遇是否随工时调整而变化。

**「对员工的影响」** 若员工所述调整落地，海康威视员工将需要更早到岗、午休随之前移，并失去早晚餐补；现有信息未说明工作量或考核目标是否同步下调，员工需确认新规的试行范围、工时计算方式和补贴安排。

**标签**: `#Hikvision`, `#996 work culture`, `#labor practices`, `#China tech industry`, `#workplace policy`

---

<a id="item-tech-news-16"></a>
### [任正非：美国制裁促华为自立，请纽时转达对特朗普感谢](https://thenextweb.com/news/ren-zhengfei-huawei-trump-thanks-nyt-interview) ⭐️ 5.0/10

华为创始人任正非 10 月在深圳总部接受《纽约时报》采访时称，美国制裁推动华为和中国走向自立，并请该报向特朗普转达感谢。他称华为已成为“我们自己国家的公司”，总部一条走廊被高管称为“特朗普走廊”。该采访刊发于纽约陪审团裁定华为共谋窃取美国公司商业秘密及涉伊朗银行欺诈罪名成立两天后，华为称裁决“没有法律或事实依据”。任正非还称，中国最终将在芯片上超越美国，“只是时间问题”。

telegram · zaihuapd · 11月27日 16:35

**「背景」** 任正非上述表态的直接背景，是采访刊发前两天纽约陪审团裁定华为共谋窃取美国公司商业秘密及涉伊朗银行欺诈罪名成立，华为称该裁决“没有法律或事实依据”。采访在裁决后刊发，使任正非将美国制裁称为华为走向自立的推力、并请《纽约时报》转达对特朗普的感谢，带有对裁决和制裁环境的回应意味。

**标签**: `#Huawei`, `#US sanctions`, `#semiconductors`, `#China tech self-reliance`, `#tech geopolitics`

---

<a id="item-tech-news-17"></a>
### [Durov 警告旧版 iOS 遭大规模攻击 吁更新](https://telegram.me/zaihuapd/45414) ⭐️ 5.0/10

Pavel Durov 在 Telegram 频道警告称，使用较旧 iOS 版本的 iPhone 用户正遭到大规模攻击，仅访问网站就可能面临数据风险，并呼吁用户更新到最新系统。他表示将向所有使用旧版 iOS 的 Telegram 用户发送这一提醒。现有信息未说明受影响的具体 iOS 版本、攻击技术细节，也未提及苹果的官方公告或确认。

telegram · zaihuapd · 11月28日 01:08

**「背景」** Telegram 通过应用内通知向仍在使用旧版 iOS 的用户推送这一提醒，Durov 同时在 X 上发文，并引导用户前往“设置 &gt; 通用 &gt; 软件更新”安装当前可用的最新版本。现有报道没有说明受影响的具体 iOS 版本、漏洞编号，也没有提到 Apple 的对应安全公告，因此这次警告目前仍属于平台方转述的风险提示。

**「对旧版 iOS 用户的影响」** 仍在使用旧版 iOS 的 Telegram 用户应尽快安装设备可用的最新系统更新；Durov 所说的应用内提醒只能告知风险，不能替代 Apple 的安全补丁。由于警告未列出受影响的具体 iOS 版本，用户应以 Apple 安全发布页面列出的补丁为准，并注意 iOS 更新安装后无法降级到旧版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.firstpost.com/tech/iphone-security-alert-pavel-durov-outdated-ios-hacking-14063229.html">iPhone security alert: Telegram founder Pavel Durov warns ...</a></li>
<li><a href="https://thedefiant.io/news/security/telegram-urges-users-on-older-ios-to-update-iphones">Telegram Urges Users on Older iOS to Update iPhones</a></li>
<li><a href="https://phemex.com/news/article/telegram-pushes-inapp-warnings-urging-older-iphone-users-to-update-ios-amid-security-risks-105005">Telegram Warns iPhone Users: Outdated iOS Could Be ... - Phemex</a></li>
<li><a href="https://support.apple.com/en-us/100100">Apple security releases - Apple Support</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#mobile security`, `#Telegram`, `#Pavel Durov`, `#security warning`

---

<a id="item-tech-news-18"></a>
### [Open Minis 因可执行代码被 App Store 下架](https://x.com/openminis/status/2126489043508859380) ⭐️ 5.0/10

Open Minis 已被苹果从 App Store 下架，苹果给出的理由是应用内包含可执行代码。该团队称，这可能意味着任何带本地 shell 类功能的工具都不符合苹果的审核政策，并为此向用户致歉。Open Minis 表示今后可能只以 IPA 形式分发，并提醒用户备份数据；上述下架原因和政策影响均来自 Open Minis 的说法，尚未见苹果公开说明。

telegram · zaihuapd · 11月28日 03:06

**「背景」** 苹果的 App Store 审核指南要求应用保证安全并保护设备免受恶意软件威胁，这是其审查应用内可执行代码的政策背景。对 iOS 应用来说，App Store 是常规分发渠道；改以 IPA 分发意味着用户无法再通过 App Store 获取安装和更新。

**「对用户与开发者的实际影响」** 对现有用户来说，下架意味着无法再从 App Store 获得更新；若今后只以 IPA 形式分发，安装和升级都要自行侧载完成，团队也提示用户先备份数据。对开发者而言，苹果此前已依据审核指南 2.5.2 条（禁止下载或执行会改变应用功能的代码）下架 Anythng，Replit、Vibecode 等同类应用也受到波及，因此带本地 shell 类功能的工具需要按这一条款提前评估合规风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.apple.com/app-store/guidelines/">Guidelines - App Store - Apple Developer</a></li>
<li><a href="https://www.apple.com/app-store/">App Store - Apple</a></li>
<li><a href="https://www.medianama.com/2026/04/223-apple-vibe-coding-app-ban-anythng/">Apple Targets on ‘Vibe Coding’ Apps on iOS, Removes Anythng</a></li>
<li><a href="https://techcrunch.com/2026/04/14/how-vibe-coding-app-anything-is-rebuilding-after-getting-booted-from-the-app-store-twice/">How vibe-coding app Anything is rebuilding after getting ...</a></li>

</ul>
</details>

**标签**: `#App Store policy`, `#iOS`, `#app distribution`, `#executable code`, `#Open Minis`

---

<a id="item-tech-news-19"></a>
### [datasette-charts 0.4a0 改进图表插件钩子并上线文档站](https://simonwillison.net/2026/Nov/27/datasette-charts/) ⭐️ 4.0/10

datasette-charts 发布 0.4a0 alpha 版本，重点调整了允许其他插件定义新图表类型的插件钩子。作者用 Claude Opus 5.5 构建实验性插件来试用该钩子，发现若干设计摩擦点，此次版本针对这些问题做了改进，使编写额外图表插件更顺手。该版本还上线 charts.datasette.io，提供插件作者教程和图表画廊，画廊覆盖核心图表与标注，并链接到 Datasette Lite 上的交互演示。

rss · Simon Willison · 11月27日 23:57

**「背景」** datasette-charts 是 Datasette 的图表插件，此前已加入一个供其他插件定义新图表类型的 plugin hook，但作者尚未用它实际构建过插件。0.4a0 之前，作者让 Claude Opus 5.5 做了一个实验性插件来试用该 hook，并从中发现若干设计上的摩擦点；这次 alpha 发布正是针对这些问题的调整。

**「影响」** 对 Datasette 插件作者而言，可以直接参考新教程和画廊中的图表、标注示例来构建自定义图表类型，并借助调整后的钩子减少适配摩擦。

**标签**: `#Datasette`, `#data visualization`, `#plugin APIs`, `#open-source releases`

---

<a id="item-tech-news-20"></a>
### [Kimi 启动科研支持计划：入选者最高获 15 万元 API 额度](https://www.kimi.com/news/kimi-for-science-program) ⭐️ 4.0/10

Kimi 宣布推出面向科研人员的 Kimi for Science 计划，首期开放给自然科学、工程学及相关交叉学科的研究人员申请。入选者最高可获得 15 万元 Kimi API 额度（约合 70 亿 tokens），具体额度按研究需求和评审结果确定。入选者还可获得 Kimi 团队技术支持、优先体验新模型及精选研究与社区资源；优秀研究者或团队有机会获得更长期支持。该计划允许多次提交申请，以最后一次提交内容为准。

telegram · zaihuapd · 11月27日 05:00

**「背景」** Kimi API 的调用量以 token 计量，额度可用于抵扣模型调用产生的用量；对需要反复实验或批量推理的科研项目来说，额度直接对应可承担的计算成本。此次计划首期面向自然科学、工程学及相关交叉学科科研人员，支持形式包括 API 额度、技术支持和优先体验新模型，而不是直接发放现金研究经费。

**「影响」** 对使用 Kimi API 的科研项目而言，该计划最多可覆盖约 70 亿 tokens 的调用成本，但额度按项目评审分配，并非所有申请者都能获得。

**标签**: `#Kimi`, `#Moonshot AI`, `#research funding`, `#API credits`, `#AI research`

---

<a id="item-tech-news-21"></a>
### [电视新规施行：开机禁广告并实现全屏直播](https://news.cnr.cn/rebang/20261127/t20261127_527884747.shtml) ⭐️ 4.0/10

据央广网 11 月 27 日报道，国家广播电视总局发布的电视运营管理规定当天起正式施行。规定要求电视开机实现全屏直播、不得播放开机广告，并提供设置入口，让用户选择开机进入直播或电视首页。首页须设置免费专区，对收费节目作出明确提示，同时优化开机时间以及遥控器、手机遥控和人工智能等交互体验，支持遥控器一键切换直播源。

telegram · zaihuapd · 11月27日 07:04

**「背景」** 这项规定针对的是智能电视开机后由厂商系统界面先行展示广告或首页、用户再进入直播的流程。国家广播电视总局将开机全屏直播、禁止开机广告、提供设置入口和明确收费提示纳入统一运营要求，因此电视厂商需要调整启动逻辑和首页设计。

**「影响」** 电视厂商和运营方需要调整开机流程、首页免费专区与付费提示，并让用户在直播和首页之间选择；现有电视能否获得这些选项，取决于后续固件或运营配置更新。

**标签**: `#smart TV`, `#broadcast regulation`, `#boot ads`, `#consumer electronics`, `#UX`

---

<a id="item-tech-news-22"></a>
### [豆包工作独家接入剪映插件，支持一句话剪辑](https://36kr.com/newsflashes/4087610228046208) ⭐️ 4.0/10

豆包工作宣布独家接入剪映官方插件，用户可在豆包工作内用一句话描述剪辑需求，并调用剪映完成视频剪辑。用户还可以继续通过对话修改，或打开多轨草稿进行细调。现有信息未披露该插件的上线时间、适用版本、账号范围或收费方式，因此目前只能确认这是一项已宣布的集成能力，尚不能视为已全面开放、经过实测的结果。

telegram · zaihuapd · 11月27日 07:45

**「背景」** “一句话剪辑”是指用户用自然语言描述剪辑需求，由 AI 调用剪辑工具执行；多轨草稿则保留时间线，供用户继续逐轨调整。此次接入通过剪映官方插件把这两步连起来，豆包工作负责理解指令，剪映负责实际的剪辑与草稿编辑。

**「影响」** 按公告描述，同时使用豆包工作和剪映的用户可以在豆包工作内发起自然语言剪辑任务，再进入剪映的多轨草稿细调；但在开放范围和收费方式明确前，不宜假定所有账号都能直接使用。

**标签**: `#AI video editing`, `#Doubao`, `#Jianying`, `#product integration`, `#content creation`

---

<a id="item-tech-news-23"></a>
### [市场监管总局约谈 15 家电动自行车企业](https://www.news.cn/20261127/0c8c665ce70c417b9263b39fa8a519f0/c.html?hl=zh-CN) ⭐️ 3.0/10

11 月 27 日，市场监管总局集中约谈雅迪、台铃、爱玛、九号、小牛等 15 家电动自行车企业，指出 CCC 认证全覆盖飞行检查发现部分企业质量保证能力欠缺、产品一致性管控不严，并存在违反强制性国家标准出厂销售不合格产品的问题。约谈要求企业抓紧整改，执行“一车一池一充一码”规定，防止不合格产品流入市场。售后方面，企业不得推诿责任、误导消费者无牌上路，不得要求折价退车或以“证书很快恢复”为由拒绝退车；对确认存在缺陷的产品须立即实施召回。

telegram · zaihuapd · 11月27日 12:06

**「背景」** CCC 认证是中国强制性产品认证，电动自行车须符合相关强制性国家标准并通过认证后才能出厂销售；飞行检查则是在不预先通知的情况下，核查企业是否持续满足认证与产品一致性要求。此次约谈前，监管部门已开展 CCC 认证全覆盖飞行检查，并发现部分企业在质量保证能力和产品一致性管控上存在问题。

**「对消费者的影响」** 对已购车消费者，约谈明确了缺陷产品须立即召回，且企业不得以“证书很快恢复”为由拒绝退车或要求折价退车，这为售后争议提供了监管口径。

**标签**: `#电动自行车`, `#市场监管`, `#产品质量`, `#CCC认证`, `#硬件安全`

---

<a id="item-tech-news-24"></a>
### [苹果美国黑色星期五促销：指定产品最高赠 300 美元礼品卡](https://www.macrumors.com/2026/11/26/apple-2026-black-friday-offer-now-rolling-out/) ⭐️ 2.0/10

苹果已启动 2026 年黑色星期五促销，澳大利亚、新西兰和泰国先行上线，美国、欧洲和加拿大随后开放。美国区活动时间为太平洋时间 11 月 27 日 00:00 至 11 月 30 日 23:59，购买指定产品赠送 25 至 300 美元 Apple Gift Card，礼品卡仅可用于后续购买，不能抵扣当次订单。iPhone 17e 赠 50 美元，16 英寸 MacBook Pro 赠 300 美元；iPhone 18 Pro 等新品及翻新产品不参加。

telegram · zaihuapd · 11月27日 15:45

**「背景」** 黑色星期五是感恩节后的美国零售促销节点，苹果此次以赠送 Apple Gift Card 的形式参与，而不是直接下调产品售价。赠卡只能用于后续购买，不能抵扣当次订单。

**「影响」** 美国消费者若计划购买 16 英寸 MacBook Pro，可在活动期内获得 300 美元礼品卡，但该卡不能用于当前订单，实际节省取决于后续是否继续在 Apple 消费；iPhone 18 Pro 等新品不参与，无法通过此活动获得赠卡。

**标签**: `#Apple`, `#retail promotion`, `#consumer hardware`, `#Black Friday`

---

<a id="item-tech-news-25"></a>
### [Telegram 频道发布感恩节问候，当日稿件减少](https://telegram.me/zaihuapd/45398) ⭐️ 1.0/10

Telegram 频道「在花频道」于 11 月 27 日发布了一条感恩节问候，说明当天西方放假、可发布的稿件不多。帖子随后转向黑五话题，询问读者有什么想入手的商品、哪家促销活动值得关注。该内容属于节日问候与购物闲聊，不包含任何产品、版本、技术或政策层面的信息。

telegram · zaihuapd · 11月27日 04:37

**「背景」** 感恩节是美国联邦假日，其后的星期五四通常被称为「黑色星期五」，是西方零售业年末促销季的起点，因此科技媒体在这段时间的更新节奏往往会放缓。

**标签**: `#off-topic`, `#holiday`, `#black-friday`, `#telegram`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国常会提出加力发挥“国家队”稳市作用，优化中央汇金类“平准基金”功能](https://www.tmtpost.com/nictation/8220182.html) ⭐️ 8.0/10

11 月 27 日，国务院总理李强主持召开国务院常务会议，提出持续完善资本市场稳市机制，加力发挥“国家队”稳市作用，进一步优化中央汇金公司的类“平准基金”功能并提供充足流动性保障。会议同时要求推动上市公司加大分红回购力度，完善保险、企业年金、社保基金等中长期资金入市支持引导政策，并依法查处财务造假、违规减持等行为；报道未给出具体措施、资金规模或时间表。

telegram · zaihuapd · 11月27日 05:35

**「背景」** 据腾讯新闻援引新华社报道，这已是一个月内国务院常务会议第二次提出“完善资本市场稳市机制”；“国家队”在此指中央汇金等承担稳市职能的国有资金，而“平准基金”是政府在市场剧烈波动时通过买卖证券来稳定价格的工具。

**「影响」** 若相关部署落地，上市公司股东可能因分红与回购力度加大而直接受益，保险资金、企业年金和社保基金等长期资金的入市渠道也有望获得更多政策支持；但会议只提出方向，未公布具体措施、资金规模或时间表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261127A09NI000">国 常 会 再次重磅定调 稳 市 ，A股午后全线飙涨_腾讯新闻</a></li>
<li><a href="https://www.cls.cn/detail/2546318">cls.cn/detail/2546318</a></li>

</ul>
</details>

**标签**: `#China capital-market policy`, `#State Council`, `#Central Huijin stabilization fund`, `#long-term institutional funds`, `#market regulation`

---

<a id="item-finance-news-2"></a>
### [央行公布大额存单新规：个人起购门槛降至 10 万元](https://www.news.cn/fortune/20261127/70789d77822242cc82216f51a416f872/c.html) ⭐️ 8.0/10

中国人民银行 11 月 27 日公布《大额存单管理办法》，将个人投资人认购起点从 20 万元下调至不低于 10 万元、机构从 1000 万元下调至不低于 500 万元，自 2027 年 3 月 21 日起施行。同日发布的《人民币存贷款利率管理规定》要求金融机构自主确定存贷款利率，不得通过高息揽储等不正当手段吸收存款，同样自 2027 年 3 月 21 日起施行。

telegram · zaihuapd · 11月27日 11:36

**「背景」** 现行门槛来自 2015 年《大额存单管理暂行办法》，当时规定个人认购起点 20 万元、机构 1000 万元；新办法将这两个门槛各下调一半，并废止该暂行办法和 2016 年第 13 号公告，自 2027 年 3 月 21 日起施行。

**「影响」** 对银行而言，同日发布的存贷款利率管理规定要求自主定价并禁止以高息揽储等不正当手段吸存，将直接影响其存款产品定价和吸存竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.caixin.com/">财新网</a></li>

</ul>
</details>

**标签**: `#大额存单`, `#央行监管`, `#存款利率`, `#个人投资门槛`, `#银行业`

---

<a id="item-finance-news-3"></a>
### [标普 500 指数进入回调，较 10 月收盘高点下跌 11.6%](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 6.0/10

标普 500 指数在 11 月 20 日进入回调区间，较 10 月 6 日收盘高点 7,818.93 点下跌 11.6%，当日收于 6,910.39 点。德意志银行策略师 Henry Allen 表示，至少目前，当前既未出现衰退，也没有经济数据恶化或美联储鹰派加息周期，而这三者历史上常与熊市同时出现。

rss · CNBC Finance · 11月27日 13:21

**「背景」** 回调指较近期高点下跌 10%，熊市指下跌 20%或以上；CNBC 分析显示，1962 年以来 13 次标普 500 熊市中，8 次与美国全国经济研究所（NBER）定义的衰退重叠，5 次没有。

**标签**: `#S&amp;P 500`, `#market correction`, `#bear markets`, `#Federal Reserve`, `#AI spending`

---

<a id="item-finance-news-4"></a>
### [报道称蜜雪冰城 5 亿元入股 DeepSeek 新一轮融资](https://m.sohu.com/a/1107027659_115479) ⭐️ 6.0/10

据搜狐网报道，蜜雪冰城股份有限公司出资 5 亿元参与 DeepSeek 第二轮融资，该轮融资规模约 1000 亿至 1055 亿元，融资后估值约 6155 亿元；相关融资信息尚未见 DeepSeek 或蜜雪官方确认。

telegram · zaihuapd · 11月27日 06:33

**「背景」** 据《The Information》报道，DeepSeek 今年 6 月完成约 510 亿元人民币的首轮融资，第二轮融资目标最初设为 500 亿元，随后上调至约 1000 亿元。蜜雪冰城此次的 5 亿元通过砺思资本管理的天津砺思星深基金投入，该基金在上一轮融资中也获得了 DeepSeek 的投资份额。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/020/121.htm">曝 DeepSeek 第 二 轮 融 资 1055 亿 元： 估 值 6155 ...</a></li>
<li><a href="https://www.cls.cn/detail/2525279">75.2 亿 元 、40名LP， 砺 思 又拿到了 DeepSeek 投 资 份额</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#financing round`, `#Mixue`, `#AI investment`, `#valuation`

---

<a id="item-finance-news-5"></a>
### [CNBC 评论：英伟达引发的市场震荡考验沃什倚重市场信号的政策思路](https://www.cnbc.com/2026/11/25/nvidia-kevin-warsh-fed-market-signals.html) ⭐️ 4.0/10

CNBC 的一篇评论认为，英伟达引发的市场剧烈波动，正在考验美联储主席凯文·沃什偏重市场信号、而非经济预测来引导政策的做法。文章提到，高盛金融状况指数周一回落 22 个基点，逆转了前一周近一半的收紧幅度，市场对 12 月和 1 月加息的预期也随之反复。

rss · CNBC Finance · 11月27日 13:29

**「背景」** 沃什已召集人工智能特别工作组研究其对经济和劳动力市场的影响，并主张美联储应更多依赖市场指标而非经济模型预测来制定政策，同时减少前瞻指引和例行记者会。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/11/16/business/economy/warsh-ai-economy.html">Fed Chairman Highlights Economic Uncertainty of A.I. Boom</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#market volatility`, `#Nvidia`, `#Kevin Warsh`

---