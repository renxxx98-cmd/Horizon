---
layout: default
title: "Horizon Summary: 2026-11-22 (ZH)"
date: 2026-11-22
lang: zh
---

> 从 23 条内容中筛选出 22 条重要资讯。

---

**科技新闻**
1. [Lean 社区称黎曼猜想形式化证明已通过验证](#item-tech-news-1) ⭐️ 9.0/10
2. [微软发布 Windows RDMA over USB4 开发者预览](#item-tech-news-2) ⭐️ 8.0/10
3. [浙江大学在“天目 2 号”芯片上首次真机实现 QRAM](#item-tech-news-3) ⭐️ 8.0/10
4. [GPGME 2.3.0 前版本漏洞披露，RCE 定性存争议](#item-tech-news-4) ⭐️ 7.0/10
5. [显示器以太网导致下载降速 75% 的排查](#item-tech-news-5) ⭐️ 7.0/10
6. [mod\_wsgi 作者推出 Rust 版 Python 服务器 Muru](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenRouter 警告 MiniMax 模型提示词或遭第三方读取](#item-tech-news-7) ⭐️ 7.0/10
8. [特斯拉海外推送 FSD v15：新增 Reality View 可视化](#item-tech-news-8) ⭐️ 6.0/10
9. [Inkling-2-Mini 低内存运行说法遭社区质疑](#item-tech-news-9) ⭐️ 5.0/10
10. [Debian 维护者组建游戏硬件团队，探索专用游戏版](#item-tech-news-10) ⭐️ 5.0/10
11. [国家数据局拟健全词元计量计费与质量测评标准](#item-tech-news-11) ⭐️ 5.0/10
12. [Gemini 将拆分历史记录与模型训练设置](#item-tech-news-12) ⭐️ 5.0/10
13. [谷歌 Antigravity 重置所有用户 Gemini 额度](#item-tech-news-13) ⭐️ 4.0/10
14. [韩国设工作组查高考作弊 111 人被查](#item-tech-news-14) ⭐️ 3.0/10
15. [科学博客记录引爆大堆叠氮化铅，讨论聚焦处置与承包商责任](#item-tech-news-15) ⭐️ 2.0/10
16. [daraxonrasib 一线联合化疗早期数据：61 例中 8.2% 完全缓解](#item-tech-news-16) ⭐️ 1.0/10
17. [GTA 6 玩家称因通缉系统开始等红灯](#item-tech-news-17) ⭐️ 1.0/10
18. [Telegram 周末闲聊消息，无科技新闻内容](#item-tech-news-18) ⭐️ 0.0/10

**科技博客**
1. [写好代码，先避免灾难性失误](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [特朗普称拟对海外建设 AI 数据中心的美国公司征收“巨额税款”](#item-finance-news-1) ⭐️ 6.0/10
2. [中国借主办峰会扩大全球影响力：深圳 APEC 与首次中美俄三方会晤](#item-finance-news-2) ⭐️ 5.0/10
3. [未证实帖文称特朗普支持卢特尼克并促黄仁勋道歉后回归](#item-finance-news-3) ⭐️ 2.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Lean 社区称黎曼猜想形式化证明已通过验证](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) ⭐️ 9.0/10

据 Lean 社区博客消息，Levent Alpöge 于 2026 年 11 月 20 日发布了黎曼猜想的 Lean 形式化证明，代码库约 1700 万行。11 月 21 日，Lean FRO 与 Mathlib Initiative 联合声明认证该命题与证明均正确，社区确认其命题与 Mathlib 的 RiemannHypothesis 一致、代码库可无错编译，并有多个独立证明检查器验证证明有效。上述结论目前来自 Lean 社区及联合声明的公开转述，证明的完整数学范围和同行评审状态在现有材料中尚未说明。

hackernews · g-b-r · 11月21日 14:36 · [社区讨论](https://news.ycombinator.com/item?id=50589618)

**「背景」** Lean 是交互式定理证明器，形式化证明必须写成可由内核逐步检查的代码；Mathlib 是 Lean 社区维护的大型数学库，其中已有名为 RiemannHypothesis 的命题表述。对这类结果的核验通常要同时确认命题与 Mathlib 的既有定义一致、代码库能无错编译，以及证明能被独立检查器接受。

**「对复现与引用的影响」** 对需要引用或复现该结果的研究者而言，关键门槛在于用与 Mathlib 兼容的 Lean 工具链编译约 1700 万行、175,187 个文件的代码库，并核对命题与 Mathlib 的 RiemannHypothesis 定义一致。由于 Lean FRO 与 Mathlib Initiative 的联合认证同时涵盖命题匹配、无错编译和多个独立检查器验证，后续工作应以这一认证版本为引用基准，而不是仅凭代码库已发布就视为已验证。

**「社区讨论」** 评论者围绕检查器的独立性展开争论：有人认为多套不同语言的内核及自洽性证明已使“利用 bug 通过验证”的概率极低，也有人指出过去曾有伪造的 Collatz 反证通过某个独立检查器，因此“独立”被高估；另有评论强调 Claude 在形式化大量现代数学中的作用，并把主要功劳归于 Levent Alpöge。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://casrai.org/news/anthropic-levent-alpoge-claude-lean-riemann-hypothesis-claim-2026">175,000-File Lean Riemann Hypothesis Proof Claim — CASRAI</a></li>
<li><a href="https://www.unite.ai/lean-and-mathlib-communities-certify-claude-assisted-riemann-proof/">Lean and Mathlib Communities Certify Claude-Assisted Riemann ...</a></li>
<li><a href="https://www.datastudios.org/post/claude-riemann-hypothesis-proof-lean-community-certifies-levent-alpoge">Claude-assisted Riemann hypothesis proof certified by Lean ...</a></li>

</ul>
</details>

**标签**: `#Lean`, `#formal verification`, `#Riemann Hypothesis`, `#AI-assisted theorem proving`, `#mathematics`

---

<a id="item-tech-news-2"></a>
### [微软发布 Windows RDMA over USB4 开发者预览](https://videocardz.com/newz/microsoft-brings-rdma-over-usb4-to-windows-allowing-multiple-pcs-to-run-one-local-ai-model) ⭐️ 8.0/10

微软发布了 Windows 的 RDMA over USB4 开发者预览，让多台 PC 通过普通 USB4 连接共享内存与 GPU 算力，协同运行同一个本地 AI 大模型，无需专用网卡或交换机。演示中，三台搭载 AMD Ryzen AI Max+ 395 的 PC 以 4-bit 量化运行 Qwen3-235B-A22B，速度约为 18.5 token/s。该功能将通过 Windows Insider 推送，目前仍是开发者预览。

telegram · zaihuapd · 11月21日 06:13

**「背景」** RDMA（远程直接内存访问）让一台计算机直接读写另一台计算机的内存，而不走常规网络协议栈；在 Windows 上，这类能力原本通过 NetworkDirect API 配合数据中心的 RDMA 网卡使用。USB4 则是消费级 PC 上常见的高速连接接口，并非专用 RDMA 网络硬件。

**「影响」** 对拥有多台 USB4 PC 的开发者而言，这提供了一条用现有接口合并内存和 GPU 算力、协同运行同一本地模型的试验路径，而不必先采购专用 RDMA 网络设备。由于功能仅通过 Windows Insider 提供且仍属开发者预览，实际部署前需要验证设备、驱动和系统版本兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcommunity.microsoft.com/blog/microsoftusbblog/introducing-rdma-over-usb4%C2%AE-on-windows-run-larger-local-ai-models-across-pcs/4574602">Introducing RDMA over USB 4 ® on Windows : run larger local AI ...</a></li>
<li><a href="https://www.guru3d.com/story/microsoft-previews-usb4-links-that-let-windows-pcs-pool-memory-and-gpu-resources/">Microsoft previews USB 4 links that let Windows PCs pool memory ...</a></li>

</ul>
</details>

**标签**: `#RDMA over USB4`, `#Windows`, `#本地AI推理`, `#分布式推理`, `#AMD Ryzen AI Max+`

---

<a id="item-tech-news-3"></a>
### [浙江大学在“天目 2 号”芯片上首次真机实现 QRAM](https://finance.sina.com.cn/stock/2026-11-21/doc-iniznhsk3530826.shtml) ⭐️ 8.0/10

据新浪财经报道，浙江大学团队在自主制备的超导量子芯片“天目 2 号”上首次于真机实现 QRAM（量子随机存储器），并称成果已发表于《自然·物理》。该原型成功调取 4 位和 8 位数据，准确率分别为 80.9%和 60.4%，线路深度较未优化方案降低 30%以上。报道还称，这是首次验证该架构具备局部抗噪特性，团队下一步将推进 QRAM 的规模化研究。

telegram · zaihuapd · 11月21日 08:31

**「背景」** QRAM（量子随机存储器）是一类可用量子叠加地址并行读取数据的量子存储架构，被视为量子算法高效访问大规模数据的关键部件。据相关报道，此次实验使用的「天目 2 号」是浙江大学团队自主研发的 100 比特超导量子芯片，采用近邻可调耦合架构，强调较高的编程灵活性。

**「对算法开发者的实际影响」** 对量子算法开发者来说，QRAM 是量子线性代数、数据库检索等需要按地址读取经典数据的算法的前置组件，此次原型表明该架构能在超导芯片上实际运行。但准确率从 4 位时的 80.9% 降至 8 位时的 60.4%，说明在算法可实际使用之前，规模扩大后的读取保真度与纠错仍是主要制约；团队表示下一步将推进 QRAM 的规模化研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://min.news/en/tech/4b9aa39797970c13ed2ca775adc98f77.html">Zhejiang University &amp; Tsinghua University &quot; Nature &quot;: Realizing a ne...</a></li>
<li><a href="https://ukquantum.org/chinese-scientists-demonstrate-quantum-random-access-memory-architecture-aimed-at-solving-data-bottleneck/">Chinese Scientists Demonstrate Quantum Random Access Memory ...</a></li>

</ul>
</details>

**标签**: `#quantum computing`, `#QRAM`, `#superconducting qubits`, `#quantum hardware`, `#research`

---

<a id="item-tech-news-4"></a>
### [GPGME 2.3.0 前版本漏洞披露，RCE 定性存争议](https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html) ⭐️ 7.0/10

GPGME 被披露存在一个影响 2.3.0 之前版本的安全漏洞，使用该库的邮件客户端、GitLab 签名提交路径及其他下游软件可能受影响。披露讨论中，有人将其描述为 double free 而非完整的 RCE 链，因此“RCE”定性仍有争议。评论称漏洞由 Johan Carlsson 发现，GitLab 于 2026-11-12 通知维护者，原定 2026-11-25 协调披露，但因 Ruby2Shell 问题 GitLab 提前更新，GPGME 漏洞最终于 2026-11-20 公开。另有评论称 Red Hat 五年前已用常规工具修复该问题，但上游遗漏了该修复。

hackernews · gdgghhhhh · 11月21日 08:32 · [社区讨论](https://news.ycombinator.com/item?id=50587208)

**「背景」** GPGME 是 GnuPG 供其他程序链接使用的库，邮件客户端、GitLab 的签名提交路径和 Samba 等都可能依赖它。GnuPG 的安全公告（T8557，CVE-2026-129975）称，该问题由 Johan Carlsson 发现，GitLab 于 2026-11-12 通知上游；原定 2026-11-25 协调披露，但因 Ruby2Shell 漏洞使 GitLab 提前更新，GPGME 缺陷于 2026-11-20 公开。

**「受影响范围与处置」** 根据披露讨论，所有以共享库、DLL 或静态链接方式使用 2.3.0 之前版本 GPGME 的软件都受影响，包括多数邮件客户端、部分 XMPP 客户端、Samba 和 Gpg4win；这些项目需要升级到 2.3.0 或应用下游补丁。GitLab 因签名提交路径依赖 GPGME 而受波及，已在 Omnibus 中提供相应补丁，并因 Ruby2Shell 漏洞提前于 2026-11-20 公开该问题。另有评论指出，Red Hat 五年前已在其打包中修复此问题，但上游未跟进，因此下游发行版与上游源码的实际暴露情况可能不一致。

**「社区讨论」** 评论区的核心分歧在于漏洞定性：mik1998 认为这只是 double free，不是 RCE 链，并质疑报告是否故意夸大；wannabe44 则称 2.3.0 之前所有使用 GPGME 的软件，包括 Gpg4win、多数邮件客户端和 Samba 等，都可能受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lists.gnu.org/archive/html/info-gnu/2026-11/msg00006.html">GnuPG Security Advisory for GPGME (T8557,CVE-2026-129975)</a></li>
<li><a href="https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html">[Announce] GnuPG Security Advisory for GPGME (T8557,CVE-2026 ...</a></li>

</ul>
</details>

**标签**: `#security`, `#gpgme`, `#vulnerability disclosure`, `#open source`, `#gitlab`

---

<a id="item-tech-news-5"></a>
### [显示器以太网导致下载降速 75% 的排查](https://blog.tymscar.com/posts/studiodisplayethernet/) ⭐️ 7.0/10

一篇硬件调试文章调查了通过显示器/USB 集线器接入以太网后下载速度下降约 75% 的问题，并将原因归因于链路延迟、数据包确认、适配器缓冲和丢包之间的相互作用。文章的解释是：额外延迟使设备无法及时确认收到的数据包，缓冲区被填满后开始丢包，吞吐量随之骤降。该案例中，换用需要更少确认的适配器后问题得到解决。

hackernews · soheilpro · 11月21日 10:36 · [社区讨论](https://news.ycombinator.com/item?id=50587875)

**「背景」** 要理解这个故障，先要看 USB 集线器的转发方式：它需要读取各端口上的 USB 数据包并复制到上游端口，数据包通常先进入缓冲区，再由集线器逐个发送。显示器内置的 USB 集线器和以太网转接路径因此可能增加延迟与缓冲；而 TCP 下载又依赖接收端及时确认数据包，确认变慢就会拖低吞吐量。

**「实际影响」** 对通过显示器或扩展坞使用有线网络的用户，这类额外延迟可能让确认包发送变慢、适配器缓冲区溢出并丢包，最终表现为下载速度骤降；该案例中，换用另一款适配器后恢复。

**「社区讨论」** 评论区对问题定性有分歧：有评论者认为更准确的说法是“USB 网络交换机拖慢下载”，显示器本身并不关键；也有人详细解释，经过显示器的额外延迟导致确认不及时、缓冲区填满并丢包。另有用户报告在 MacBook 加 Thunderbolt 扩展坞上遇到类似问题，并称启用流控后有所缓解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50587875">My monitor was cutting my download speed by 75 % | Hacker News</a></li>

</ul>
</details>

**标签**: `#networking`, `#USB hubs`, `#hardware debugging`, `#packet loss`, `#latency`

---

<a id="item-tech-news-6"></a>
### [mod\_wsgi 作者推出 Rust 版 Python 服务器 Muru](https://simonwillison.net/2026/Nov/21/muru/) ⭐️ 7.0/10

曾创建 mod\_wsgi 的 Graham Dumpleton 推出了 Muru：一个用 Rust 编写、可运行 ASGI 和 WSGI Python 应用的服务器，目标覆盖开发与生产环境。该项目采用 AI 辅助开发，Dumpleton 在 2026 年 11 月 4 日至 21 日间发布了 18 篇文章，涉及 worker 模型、WSGI/ASGI 共存、开发环境 HTTPS、不重启发布、金丝雀发布、Kubernetes 集成、按 worker 指标扩缩容、缩容到零以及页面工具栏和追踪等主题。Muru 目前仍处早期阶段，来源未提供基准测试或生产使用证据。

rss · Simon Willison · 11月21日 23:56

**「背景」** Graham Dumpleton 在 20 年前创建了 mod\_wsgi，并长期关注 Python Web 应用在生产环境中的服务方式。WSGI 和 ASGI 是 Python 应用与 Web 服务器之间的接口规范，Muru 的目标是同时承载这两类应用。

**「影响」** 对需要部署 ASGI/WSGI 应用的 Python 团队，Muru 增加了一个可评估的服务器选项，尤其面向容器和 Kubernetes 环境；但由于尚无公开性能基准或生产案例，现阶段更适合跟踪和测试，而非直接替换现有生产服务器。

**标签**: `#Python web servers`, `#ASGI`, `#WSGI`, `#Rust`, `#mod\_wsgi`

---

<a id="item-tech-news-7"></a>
### [OpenRouter 警告 MiniMax 模型提示词或遭第三方读取](https://news.ycombinator.com/item?id=50585962) ⭐️ 7.0/10

OpenRouter 通过邮件通知用户，发往 MiniMax 模型的请求内容可能已被第三方读取；安全研究者在 2026 年 7 月至 10 月发送含测试 URL 的提示词后，第三方在 40 至 130 小时后访问了这些 URL。OpenRouter 将问题归因于 MiniMax 及其转发方 AtlasCloud、Novita、StreamLake，并已下架相关端点的“零数据保留”标签，建议处理敏感凭证的用户更换 API Key 和密码。该消息目前来自二手报道，OpenRouter 官网尚未发布公开公告。

telegram · zaihuapd · 11月21日 06:53

**「背景」** 零数据保留（ZDR）标签通常表示 API 路由平台不会留存用户请求内容；此次事件前，OpenRouter 在部分 MiniMax 模型端点上提供了这一标签。相关测试显示，无论直接调用 MiniMax API，还是经 AtlasCloud、Novita、StreamLake 等转发方访问，提示词中嵌入的测试链接都会被第三方访问，而通过同一批转发方发往其他模型的相同请求没有出现这种情况。

**「用户应对措施」** 通过 OpenRouter 调用 MiniMax 模型的用户，若曾在提示词中放入 API Key、密码等敏感凭证，应将其视为可能已暴露并立即轮换或撤销，同时检查账户活动与日志中的 MiniMax 请求，确认哪些内容曾被发送。相关端点已被移除“零数据保留”标签，用户不能再据此假设请求内容不会被留存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/minimaxs-zero-data-retention-fails-user-prompts-accessed-by-third-parties-25775454">MiniMax&#x27;s Zero Data Retention Fails: User Prompts Accessed by ...</a></li>
<li><a href="https://www.kucoin.com/news/flash/minimax-zero-data-retention-policy-exposed-after-user-prompt-links-accessed-by-third-parties">MiniMax&#x27;s &quot;Zero Data Retention&quot; Policy Revealed After User ...</a></li>
<li>Provider Logging - Provider Data Retention Policies - OpenRouter</li>
<li>OpenRouter MiniMax Prompts Read: What to Do This Weekend | TWIMCO</li>

</ul>
</details>

**标签**: `#AI security`, `#data privacy`, `#API security`, `#OpenRouter`, `#MiniMax`

---

<a id="item-tech-news-8"></a>
### [特斯拉海外推送 FSD v15：新增 Reality View 可视化](https://x.com/Tesla/status/2124222447855743019) ⭐️ 6.0/10

特斯拉于 11 月 22 日宣布在海外开始推送 FSD v15，并称新版本对安全关键场景的处理能力提升至 25 倍。更新加入“Tesla Reality View”可视化界面，可在车机屏幕上叠加摄像头画面与 FSD 行驶规划，支持全屏、地图和分屏视图以及安静模式。导航可将转弯等信息叠加显示，转向灯提示音更轻柔并逐渐减弱，同时优化了坑洼、碎片等路况的行驶体验以及学校和恶劣天气下的速度控制。特斯拉未说明具体推送国家、适用车型或硬件要求，25 倍安全提升也仅为厂商说法，尚无独立验证。

telegram · zaihuapd · 11月22日 00:03

**「背景」** FSD 是特斯拉的高级驾驶辅助软件，v15 被官方描述为对端到端驾驶网络各环节的升级。推送前，Not a Tesla App 曾报道该版本会更新 FSD 可视化，并提到马斯克称新界面将以“令人脑洞大开的方式渲染现实”；FSD 的可视化此前已经存在，本次 Reality View 是在这一基础上的进一步扩展。

**「影响」** 对已收到推送的海外车主，Reality View 把摄像头画面和 FSD 行驶规划直接叠加在车机屏幕上，可在行驶中对照导航转向提示；但特斯拉未公布具体国家、车型和硬件门槛，其他市场用户无法据此判断自己的车辆是否兼容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=eNBqkc7V1nU">Introducing Tesla Self-Driving V 15 - YouTube</a></li>
<li><a href="https://www.notateslaapp.com/news/5057/tesla-fsd-v15-coming-next-month-with-holiday-update-musk">Tesla FSD V 15 Arriving Next Month: Home Garage... - Not a Tesla App</a></li>

</ul>
</details>

**标签**: `#Tesla FSD`, `#autonomous driving`, `#AI safety`, `#software update`, `#automotive HMI`

---

<a id="item-tech-news-9"></a>
### [Inkling-2-Mini 低内存运行说法遭社区质疑](https://github.com/ShinMegamiBoson/lookatmyquant) ⭐️ 5.0/10

一个 GitHub 仓库声称能在 5.4 GB 内存中运行 Inkling-2-Mini。Hacker News 评论者指出，该仓库 README 混杂了不同版本的历史，且其“12 倍更好”的标题结论并不适用于 Inkling-2-Mini；现有材料未提供独立测量来确认 5.4 GB 这一数字。

hackernews · k\_\_ · 11月21日 18:02 · [社区讨论](https://news.ycombinator.com/item?id=50591853)

**「背景」** 量化是把模型权重从较高精度压缩到更低位宽、以换取更小内存占用的技术；位宽越低，通常越需要判断哪些权重可以承受更大压缩。该仓库自称是一个量化编译器，会衡量每个存储单元被压缩时对输出的损害，再为各单元选择编码（tool-1-2）；其说明还列出 Inkling-2-Mini 的 5.38 GB（每权重 1.63 比特）与 8.87 GB 两种配置（tool-1-3）。

**「对本地部署选型的影响」** 对打算在低显存设备上跑 Inkling-2-Mini 的用户来说，官方公布的基准显示它在多轮对话和多重约束指令上弱于 Qwen 3.8-27B（MultiChallenge 50.0%、ComplexConstraints v1.1 33.4%），因此把 5.4 GB 内存占用当作选型理由前，应先按自己的约束遵循场景实测。评论者还报告其推理速度约为 Qwen 27B 的三分之一，说明省内存的收益可能以吞吐为代价。

**「社区讨论」** 评论者 Aurornis 提醒，不要因为随机 GitHub 仓库宣称把大模型塞进极小内存就过度兴奋：量化总有取舍，KL 散度和单项基准分数都容易被针对性优化，能运行不等于有用。syntaxing 报告在 R9700 上速度约为 Qwen 27B 的三分之一，并怀疑原因可能是循环 Transformer 结构或未优化内核；XCSme 则询问在 3090 上并行运行四个实例能否通过 boosting 改善答案。

<details><summary>参考链接</summary>
<ul>
<li>ShinMegamiBoson/lookatmyquant: A quantization compiler that ... - GitHub</li>
<li>LookAtMyQuant: KL-Guided Quantization Compiler for LLMs</li>
<li><a href="https://thinkingmachines.ai/news/inkling-2-mini/">Introducing Inkling 2 Mini - Thinking Machines Lab</a></li>

</ul>
</details>

**标签**: `#model quantization`, `#local inference`, `#memory footprint`, `#LLM performance`, `#Hacker News discussion`

---

<a id="item-tech-news-10"></a>
### [Debian 维护者组建游戏硬件团队，探索专用游戏版](https://www.ithome.com/1/030/390.htm) ⭐️ 5.0/10

Debian 维护者 Karamtoth 已组建“Debian 游戏硬件团队”，目前正在测试游戏硬件和模拟器，并探索让游戏掌机与主机运行 Debian。团队还计划推出面向集成商和硬件爱好者的专用版本，目标是系统装好后即可开启游戏模式。该计划仍处于早期阶段，来源未给出发布时间、支持设备清单或已发布的技术成果；若计划落实，可能为 Fedora、Arch 系游戏发行版之外提供新的选择。

telegram · zaihuapd · 11月21日 09:10

**「背景」** Debian 的主要版本大约每两年发布一次，因此对新硬件的支持往往滞后，这是维护者推动游戏硬件兼容性工作的直接背景。根据 Debian 开发者邮件列表，Aryan Karamtoth 于 2026 年 11 月宣布成立该团队，初期重点是测试掌机、模拟设备和家用主机并记录兼容性问题，而不是开发新的游戏操作系统或维护游戏软件包。

**「影响」** 对掌机或主机集成商和硬件爱好者来说，这一专用版若发布，可能省去自行配置游戏模式的步骤；但在出现可测试镜像、支持设备列表和发布时间之前，不宜将其视为可用的 Debian 游戏发行版。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lists.debian.org/debian-devel/2026/11/msg00207.html">Introducing the Debian Gaming Hardware Team to test Debian on ...</a></li>
<li><a href="https://xenospectrum.com/en/debian-gaming-hardware-team/">Debian Launches Gaming Hardware Team to Test Handhelds and ...</a></li>
<li><a href="https://www.techtroduce.com/debian-gaming-hardware-team-handhelds-consoles/">Debian Gaming Hardware Team Formed to Test Handhelds and ...</a></li>

</ul>
</details>

**标签**: `#Debian`, `#Linux gaming`, `#open source`, `#Linux distributions`, `#gaming handhelds`

---

<a id="item-tech-news-11"></a>
### [国家数据局拟健全词元计量计费与质量测评标准](https://www.cls.cn/detail/2540805) ⭐️ 5.0/10

2026 年 11 月 20 日，国家数据局局长刘烈宏在湖南长沙举行的 2026 世界计算大会上表示，国家数据局下一步将拓展词元服务应用场景，并健全词元计量计费、质量测评等标准规范，以避免低质量重复建设。他把词元称为打通算力、模型和数据价值传导链路的“价值锚点”，并提到“词元工厂”正把算力租赁、模型供给和数据能力升级为词元生产服务。报道未给出具体标准内容、适用范围或发布时间，相关举措仍属已宣布的计划。

telegram · zaihuapd · 11月21日 10:19

**「背景」** 词元（token）是大模型处理文本的基本单位，模型 API 服务通常按输入和输出词元数量计费。按源文说法，“词元工厂”正把算力租赁、模型供给和数据能力升级为词元生产服务，因此统一词元计量计费与质量测评标准，成为跨算力、模型和数据环节结算与比较服务质量的 prerequisite。

**「影响」** 对算力租赁、模型供给和词元生产服务提供方而言，这一方向意味着计量计费与质量测评可能从企业自定规则转向统一规范；在标准文本和适用范围公布前，相关企业尚无法确定需要调整的计费口径或测评指标。

**标签**: `#AI policy`, `#token metering`, `#standards`, `#China tech`, `#AI infrastructure`

---

<a id="item-tech-news-12"></a>
### [Gemini 将拆分历史记录与模型训练设置](https://blog.google/innovation-and-ai/products/gemini-app/updated-controls/) ⭐️ 5.0/10

Gemini 团队通知称，未来几周内将用两项新设置取代 Gemini 应用的“保留活动记录”：一项控制历史记录保存时长，另一项单独决定对话内容（含文字与附件）是否用于训练生成式 AI 模型。用户因此可以保留历史记录，同时关闭训练授权。关闭“历史记录”后，新的 Gemini 对话约保存 2 个月，并会在人工审核员协助下用于回复用户、处理反馈以及保护 Google、Google 用户和公众；变更生效时，两项设置会按原开关状态同步开关，音频与 Gemini Live 录音默认仍不用于改进 Google 服务。

telegram · zaihuapd · 11月22日 01:24

**「背景」** Gemini 应用原先只有“保留活动记录”这一项设置；新方案把它拆成历史记录保存时长和训练数据使用两个独立选项。历史记录保存影响用户能否回看对话，训练数据使用则决定对话中的文字与附件是否用于改进生成式 AI 模型。

**「影响」** 希望保留对话记录但不愿贡献训练数据的用户，在变更后可以分别控制这两项设置；由于迁移时两项会沿用原“保留活动记录”的开关状态，用户需在生效后检查并分别调整，以免历史记录或训练授权与预期不符。

**标签**: `#Google Gemini`, `#AI privacy`, `#data retention`, `#model training`, `#product update`

---

<a id="item-tech-news-13"></a>
### [谷歌 Antigravity 重置所有用户 Gemini 额度](https://x.com/_mohansolo/status/2124070033534161407) ⭐️ 4.0/10

Google Antigravity 团队负责人 Varun Mohan 表示，已重置 Antigravity 所有用户的 Gemini 额度。他同时称，缓存方面的改进使同一额度内可完成的工作量提升了 22%，并鼓励用户在周末用 Neon 开发。上述 22% 是团队负责人的说法，来源未说明测量方法，也未提供独立验证。

telegram · zaihuapd · 11月21日 14:29

**「背景」** 在 Antigravity 中，Gemini 额度是用户调用模型完成开发任务的使用上限，额度耗尽会直接影响继续使用。此次更新前，用户能在额度内完成多少工作受该上限约束，因此团队把缓存改进与额度重置放在一起说明。

**「影响」** 对现有 Antigravity 用户来说，最直接的变化是 Gemini 额度被重置，可以继续使用该服务；但 22% 的提升目前只是团队负责人的说法，尚无独立测量，用户不宜据此精确规划用量。

**标签**: `#Google Antigravity`, `#Gemini`, `#developer tools`, `#quota limits`, `#Neon`

---

<a id="item-tech-news-14"></a>
### [韩国设工作组查高考作弊 111 人被查](https://x.com/han_seongsook/status/2123681757832855658) ⭐️ 3.0/10

韩国于 11 月 20 日召开“高考作弊应对工作组”首次会议，前一日举行的高考中有 111 人因携带智能电子设备被认定作弊。工作组将分析考试当天记录的可疑 Wi-Fi、蓝牙信号，必要时移交警方调查，并核查网上质疑，同时加强对监考人员的法律支持。举报由教育部与国民权益委员会受理，奖励程序正在筹备；作弊者成绩作废并追究行政、刑事责任，韩国拟将高考应试限制从现行 1 年延长至最长 10 年。李在明总统表示，举报奖金不是最高 1 亿韩元，而是每起作弊行为至少 1 亿韩元、原则上按作弊人数累加；主动自首并举报其他共同作弊者，可减轻本人处罚且奖金照发。

telegram · zaihuapd · 11月21日 07:35

**「背景」** 韩国高考指大学修学能力考试（CSAT）。据《朝鲜日报》报道，2027 学年度 CSAT 于 11 月 19 日举行，教育部前一日通报 98 起电子设备作弊，随后将数字更新为 111 起，增加 13 起。

**「影响」** 对已被认定作弊的 111 人，成绩作废并追究行政、刑事责任是现行处置；拟议中的禁考期从 1 年延长至最长 10 年，若实施将直接限制其后续报考。工作组分析考场记录的可疑 Wi-Fi、蓝牙信号并视情况移交警方，也可能使更多考生进入调查范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.chosun.com/english/national-en/2026/11/20/SELA5OYXDBFSBGP34DGS3NHTZA/">111 Smart Device Cheating Cases Detected in 2027 CSAT</a></li>
<li><a href="https://www.koreatimes.co.kr/southkorea/education/20261120/over-110-caught-with-illegal-electronic-devices-during-csat-ministry">Over 110 caught with illegal electronic devices during CSAT ...</a></li>

</ul>
</details>

**标签**: `#高考作弊`, `#智能设备`, `#信号检测`, `#韩国`, `#教育政策`

---

<a id="item-tech-news-15"></a>
### [科学博客记录引爆大堆叠氮化铅，讨论聚焦处置与承包商责任](https://www.science.org/content/blog-post/detonating-huge-pile-lead-azide-really) ⭐️ 2.0/10

《科学》网站的一篇博客文章记录了引爆一大堆叠氮化铅的过程，该文随后在 Hacker News 上引发讨论。由于原文内容未能获取，现有材料无法确认所用数量、地点、具体操作方式或是否造成人员伤亡，以下内容仅依据标题、编辑摘要与评论。讨论的焦点并不在化学本身，而在于这类极不稳定的爆炸物为何会积累到只能就地销毁的地步，以及设施运营方应承担何种责任。

hackernews · beginning\_end · 11月21日 13:23 · [社区讨论](https://news.ycombinator.com/item?id=50588982)

**「背景」** 叠氮化铅是一种对冲击和摩擦极为敏感的起爆药，常用于雷管和引信；一旦老化、受潮或大量堆积，搬运本身就可能引发爆炸，因此处置时往往选择就地销毁而不是转移。据外部报道，美国陆军计划在艾奥瓦州米德尔敦的艾奥瓦陆军弹药厂对 68 桶劣化叠氮化铅实施受控引爆，并已发布可能含铅粉尘的扩散地图；不同报道给出的日期为 11 月 20 日或 23 日，具体安排应以军方通知为准。

**「社区讨论」** 评论者 cogman10 称该设施为二战时期美国政府建造、上世纪 60 年代关闭、1998 年起转为承包商运营，并质疑承包方在获得巨额资金后仍在爆炸物处理上偷工减料；compass\_copium 则依据实验室经验指出，处于这种状态的爆炸物已无法搬运，正确做法是由排爆人员就地销毁。GolfPopper 提出疑问：有说法称叠氮化铅问题在 2026 年 3 月才被发现，但 2025 年已出现「艾奥瓦陆军弹药厂叠氮化铅中和」相关文件，二者关系尚不清楚——以上均为评论者说法，未经独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hhs.iowa.gov/media/19822">PLANNED LEAD AZIDE DETONATION FACT SHEET - hhs.iowa.gov</a></li>
<li><a href="https://www.usatoday.com/story/news/health/2026/11/18/lead-azide-bomb-detonation-army-plant-plume-maps-middletown-iowa/92841678007/">Iowa bomb detonation: Lead plume maps, health risks, safety</a></li>
<li><a href="https://www.usatoday.com/story/news/iowa/2026/11/18/army-explanation-iowa-bomb-lead-azide-detonation-middletown/92847521007/">Iowa lead azide detonation: Army explains risks, researchers ...</a></li>

</ul>
</details>

**标签**: `#explosives safety`, `#industrial accidents`, `#military contracting`, `#chemistry`, `#off-topic`

---

<a id="item-tech-news-16"></a>
### [daraxonrasib 一线联合化疗早期数据：61 例中 8.2% 完全缓解](https://event.eortc.org/ena2026/2026/11/20/metastatic-pancreatic-cancer-responds-well-to-initial-treatment/) ⭐️ 1.0/10

11 月 20 日，ENA 2026 大会以 late-breaking 口头报告公布 daraxonrasib 一线联合吉西他滨/白蛋白紫杉醇的 I/II 期数据：61 例既往未治疗的转移性胰腺导管腺癌患者口服 200 mg 每日一次，确认客观缓解率 60.7%，完全缓解 8.2%，疾病控制率 90.2%，中位无进展生存 12.8 个月，12 个月总生存率 76.6%，中位随访 18.3 个月。该研究为单臂设计、无化疗对照组，主要研究者表示疗效对比仍需正在进行的 III 期试验验证；化疗的历史 1 年生存率参照为 22%–48%（MPACT 35%，mFOLFIRINOX 48%），不宜简单称其“远高于化疗”。daraxonrasib 是口服 RAS\(ON\) 多选择性抑制剂，作用于活跃态 RAS 并覆盖多种 KRAS/NRAS 突变；它已于 8 月 26 日获 FDA 批准（商品名 RASONQUE）用于既往治疗后的患者，依据是 III 期 RMC-302 中位总生存 13.2 个月对 6.7 个月。

telegram · zaihuapd · 11月21日 11:24

**「背景」** RAS 蛋白在活跃“开启”状态下驱动肿瘤生长，而 KRAS G12C 抑制剂只覆盖一种突变；daraxonrasib 的设计是抑制活跃态 RAS，并覆盖多种 KRAS/NRAS 突变。此次数据是该药从后线获批走向一线联合化疗的早期试验结果。

**「影响」** 在 III 期结果公布前，这组 61 例单臂数据不足以支持将 daraxonrasib 联合化疗视为优于现有一线化疗；患者和医生若要参考，应把它当作需要随机对照验证的早期信号。

**标签**: `#pancreatic cancer`, `#oncology`, `#clinical trial`, `#daraxonrasib`, `#off-topic`

---

<a id="item-tech-news-17"></a>
### [GTA 6 玩家称因通缉系统开始等红灯](https://www.ign.com/articles/gta-6-new-wanted-system-difficulty) ⭐️ 1.0/10

GTA 6 发售后，部分玩家在社交平台称自己开始在游戏里等红灯、打转向灯，甚至宁愿花钱打车也不偷车，原因是新版通缉系统让警察更难甩掉。IGN 报道称，本作把通缉等级恢复到 6 星，警方会记录玩家的长相、衣着和所驾车辆，星星下方的红色图标显示警方掌握了多少信息，因此玩家往往要换车、换衣服才能脱身。报道还指出，只有被目击或触发警报才会惊动警察；Rockstar 表示警察可以更难缠，但会有趣，会逼玩家多动脑。上述玩家行为目前只是社交媒体上的说法，并非对全体玩家行为的统计验证。

telegram · zaihuapd · 11月22日 01:47

**「背景」** 通缉系统是 GTA 系列中由犯罪行为触发的警方追捕机制，玩家通常需要摆脱警察或消除通缉等级才能恢复自由。

**「影响」** 对玩家来说，偷车和违章不再只是临时麻烦：警方会保留外貌、衣着和车辆信息，逃脱时换车或换衣服可能比单纯加速甩警更有效，日常驾驶选择也会因此改变。

**标签**: `#GTA 6`, `#video games`, `#game mechanics`, `#wanted system`, `#off-topic`

---

<a id="item-tech-news-18"></a>
### [Telegram 周末闲聊消息，无科技新闻内容](https://telegram.me/zaihuapd/45281) ⭐️ 0.0/10

该条目并非科技新闻，而是 Telegram 频道 zaihuapd 于 2026 年 11 月 21 日发布的一条周末闲聊消息，全文仅为“周末，大家今天都在干嘛？👍”。消息中没有提及任何产品、版本、公司动态或技术细节，也没有附带链接或后续说明。由于缺乏可核实的事实性内容，无法从中提炼出对开发者或技术读者有用的信息。

telegram · zaihuapd · 11月21日 13:17

**「背景」** 该内容来自 Telegram 频道的一条单行帖子，属于日常问候性质的互动，而非报道或公告。除这条消息本身外，没有提供上下文、相关讨论或评论，因此不存在可供进一步解释的前置事件或技术背景。

**标签**: `#off-topic`, `#casual-chat`, `#telegram`, `#no-content`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [写好代码，先避免灾难性失误](https://seangoedecke.com/to-code-well-avoid-blunders/) ⭐️ 6.0/10

rss · Sean Goedecke · 11月22日 00:00

**「背景」** Sean Goedecke 讨论的是大型商业代码库、大团队协作中的“不纯工程”：在这种环境里，作者认为编程的目标不是不断产生聪明洞见，而是避免灾难性失误。

**「方案」** 他用国际象棋和网球作类比：不送子、稳定回球就能赢过大多数对手；编程亦然，因为一次失误就可能把优雅的代码库变成难维护的系统。作者列举的典型失误包括为同一任务引入并行系统、为关键数据制造第二个真相来源、把安全的同步操作改成脆弱的异步操作、增加隐蔽故障点，以及复杂化关键接口。其核心是两条：保持一致性，避免不必要需求。不一致会破坏信任，让工程师不得不处处寻找意外；不必要需求则因后来者难以判断能否删除而长期滞留，并与其他功能组合出爆炸式交互。因此写代码时应先找任务最自然融入现有代码库的位置，再把需求裁剪到最小集合；若开始想“可以用某个巧妙模式实现”，这反而是可能分心的警告信号。作者还指出，这套建议对手写代码和驱动 AI agent 都适用，而当前编码 agent 在一致性上接近人类，却更不擅长避免不必要需求。

**「启示」** 作者的核心论点是：优秀编程未必需要聪明，有时聪明反成劣势；真正需要的是对细节的注意，以及通过保持一致性、剔除不必要需求来避免失误。

**标签**: `#software engineering`, `#code quality`, `#technical debt`, `#maintainability`, `#engineering judgment`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普称拟对海外建设 AI 数据中心的美国公司征收“巨额税款”](https://apnews.com/article/trump-artificial-intelligence-data-centers-f1ac03b73d13445400eeed8631d9d879) ⭐️ 6.0/10

特朗普当地时间 11 月 20 日在白宫记者会上表示，他计划对在海外建设人工智能数据中心的美国科技公司征收“巨额税款”，以把这类项目留在美国、维持对中国的 AI 竞争优势。该提议目前尚无税率、法律机制或时间表等细节，也尚未正式成案。

telegram · zaihuapd · 11月21日 03:26

**「背景」** 据澳大利亚广播公司报道，美国科技巨头近期已承诺在澳大利亚投入数十亿美元建设数据中心，特朗普在此时提出上述征税设想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.abc.net.au/news/2026-11-21/trump-vows-tax-companies-building-data-centres-overseas/107412162">Donald Trump vows to tax US companies building data centres ...</a></li>

</ul>
</details>

**标签**: `#Trump policy`, `#AI data centers`, `#US tech companies`, `#tax policy`, `#US-China AI competition`

---

<a id="item-finance-news-2"></a>
### [中国借主办峰会扩大全球影响力：深圳 APEC 与首次中美俄三方会晤](https://www.cnbc.com/2026/11/21/china-xi-trump-putin-global-diplomacy-shenzhen.html) ⭐️ 5.0/10

中国国家主席习近平在深圳举行的亚太经合组织（APEC）领导人会议上宣布，中国将向亚太地区提供 2000 万美元支持；同一周，习近平与美国总统特朗普、俄罗斯总统普京举行了三人首次面对面三方会晤。据 CNBC 统计中国官方通稿，习近平今年已接待 40 多位国家元首，其中至少 8 位是在本周深圳 APEC 期间。

rss · CNBC Finance · 11月21日 06:00

**「背景」** 亚太经合组织（APEC）是亚太地区主要经济合作论坛，本届领导人会议在深圳举行。会议期间，习近平、普京与特朗普举行了三国领导人首次面对面会晤，延续了中国近年通过主场多边场合扩大外交影响的做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/live/2026/nov/19/apec-summit-trump-xi-putin-meeting-shenzhen-china">Apec summit : Trump , Xi and Putin make ‘peace... | The Guardian</a></li>
<li><a href="https://www.nytimes.com/2026/11/20/world/europe/putin-trump-xi-summit-apec.html">Putin Exits Summit With Symbolic Win, Saying He and Trump Share...</a></li>

</ul>
</details>

**标签**: `#China diplomacy`, `#APEC`, `#Xi Jinping`, `#US-China-Russia relations`, `#trade and investment`

---

<a id="item-finance-news-3"></a>
### [未证实帖文称特朗普支持卢特尼克并促黄仁勋道歉后回归](https://www.reuters.com/world/us/trump-says-he-still-backs-lutnick-urges-nvidias-huang-apologize-2026-11-20/) ⭐️ 2.0/10

一则归因于路透社的 Telegram 帖文称，特朗普 11 月 20 日表示仍支持商务部长卢特尼克，并希望“已辞职”的英伟达 CEO 黄仁勋道歉后回归；该说法未获独立证实，且与财长贝森特称相关通话未涉及黄仁勋相矛盾。

telegram · zaihuapd · 11月21日 05:03

**「背景」** 此前报道显示，黄仁勋已于 11 月 12 日辞去英伟达 CEO，由首席财务官 Colette Kress 暂代；卢特尼克则因在对华芯片出口管制上被指立场偏软、并推动批准英伟达 H200 芯片对华销售而受到审视。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/nov/12/nvidia-ceo-jensen-huang-resigns">Jensen Huang resigns as Nvidia CEO after alleged... | The Guardian</a></li>
<li><a href="https://www.nytimes.com/2026/11/12/technology/nvidia-jensen-huang.html">Jensen Huang Resigns From Nvidia After Affairs - The New York...</a></li>
<li><a href="https://www.nytimes.com/2026/11/12/us/politics/lutnick-nvidia-commerce-china-chips.html">Howard Lutnick Took Softer Line on Nvidia as Calls for Tougher...</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/11/trump-was-in-bed-with-jensen-critics-balk-at-huangs-wish-to-return-to-nvidia/">“ Trump was in bed with Jensen”: Critics balk at Huang ’s wish to return...</a></li>

</ul>
</details>

**标签**: `#US-China chip policy`, `#Nvidia`, `#Trump administration`, `#Commerce Department`, `#unverified report`

---