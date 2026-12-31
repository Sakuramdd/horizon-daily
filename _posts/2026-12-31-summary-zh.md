---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 140 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [NVIDIA 开源计算机使用代理 NOCA](#item-tech-news-1) ⭐️ 7.0/10
2. [MinerU 登上 GitHub 周趋势榜：将复杂文档转为 LLM 可用格式](#item-tech-news-2) ⭐️ 7.0/10
3. [NIST 公布后量子密码迁移时间表](#item-tech-news-3) ⭐️ 7.0/10
4. [美国政府发布后量子密码后续联合声明](#item-tech-news-4) ⭐️ 7.0/10
5. [开放领域修订中，模型偏好与人类判断严重背离](#item-tech-news-5) ⭐️ 7.0/10
6. [Ladybird 浏览器引擎推出 Windows Alpha 版](#item-tech-news-6) ⭐️ 7.0/10
7. [40C3 演讲：终端模拟器如何通过转义序列被指纹识别](#item-tech-news-7) ⭐️ 7.0/10

**国际形势**
1. [霍尔木兹海峡再有油轮触雷起火，特朗普将讨论对伊军事选项](#item-world-affairs-1) ⭐️ 9.0/10
2. [俄乌第二次 48 小时新年停火生效](#item-world-affairs-2) ⭐️ 8.0/10
3. [特朗普称美国打击哈瓦那海军设施](#item-world-affairs-3) ⭐️ 8.0/10
4. [美战机轰炸古巴军事基地后，鲁比奥致电劳尔·卡斯特罗之孙](#item-world-affairs-4) ⭐️ 8.0/10
5. [古巴总统誓言绝不投降，多国领导人谴责美国空袭](#item-world-affairs-5) ⭐️ 8.0/10
6. [停火前夕俄罗斯对乌克兰发动大规模导弹和无人机袭击](#item-world-affairs-6) ⭐️ 8.0/10
7. [胡塞武装称袭击沙特两港口、机场与利雅得电站](#item-world-affairs-7) ⭐️ 8.0/10
8. [美军空袭哈瓦那港仓库后，BBC 记者抵达古巴](#item-world-affairs-8) ⭐️ 7.0/10
9. [以色列无人机袭击黎巴嫩北部叙利亚客运巴士](#item-world-affairs-9) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NVIDIA 开源计算机使用代理 NOCA](https://github.com/NVIDIA/NOCA) ⭐️ 7.0/10

NVIDIA 在 GitHub 上开源了 NVIDIA Open Computer Agent（NOCA），这是一个用 Python 编写的计算机使用代理及命令行工具，面向隔离目标机器上的桌面、浏览器和终端工作流。该仓库目前获得 14,994 个星标，其中一周内新增 4,788 个。

github · NVIDIA · 12月31日 02:17

**「背景」** NOCA 的定位是让代理在隔离的目标机器上执行任务，并支持桌面应用、浏览器和终端三类工作流。其安装文档显示，用户可通过 GitHub Release 下载并校验安装包，并用 \`--agent codex\`、\`--agent claude\` 或 \`--agent agents\` 选择代理，或用 \`--dry-run\` 预览变更。

**「影响」** NOCA 将代理运行在沙箱中，而它控制的应用程序、桌面会话、浏览器和 shell 运行在关联的目标机器上；操作主机与目标机器可以相同，但两者的平台要求分别列出，部署时需分别满足。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/NVIDIA/NOCA">GitHub - NVIDIA / NOCA : NVIDIA Open Computer Agent ...</a></li>
<li><a href="https://docs.nvidia.com/noca/docs/quickstart/installation">Installation | NVIDIA -Labs Open Computer Agent ( NOCA )</a></li>
<li><a href="https://docs.nvidia.com/noca/docs/overview">About NVIDIA-Labs Open Computer Agent (NOCA)</a></li>
<li><a href="https://docs.nvidia.com/noca/docs/quickstart/requirements">Platform Requirements | NVIDIA-Labs Open Computer Agent (NOCA)</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#computer-use agents`, `#open source`, `#NVIDIA`, `#Python`

---

<a id="item-tech-news-2"></a>
### [MinerU 登上 GitHub 周趋势榜：将复杂文档转为 LLM 可用格式](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

开源 Python 项目 opendatalab/MinerU 出现在 GitHub 周趋势榜上，其定位是将 PDF、Office 等复杂文档转换为可供 LLM 使用的 Markdown 或 JSON，服务于 Agentic 工作流。该仓库目前累计获得 89,804 颗星，本周新增 3,770 颗星。所给材料仅为趋势榜条目和一句项目描述，未提供版本号、基准测试或发布细节。

github · opendatalab · 12月31日 02:17

**「背景」** 复杂 PDF 和 Office 文档通常包含版式、表格与多栏结构，直接送入 LLM 容易丢失结构信息，因此需要先做文档解析与格式转换。MinerU 以 Python 实现，输出 Markdown 或 JSON，正是针对这一前置环节。

**「影响」** 对构建检索增强生成或 Agent 管线的开发者而言，这类工具可承担文档预处理步骤；但材料未给出解析准确率、支持格式范围或性能数据，选型前仍需自行验证。

**标签**: `#open source`, `#document parsing`, `#LLM tooling`, `#Python`, `#agentic workflows`

---

<a id="item-tech-news-3"></a>
### [NIST 公布后量子密码迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的“密码算法迁移”项目页面列出了从 RSA 和椭圆曲线密码向后量子算法迁移的时间表：小于 384 位的椭圆曲线（包括 P-256 和 Ed25519）目前已被弃用，而 RSA 以及 P-384 及以上曲线等易受量子攻击的公钥算法将在 2028 年 12 月 31 日之后被弃用。该页面是项目参考页而非详细技术分析，具体迁移要求仍需以 NIST 后续发布的正式标准为准。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 此前已启动后量子密码标准化工作，并陆续发布相关算法标准；该迁移页面把既有工作整理为面向工程实施的时间节点，供开发者判断现有公钥算法的弃用期限。

**「影响」** 使用 RSA 或椭圆曲线（包括 P-256、Ed25519）的系统和协议需要据此规划密钥与证书的替换，并评估与后量子算法的兼容性；2028 年底的弃用期限意味着相关迁移工作需在此之前完成。

**「社区讨论」** 有评论者认为 2028 年底的期限在快速变化的形势下过于宽松，也有人猜测 NIST 可能在 1 月中旬公布更具体的内容，并质疑此次变化是否与量子计算机本身有关。另有非密码学背景的用户询问当前生成 SSH 密钥和 JWT 应使用哪些算法，反映出实际迁移指引仍不清晰。

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#standards`, `#security`

---

<a id="item-tech-news-4"></a>
### [美国政府发布后量子密码后续联合声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

美国政府发布了一份关于后量子密码的后续联合声明，在先前公告的基础上，就特定算法类别以及部分具体算法给出了更详细的指导。该声明被定位为对 2026 年 12 月 2 日联合声明的跟进，面向私营部门提供补充指引。由于原始来源内容不可用，声明中具体点名的算法和迁移时间表无法从现有材料中确认。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**「背景」** 据 NSA 新闻稿页面，这份文件是对 2026 年 12 月 2 日联合声明的跟进，目的是向私营部门提供关于具体算法类别的更多细节。此前的 12 月 2 日声明已呼吁加快向后量子密码迁移，并得到包括 Google、Microsoft 在内的多家科技公司支持。

**「影响」** 对联邦承包商而言，NIST SP 800-171 和 CMMC 2.0 现行文本尚未纳入后量子要求，因此在相关规则正式发布前，声明中的时间表属于政策指引而非合同义务。

**「社区讨论」** 有评论者认为这并非简单重复上一次公告，因为它在算法类别乃至具体算法上给出了更明确的指导，并指出官方来源本身具有价值；也有人关注这将如何影响 NIST 800-171 / CMMC 2.0 中的 FIPS 加密要求。另有评论推测签名算法受到影响且迁移可能来不及，但这类说法属于个人推断，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post - Quantum Cryptography</a></li>
<li><a href="https://prahapp.cz/news/nsa-post-quantum-cryptography-advisory-ai-discoveries/">Post - quantum cryptography : NSA urges fast move | Prahapp</a></li>
<li><a href="https://skopx.com/post-quantum/post-quantum-federal-contractors">Post - quantum cryptography for federal contractors: what is required</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#standards`, `#government policy`, `#compliance`

---

<a id="item-tech-news-5"></a>
### [开放领域修订中，模型偏好与人类判断严重背离](https://arxiv.org/abs/2612.40127) ⭐️ 7.0/10

一项研究显示，在缺乏可验证标准的开放式写作领域，模型偏好的修订版本可能被人类评审强烈否定。该研究构建了 SlopBench 压力测试：将 50 篇由 Opus 4.8 撰写的答案进行 16 轮递归修订，并用 5 个 Claude 系列和 3 个 GPT 系列评审模型打分。次要结果显示，当修订被限制为最多 16 处小型局部编辑时，人类评审更认可 AI 修订版；而完整重写则出现明显分歧。

hackernews · stinger · 12月30日 22:34 · [社区讨论](https://news.ycombinator.com/item?id=51125566)

**「背景」** LLM-as-a-judge 已在有可验证答案的任务中广泛采用，但在开放式概念领域，没有二元验证器能判断一次修订是否真的改进了答案。SlopBench 正是针对这一失效模式设计的压力测试，通过多轮递归修订和多模型评审来暴露模型判断与人类判断的差距。

**「实际影响」** 对使用模型自动评审或自动修订写作内容的团队而言，这一结果意味着在开放式任务中不能仅依赖模型评审来把关质量，尤其应警惕完整重写带来的漂移；限制为局部小编辑是更稳妥的做法。

**「社区讨论」** 有评论者认为模型倾向于偏好更长的文本，因而自然会给自己的产出更高评分，并建议同时报告文章长度；也有人指出 LLM 评审在可验证任务上确实有效，但在开放式领域仍需人类反馈，这使模型能力发展不均衡。另有实践者报告，在多智能体循环中，评审模型会逐步把文本拉向某个方向，导致内容不断漂移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2612.40127v1">When Models Prefer What Humans Strongly Reject:Revision in ...</a></li>

</ul>
</details>

**标签**: `#LLM evaluation`, `#LLM-as-a-judge`, `#human feedback`, `#text revision`, `#AI alignment`

---

<a id="item-tech-news-6"></a>
### [Ladybird 浏览器引擎推出 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 这个从零构建的独立浏览器引擎现已提供 Windows 原生 Alpha 版，与 macOS 和 Linux 版使用同一引擎。该版本使用 Direct3D 渲染页面、由 GPU 解码视频，并在沙箱中运行网页内容，同时接入拼写检查、媒体控制等 Windows 服务，并支持自动下载安装更新。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是由非营利组织支持的独立开源浏览器引擎，此前仅提供 macOS 和 Linux 的 Alpha 版；此次 Windows 版是同一引擎的又一平台移植。

**「影响」** 对希望摆脱 Chromium 依赖的嵌入场景而言，这是首个可用的非 Chromium 引擎选项之一；但当前仍是 Alpha 版，社区反馈多为个人试用，尚不足以判断其稳定性与长期采用情况。

**「社区讨论」** 有评论者认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，并已在终端图形框架中将其用作渲染后端；也有人报告在 macOS 上部分重度 canvas 和 wasm 场景比 Chrome 略慢，但对其从零实现表示认可。另有用户实测内存占用从空载约 112MB 到打开多个重站点约 1.5GB，关闭后迅速回落，并称其启动时未立即发起外部请求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird Ladybird Browser Alpha Lands on Windows | PithWire Ladybird Browser Windows Alpha Launches for Windows 10 and 11 ... Ladybird releases its independent browser for Windows as an ... Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org Independent Engine Ladybird Lands on Windows—Can It Shake Up ...</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#open source`, `#Windows`, `#web platform`, `#software releases`

---

<a id="item-tech-news-7"></a>
### [40C3 演讲：终端模拟器如何通过转义序列被指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

40C3 的一场演讲演示了终端模拟器在接收精心构造的转义序列时会泄露可识别信息，涉及转义序列探测、Unicode 宽度测量和响应延迟等手段。演讲者还提供了在线指纹识别演示，供观众自行测试。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常会对光标位置报告等查询自动作出响应，不同软件在响应内容和时序上存在差异，这些差异可被用来识别终端类型。

**「影响」** 依赖自动检测终端能力的工具可能因此暴露用户环境信息；评论者建议改为向用户展示输出并询问其看到的内容，而不是依赖不可靠的启发式探测。

**「社区讨论」** 评论者 jquast 表示自己多年从事该方向，指出可通过独特的 Unicode 宽度测量识别不自报身份的终端，并称光标位置报告的自动响应延迟也是很好的终端软件指标。nuc1e0n 认为自动检测 256 色或 24 位 ANSI 转义序列的启发式方法既不可靠也不可取，属于隐私侵犯；Bender 则询问演示中的指纹识别代码是否会公开。

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

## 国际形势

<a id="item-world-affairs-1"></a>
### [霍尔木兹海峡再有油轮触雷起火，特朗普将讨论对伊军事选项](https://www.aljazeera.com/news/liveblog/2026/12/31/iran-war-live-more-tankers-catch-fire-after-hitting-strait-of-hormuz-mines?traffic_source=rss) ⭐️ 9.0/10

据半岛电视台 12 月 31 日的直播报道，霍尔木兹海峡又有油轮在触雷后起火。报道同时称，美国总统特朗普正准备与团队会面，讨论针对伊朗的作战选项。中新网援引美国阿克西奥斯新闻网站、《今日美国》等外媒报道称，美国官员表示，特朗普将于当地时间 12 月 30 日召开内阁级会议，讨论是否重启针对伊朗的大规模军事行动。上述油轮触雷起火的消息来自直播报道的概述，目前尚无独立核实，具体船只数量、受损情况和伤亡均未披露。

rss · Al Jazeera · 12月31日 00:00

**「背景」** 据维基百科“2026 年霍尔木兹海峡危机”条目，自 2026 年 2 月 28 日美国和以色列对伊朗发动空袭以来，伊朗基本封锁了这条全球能源贸易的关键海上通道。此前，伊朗伊斯兰革命卫队海军已多次声称油轮在海峡触雷起火，包括 12 月 13 日声称五艘油轮触雷，但美方对此提出异议。

**「影响」** 霍尔木兹海峡是全球石油运输的关键咽喉，油轮接连触雷起火使该航道的通行风险持续上升；而特朗普召开内阁级会议讨论是否重启大规模军事行动，意味着美伊冲突可能进一步升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://www.cnbc.com/2026/12/13/iran-strait-of-hormuz-tankers-mine-strikes.html">U.S. disputes Iran&#x27;s claim that five oil tankers hit mines ...</a></li>

</ul>
</details>

**标签**: `#Iran`, `#Strait of Hormuz`, `#US-Iran relations`, `#maritime security`, `#oil supply`

---

<a id="item-world-affairs-2"></a>
### [俄乌第二次 48 小时新年停火生效](https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

俄乌双方第二次 48 小时新年停火已经生效，将持续至 1 月 1 日傍晚。此次停火是在双方此前发动致命打击之后达成的。据塔斯社报道，俄罗斯国防部通报称，自当地时间 12 月 31 日零时 1 分至 2027 年 1 月 2 日零时 1 分，俄军在特别军事行动整条交火线上实施临时停火。目前尚无关于停火范围、核实方式或遵守情况的更多细节。

rss · BBC World · 12月30日 21:03

**「背景」** 这是俄乌之间第二次 48 小时新年停火，此前双方在停火生效前仍互相发动了致命打击。现有信息未说明此前停火的执行情况，也未说明本次停火是否经过正式谈判或由第三方监督。

**标签**: `#Ukraine`, `#Russia`, `#ceasefire`, `#war`, `#diplomacy`

---

<a id="item-world-affairs-3"></a>
### [特朗普称美国打击哈瓦那海军设施](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

美国总统特朗普表示，美国对古巴哈瓦那的一处海军设施实施了打击。此前数日外界一直猜测美方将采取军事行动。这是美古紧张关系的一次显著升级。目前仅有特朗普方面的说法，尚无独立核实，也没有伤亡数字或古巴官方回应。

rss · BBC World · 12月30日 11:43

**「背景」** 据外部报道，此次打击发生在 2026 年 12 月 28 日，目标包括哈瓦那港的军事设施和海军船厂；特朗普称行动针对古巴所谓进攻性无人机和导弹能力，并宣称相关设施已被摧毁。报道还称，这次打击是特朗普政府持续一年的施压行动之后的升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/28/why-has-the-us-attacked-cuba-and-what-might-happen-next">Why has the US attacked Cuba , and what might... | The Guardian</a></li>
<li><a href="https://kun.uz/en/news/2026/12/28/trump-announces-us-military-strike-on-cuba-claims-havana-facilities-destroyed-66791">Trump announces US military strike on Cuba , claims Havana ...</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strike`, `#US foreign policy`, `#Caribbean security`

---

<a id="item-world-affairs-4"></a>
### [美战机轰炸古巴军事基地后，鲁比奥致电劳尔·卡斯特罗之孙](https://www.theguardian.com/world/2026/dec/30/the-focus-on-the-family-is-intentional-the-castros-who-could-be-key-to-how-cuba-crisis-plays-out) ⭐️ 8.0/10

据《卫报》报道，美国战机于周一轰炸了古巴一处军事基地。数小时后，美国国务卿马尔科·鲁比奥致电劳尔·卡斯特罗之孙劳尔·吉列尔莫·罗德里格斯·卡斯特罗（古巴人称其绰号“El Cangrejo”，意为“螃蟹”）。据华盛顿方面的简报，通话简短但传达了强硬信息：“达成协议，否则将会有更多袭击。”协议内容据称包括古巴向美国开放经济，以及调整古巴政府高层职位。报道称，古巴总统已誓言绝不投降。上述细节部分来自匿名简报，且原文内容有截断，相关说法尚未得到独立证实。

rss · The Guardian World · 12月30日 19:58

**「背景」** 劳尔·吉列尔莫·罗德里格斯·卡斯特罗是古巴安全官员和政治顾问，也是古巴政府派驻特朗普政府的特使；据《纽约时报》报道，鲁比奥在周一晚间美国对哈瓦那的打击之后与他通了电话。古巴流亡记者罗兰多·卡塔亚曾评价称，他“不具备谈判能力”，其角色以与祖父的亲近和在军方层级中的权力为特征。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ra%C3%BAl_Guillermo_Rodr%C3%ADguez_Castro">Raúl Guillermo Rodríguez Castro - Wikipedia</a></li>
<li><a href="https://www.nytimes.com/2026/12/29/us/politics/rubio-castro-cuba-strike.html">Rubio Spoke on Phone to Castro ’s Grandson After U . S . Attack on Cuba</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military conflict`, `#diplomacy`, `#Cuba`, `#Marco Rubio`

---

<a id="item-world-affairs-5"></a>
### [古巴总统誓言绝不投降，多国领导人谴责美国空袭](https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike) ⭐️ 8.0/10

古巴总统米格尔·迪亚斯-卡内尔周三表示，古巴绝不会向美国投降，并称美国对哈瓦那海军造船厂的轰炸“完全荒谬”，因为古巴对美国不构成安全威胁。古巴领导人誓言绝不“向帝国下跪”，同时全球多国领导人继续批评特朗普政府的空袭。报道未提供空袭造成的伤亡或损失细节，相关说法主要来自古巴方面的表态。

rss · The Guardian World · 12月30日 19:22

**「背景」** 据外部报道，美国于 2026 年 12 月 28 日对哈瓦那港发动空袭，特朗普称打击目标是古巴的“无人机和导弹项目”，并称轰炸集中在哈瓦那港的一处军事基地和海军造船厂。此次行动发生在美国对古巴实施近一年燃料封锁、导致古巴出现广泛经济和人道主义危机之后，被视为美国自 1961 年猪湾事件以来对古巴最直接的军事行动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.cnn.com/2026/12/28/politics/us-strike-cuba-trump-hnk">What we know about the US strikes on Cuba | CNN Politics</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/28/cuba-attack-trump-administration">US launches ‘precision strike’ against Cuba, Trump says</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strikes`, `#diplomacy`, `#international condemnation`, `#geopolitical escalation`

---

<a id="item-world-affairs-6"></a>
### [停火前夕俄罗斯对乌克兰发动大规模导弹和无人机袭击](https://www.theguardian.com/world/2026/dec/30/ukraine-hit-by-huge-missile-and-drone-attack-on-eve-of-new-year-ceasefire) ⭐️ 8.0/10

俄罗斯在周三、即三场短时圣诞与新年停火中的第二场开始前不久，对乌克兰发动了大规模导弹和无人机袭击。报道称，致命袭击在特朗普宣布与普京通话后仍在继续；特朗普表示，通话让他产生“强烈感觉”，认为普京希望实现“和平”。这一和平意愿的说法来自特朗普本人，报道未提供独立佐证。

rss · The Guardian World · 12月30日 23:18

**「背景」** 据 12 月 11 日至 12 日的报道，特朗普分别与普京和泽连斯基通话后，俄乌同意在圣诞和新年假期期间实施短时停火，其中 12 月 12 日的报道提到双方同意两场短暂休战。当前报道称，周三开始的是三场停火中的第二场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/12/russia-ukraine-agree-holiday-ceasefire-will-it-hold">Russia , Ukraine agree holiday ceasefire : Will it hold? | Al Jazeera</a></li>
<li><a href="https://www.politico.com/news/2026/12/11/trump-putin-holiday-cease-fire-russia-ukraine-01206976">Trump says Ukraine and Russia have reached holiday ceasefires ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/11/putin-and-zelenskyy-support-proposal-for-russia-ukraine-holiday-ceasefire">Putin and Zelenskyy support proposal for Russia-Ukraine ...</a></li>

</ul>
</details>

**标签**: `#Russia-Ukraine war`, `#ceasefire`, `#US-Russia relations`, `#missile strikes`, `#diplomacy`

---

<a id="item-world-affairs-7"></a>
### [胡塞武装称袭击沙特两港口、机场与利雅得电站](https://www.theguardian.com/world/2026/dec/30/yemens-houthis-attack-saudi-ports-airport-and-power-station) ⭐️ 8.0/10

也门胡塞武装周三声称袭击了沙特阿拉伯境内四处目标，包括两座港口、阿卜哈机场以及首都利雅得的一座发电站。此前数小时，一家英国海事机构报告称，一艘油轮在红海沿岸一座炼油厂遭不明抛射物击中。沙特方面尚未立即证实胡塞武装的说法。

rss · The Guardian World · 12月30日 22:30

**「背景」** 胡塞武装与沙特支持的也门总统领导委员会之间的冲突持续多年；据维基百科条目，胡塞武装于 2026 年 9 月 3 日对总统领导委员会发动攻势。另据半岛电视台 12 月 30 日报道，胡塞武装在声称袭击沙特能源设施和机场的同时，警告红海沿岸所有沙特港口应立即疏散。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Yemen_offensives">2026 Yemen offensives - Wikipedia</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/30/yemens-houthis-claim-attacks-on-saudi-energy-sites-warn-red-sea-ports">Yemen’s Houthis claim attacks on Saudi energy sites... | Al Jazeera</a></li>

</ul>
</details>

**标签**: `#Yemen`, `#Houthis`, `#Saudi Arabia`, `#Red Sea security`, `#maritime attacks`

---

<a id="item-world-affairs-8"></a>
### [美军空袭哈瓦那港仓库后，BBC 记者抵达古巴](https://www.bbc.co.uk/news/videos/c83vv9ry3v1ro?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

BBC 记者威尔·格兰特在美军袭击哈瓦那港一处仓库数日后抵达古巴。华盛顿称该设施为“攻击无人机”设施，但 BBC 的报道仅为简短视频预告，未提供伤亡细节或官方回应。

rss · BBC World · 12月30日 19:59

**「背景」** 据媒体报道，美军于 12 月 28 日凌晨对哈瓦那港一处军事设施和船厂周边区域发动空袭，美国国防部长皮特·赫格塞思称 F-35 隐形战机执行了打击。美方官员表示已提前向哈瓦那发出警告，夜间行动旨在避免伤亡；古巴领导人称有一人受伤。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cbsnews.com/news/cuba-drone-strike-weapons-destroyed-abilities/">The U . S . targeted Cuban drones . How sophisticated... - CBS News</a></li>
<li><a href="https://www.nytimes.com/2026/12/28/world/americas/cuba-drone-photos-trump-us-strikes.html">Cuban Drones Photos Posted by Trump Don’t Indicate Immediate...</a></li>
<li><a href="https://nypost.com/2026/12/28/world-news/us-forces-launch-military-strike-against-cuba/">US forces launch military strike against Cuba</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strike`, `#Caribbean security`, `#great-power relations`

---

<a id="item-world-affairs-9"></a>
### [以色列无人机袭击黎巴嫩北部叙利亚客运巴士](https://www.aljazeera.com/video/newsfeed/2026/12/31/aje-onl-nf_israeli-drone-strikes-syrian-bus-in-north-lebanon-301226?traffic_source=rss) ⭐️ 7.0/10

以色列无人机在黎巴嫩北部袭击了一辆叙利亚客运巴士。以色列方面称，该车辆当时正运送运往真主党的武器。目前尚无伤亡数字或黎巴嫩官方确认的细节，以方关于武器运输的说法也未获独立核实。

rss · Al Jazeera · 12月31日 00:45

**「背景」** 据半岛电视台 12 月 30 日报道，此次袭击发生在的黎波里附近，是自去年 6 月签署美国斡旋的停火协议以来，以色列首次袭击黎巴嫩北部。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/30/israeli-strike-in-tripoli-marks-first-attack-in-northern-lebanon-since-june">Israeli strike in Tripoli marks first attack in northern Lebanon since...</a></li>

</ul>
</details>

**标签**: `#Israel-Lebanon`, `#Hezbollah`, `#cross-border strikes`, `#Syria`, `#Middle East security`

---
{% endraw %}
