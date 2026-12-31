---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 142 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [NVIDIA 开源计算机使用代理 NOCA](#item-tech-news-1) ⭐️ 7.0/10
2. [NIST 发布密码算法迁移时间表，推动后量子密码过渡](#item-tech-news-2) ⭐️ 7.0/10
3. [Ladybird 独立浏览器引擎推出 Windows Alpha](#item-tech-news-3) ⭐️ 7.0/10
4. [美国政府发布后量子密码后续联合声明](#item-tech-news-4) ⭐️ 7.0/10
5. [40C3 演讲：终端模拟器可被指纹识别](#item-tech-news-5) ⭐️ 7.0/10

**国际形势**
1. [古巴总统誓言绝不投降，多国谴责美国空袭哈瓦那](#item-world-affairs-1) ⭐️ 9.0/10
2. [霍尔木兹海峡再有油轮触雷起火，特朗普将开会讨论对伊军事行动](#item-world-affairs-2) ⭐️ 9.0/10
3. [俄乌第二次 48 小时新年停火生效](#item-world-affairs-3) ⭐️ 8.0/10
4. [美战机轰炸古巴军事基地后，鲁比奥致电卡斯特罗之孙](#item-world-affairs-4) ⭐️ 8.0/10
5. [乌克兰在停火开始前遭大规模导弹和无人机袭击](#item-world-affairs-5) ⭐️ 8.0/10
6. [胡塞武装称袭击沙特两港口、机场及利雅得电站](#item-world-affairs-6) ⭐️ 8.0/10
7. [莫桑比克主教称逾 30 名基督徒遭斩首](#item-world-affairs-7) ⭐️ 7.0/10
8. [美联储会议纪要显示多数官员预计 2027 年继续加息](#item-world-affairs-8) ⭐️ 7.0/10
9. [以色列无人机袭击黎巴嫩北部叙利亚客运巴士](#item-world-affairs-9) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NVIDIA 开源计算机使用代理 NOCA](https://github.com/NVIDIA/NOCA) ⭐️ 7.0/10

NVIDIA 在 GitHub 上发布了开源项目 NOCA（NVIDIA Open Computer Agent），这是一个用 Python 编写的计算机使用代理及命令行工具，面向桌面、浏览器和终端工作流，并在隔离的目标机器上运行。该仓库目前约有 14,998 个星标，本周新增 4,788 个。现有证据仅为仓库列表和一行简介，因此其技术细节、新颖性和实际效果尚无法核实。

github · NVIDIA · 12月31日 02:30

**「背景」** NOCA 的公开仓库将其定位为“NVIDIA Open Computer Agent”，并指向 docs.nvidia.com 上的文档概览页面。第三方镜像仓库将其描述为一种开源计算机使用框架，把屏幕观察转化为桌面、浏览器和终端操作，同时将 API 密钥隔离在主机路由器上；这一描述来自非官方来源，尚未得到 NVIDIA 官方材料确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/NVIDIA/NOCA">GitHub - NVIDIA / NOCA : NVIDIA Open Computer Agent ...</a></li>
<li><a href="https://github.com/NVIDIA/NOCA/blob/main/README.md">NOCA /README.md at main · NVIDIA / NOCA · GitHub</a></li>
<li><a href="https://github.com/47thtechcorner/RayCodes_Nvidia_NOCA">GitHub - 47thtechcorner/RayCodes_ Nvidia _ NOCA : NVIDIA NOCA ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#computer-use agents`, `#open source`, `#NVIDIA`, `#Python`

---

<a id="item-tech-news-2"></a>
### [NIST 发布密码算法迁移时间表，推动后量子密码过渡](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的“密码算法迁移”项目页面列出了各密码算法的当前状态及批准终止日期，并给出了向后量子密码迁移的时间线。该页面是标准与迁移指导，而非新算法发布；具体算法、版本和截止日期需以页面所列条目为准。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 后量子密码指目前被认为可抵御量子计算机攻击的公钥算法，但这一性质尚未被证明。NIST 负责批准密码算法、密钥长度及参数，并设定其批准终止日期，因此其迁移页面是判断现有算法何时退出批准状态的主要参考。

**「影响」** 使用 NIST 批准算法的软件和安全工程团队需要按页面所列的终止日期规划算法替换，而不能只依赖当前算法仍可用这一事实。

**「社区讨论」** 有评论者认为，页面最值得注意的变化是给出了更激进的时间线，要求完全转向后量子算法，而不只是换用更大的曲线；也有人猜测相关密码分析进展可能来自经典攻击而非量子计算机，并借此推动迁移。另有评论者询问当前应使用哪些算法生成 SSH 密钥和 JWT，反映出实际迁移指导仍不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#standards`, `#security`

---

<a id="item-tech-news-3"></a>
### [Ladybird 独立浏览器引擎推出 Windows Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 发布了 Windows Alpha 版本，这是其从零构建的独立浏览器引擎首次提供原生 Windows 构建。该版本与 macOS、Linux 使用同一引擎，通过 Direct3D 绘制页面、在 GPU 上解码视频，并在沙箱中运行网页内容，同时集成拼写检查、媒体控制等 Windows 服务，并支持自动下载安装更新。目前它仍是 Alpha 阶段，社区反馈集中在嵌入能力、性能、内存占用和扩展支持上。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个非营利项目，目标是构建不依赖 Chromium 的独立网页引擎。此前其完整浏览器引擎支持主要集中在 macOS 和 Linux，Windows 支持被列为后续阶段；此次 Windows Alpha 让 x64 Windows 用户首次可以直接运行该引擎。

**「影响」** 对希望摆脱 Chromium 依赖的嵌入场景而言，Ladybird 提供了一个可用的替代渲染后端；但当前版本仍属 Alpha，社区报告的性能和内存数据来自个人测试，尚不足以作为生产环境兼容性的依据。

**「社区讨论」** 有评论者认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，并已将其用作终端图形框架的渲染后端；也有人报告在 macOS 上部分高强度 Canvas 和 WebAssembly 场景比 Chrome 略慢，同时确认存在 uBlock Origin 的 Firefox 签名扩展可用。另有用户实测首次启动约 112MB、打开 YouTube 播放视频约 570MB、打开五六个重站点约 1.5GB，并称关闭后内存会迅速回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org Ladybird releases its independent browser for Windows as an ... Independent Engine Ladybird Lands on Windows—Can It Shake Up ... Ladybird Browser Windows Alpha Launches for Windows 10 and 11 ... Ladybird Windows alpha: features, limits and setup | NeoTeo</a></li>

</ul>
</details>

**标签**: `#browser engine`, `#open source`, `#Windows`, `#web platform`, `#software release`

---

<a id="item-tech-news-4"></a>
### [美国政府发布后量子密码后续联合声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

美国政府发布了一份关于后量子密码迁移的后续联合声明，提供了比此前公告更具体的指导，涉及特定类别的算法，并在部分情况下点名了具体算法。该声明属于政策指导文件，而非新的技术突破；由于原始来源内容不可用，声明中具体点名的算法、时间表及适用范围无法从现有材料中确认。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**「背景」** 据外部报道，NSA 曾在 2026 年 12 月 2 日联合多家科技公司呼吁加快向后量子密码迁移，并发布了包含六项即时行动的建议（PP-26-4956）。此次后续声明是在该呼吁基础上给出的更细化指导。

**「影响」** 对于需要满足 NIST SP 800-171 与 CMMC 2.0 中 FIPS 加密要求的国防承包商而言，声明中点名的算法类别可能影响其合规路径的选择，但现有材料未说明该声明是否改变这些要求本身。

**「社区讨论」** 有评论者认为这并非简单重复此前公告，而是给出了更具体的算法类别和个别算法指导，并指出官方来源本身具有价值；也有人认为这是同一公告的重申，只是语气更紧迫，并推测相关弱点可能已被实际利用。另有评论者关注其对 FIPS 加密要求及 NIST 800-171 / CMMC 2.0 合规的影响，并注意到对 DH 与基于配对的方案的强调似乎比以往更集中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://prahapp.cz/news/nsa-post-quantum-cryptography-advisory-ai-discoveries/">Post - quantum cryptography : NSA urges fast move | Prahapp</a></li>
<li><a href="https://melian.io/research/nsa-pqc-2026-12">Post - quantum cryptography : NSA ’s call for immediate action | Melian</a></li>
<li><a href="https://www.zerotier.com/blog/how-are-defense-contractors-actually-meeting-cmmc-2-0-network-requirements/">ZeroTier | How are defense contractors actually meeting CMMC ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security policy`, `#cryptography`, `#compliance`, `#standards`

---

<a id="item-tech-news-5"></a>
### [40C3 演讲：终端模拟器可被指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

40C3 的一场演讲演示了如何通过精心构造的转义序列、Unicode 宽度差异和响应延迟来指纹识别终端模拟器。演讲者展示了利用光标位置报告（CPR）的自动响应时间、Unicode 宽度测量以及客户端泄露演示来区分不同终端软件的方法。该演讲配有公开工具和在线演示，讨论集中在终端自动检测的隐私影响上。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常通过 TERM 环境变量（如 xterm-256color）声明自身能力，但该变量并不总能准确反映实际软件。演讲者 jquast 表示，他多年来一直在研究这一方向，并已发布 ttyscan 等工具，利用 Unicode 宽度测量识别不自报身份的终端，以及 blessed 中的 CPR 延迟测量脚本。

**「影响」** 对于通过 SSH 或网页终端连接远程服务的用户，恶意或好奇的服务端可以借助这些探测手段推断本地终端软件，从而缩小攻击面或辅助其他攻击。评论者 nuc1e0n 认为，依赖不可靠启发式进行自动检测本身就是一种隐私侵犯，建议改为向用户展示输出并询问其看到的内容。

**「社区讨论」** 评论者 Bender 称客户端泄露演示是其最喜欢的部分，并询问指纹识别代码是否会公开；an-unknown 提供了在线指纹演示的链接。piekvorst 则表示自己不使用传统终端模拟器，而是通过标准流连接 9term 和 Acme，以此说明不同工作方式下的泄露情况可能不同。

**标签**: `#security`, `#privacy`, `#terminal-emulators`, `#fingerprinting`, `#escape-sequences`

---

## 国际形势

<a id="item-world-affairs-1"></a>
### [古巴总统誓言绝不投降，多国谴责美国空袭哈瓦那](https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike) ⭐️ 9.0/10

古巴总统米格尔·迪亚斯-卡内尔周三表示，古巴绝不会向美国投降，并称美国对哈瓦那一处海军船厂的轰炸“完全荒谬”，因为古巴对美国不构成安全威胁。特朗普政府称此次空袭针对的是古巴的“攻击型无人机”设施，但古巴方面予以否认。多国领导人批评美国的军事行动，国际社会的反对声浪自 12 月 28 日空袭以来持续发酵。

rss · The Guardian World · 12月30日 19:22

**「背景」** 据媒体报道，美国于 2026 年 12 月 28 日对哈瓦那港发动空袭，特朗普称打击目标是古巴的“进攻性无人机和导弹项目”，并称 F-35 战机摧毁了哈瓦那船厂的无人机设施。古巴则谴责此次袭击非法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.cnn.com/2026/12/28/politics/us-strike-cuba-trump-hnk">What we know about the US strikes on Cuba | CNN Politics</a></li>
<li><a href="https://www.usatoday.com/story/news/state/2026/12/28/trump-cuba-military-strike-havana-naval-shipyard-drones-florida/93393662007/">Trump orders US strike on Cuba; F-35s destroy drone site</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strikes`, `#international condemnation`, `#great-power diplomacy`, `#Caribbean security`

---

<a id="item-world-affairs-2"></a>
### [霍尔木兹海峡再有油轮触雷起火，特朗普将开会讨论对伊军事行动](https://www.aljazeera.com/news/liveblog/2026/12/31/iran-war-live-more-tankers-catch-fire-after-hitting-strait-of-hormuz-mines?traffic_source=rss) ⭐️ 9.0/10

据半岛电视台 12 月 31 日的直播报道，霍尔木兹海峡又有油轮在触雷后起火。报道同时称，美国总统特朗普正准备与其团队会面，讨论对伊朗的作战事宜。中新网援引美国阿克西奥斯新闻网站、《今日美国》等外媒及美国官员的说法称，特朗普将于当地时间 12 月 30 日召开内阁级会议，讨论是否重启针对伊朗的大规模军事行动。上述油轮触雷消息来自报道转述，所给材料未提供独立核实或具体细节。

rss · Al Jazeera · 12月31日 00:00

**「背景」** 霍尔木兹海峡的油轮遇袭并非首次：据 CNBC 12 月 13 日报道，伊朗伊斯兰革命卫队海军称五艘油轮在海峡触雷起火，美方对此提出异议；据 CBS 新闻 12 月 2 日报道，革命卫队称一艘“不配合”的油轮在试图通过海峡时触雷起火爆炸。半岛电视台 12 月 18 日的报道则指出，油轮遇袭事件激增，同时一艘美国航母被留在海上，引发外界对美国能在霍尔木兹维持多久的疑问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/13/iran-strait-of-hormuz-tankers-mine-strikes.html">U.S. disputes Iran&#x27;s claim that five oil tankers hit mines ...</a></li>
<li><a href="https://www.cbsnews.com/live-updates/iran-war-trump-no-need-peace-deal-strait-of-hormuz-attacks-continue/">Iran claims more tankers hitting sea mines in Strait of ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/18/how-long-can-us-hold-out-in-hormuz-as-iran-pushes-back-against-blockade">How long can US hold out in Hormuz as Iran pushes back ...</a></li>

</ul>
</details>

**标签**: `#Iran`, `#Strait of Hormuz`, `#US-Iran relations`, `#maritime security`, `#energy security`

---

<a id="item-world-affairs-3"></a>
### [俄乌第二次 48 小时新年停火生效](https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

据塔斯社报道，俄罗斯国防部 12 月 31 日通报，俄军自当天零时 1 分至 2027 年 1 月 2 日零时 1 分，在特别军事行动整条交火线上实施临时停火。BBC 报道称，这是俄乌之间的第二次 48 小时新年停火，将持续至 1 月 1 日傍晚，此前双方均发动了致命打击。

rss · BBC World · 12月30日 21:03

**「背景」** 这是俄乌之间第二次 48 小时新年停火，此前双方在停火生效前仍互相发动致命打击。

**标签**: `#Russia-Ukraine war`, `#ceasefire`, `#diplomacy`, `#international security`

---

<a id="item-world-affairs-4"></a>
### [美战机轰炸古巴军事基地后，鲁比奥致电卡斯特罗之孙](https://www.theguardian.com/world/2026/dec/30/the-focus-on-the-family-is-intentional-the-castros-who-could-be-key-to-how-cuba-crisis-plays-out) ⭐️ 8.0/10

据《卫报》报道，美国战斗机于周一轰炸了古巴一处军事基地。数小时后，美国国务卿马尔科·鲁比奥致电劳尔·吉列尔莫·罗德里格斯·卡斯特罗（古巴国内以其家族绰号“El Cangrejo”即“螃蟹”称呼他）。据华盛顿方面的简报，通话简短，但传达了明确信息：“达成协议，否则将会有更多袭击。”协议内容据称包括古巴向美国开放经济，以及调整古巴政府高层职位。报道称古巴总统誓言绝不投降。上述细节来自简报和单一来源，且原文被截断，尚未得到独立核实。

rss · The Guardian World · 12月30日 19:58

**「背景」** 劳尔·吉列尔莫·罗德里格斯·卡斯特罗是古巴安全官员和政治顾问，也是前总统劳尔的孙子；据《纽约时报》报道，他同时担任古巴政府派驻特朗普政府的特使。古巴流亡记者罗兰多·卡塔亚曾表示，他“不具备谈判能力”，其角色以与祖父的亲近关系和在军方层级中的权力为特征。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ra%C3%BAl_Guillermo_Rodr%C3%ADguez_Castro">Raúl Guillermo Rodríguez Castro - Wikipedia</a></li>
<li><a href="https://www.nytimes.com/2026/12/29/us/politics/rubio-castro-cuba-strike.html">Rubio Spoke on Phone to Castro Grandson After U.S. Attack on Cuba</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strike`, `#diplomacy`, `#Castro family`, `#Marco Rubio`

---

<a id="item-world-affairs-5"></a>
### [乌克兰在停火开始前遭大规模导弹和无人机袭击](https://www.theguardian.com/world/2026/dec/30/ukraine-hit-by-huge-missile-and-drone-attack-on-eve-of-new-year-ceasefire) ⭐️ 8.0/10

俄罗斯在周三（12 月 30 日）对乌克兰发动大规模导弹和无人机袭击，袭击发生在圣诞节和新年期间三次短暂停火中的第二次停火开始前不久，致命打击在停火临近之际仍在持续。同日，美国总统特朗普表示，他早些时候与普京通话后有一种“强烈的感觉”，认为俄罗斯总统希望“和平”。这一和平意愿的说法来自特朗普本人的表述，目前没有独立证据证实。

rss · The Guardian World · 12月30日 23:18

**「背景」** 据路透社 12 月 11 日报道，普京已同意在跨年和东正教圣诞节期间（1 月初）停火；CNN 同日报道称，特朗普表示普京同意了两项临时假日停火。Politico 报道称，俄罗斯后来同意为 12 月圣诞节增加一项为期两天的停火。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/30/trump-putin-phone-call-01230798">Trump speaks with Putin before latest holiday ceasefire in ...</a></li>
<li><a href="https://www.reuters.com/world/europe/trump-says-russias-putin-has-agreed-holiday-ceasefire-2026-12-11/">Russia&#x27;s Putin agrees to a holiday ceasefire in Ukraine</a></li>
<li><a href="https://www.cnn.com/2026/12/11/politics/trump-putin-holiday-ceasefire">Trump says Putin has agreed to two temporary ceasefires in ...</a></li>

</ul>
</details>

**标签**: `#Russia-Ukraine war`, `#ceasefire`, `#US-Russia relations`, `#missile strikes`, `#diplomacy`

---

<a id="item-world-affairs-6"></a>
### [胡塞武装称袭击沙特两港口、机场及利雅得电站](https://www.theguardian.com/world/2026/dec/30/yemens-houthis-attack-saudi-ports-airport-and-power-station) ⭐️ 8.0/10

也门胡塞武装周三声称袭击了沙特阿拉伯境内四处目标，包括两座港口、阿卜哈机场以及首都利雅得的一座发电站。沙特当局尚未立即证实这些说法。此前数小时，一家英国海事机构报告称，一艘油轮在红海沿岸一座炼油厂附近被不明抛射物击中。

rss · The Guardian World · 12月30日 22:30

**「背景」** 胡塞武装是伊朗支持的也门武装组织，长期与沙特领导的联军交战，并多次宣称袭击沙特境内目标及红海航运。此次声称的袭击发生在英国海事机构报告油轮遇袭之后，但沙特方面尚未确认相关说法。

**「影响」** 若这些袭击得到证实，将扩大胡塞武装对沙特境内设施和红海航运的打击范围；目前沙特当局尚未确认，相关影响仍不确定。

**标签**: `#Yemen`, `#Houthis`, `#Saudi Arabia`, `#Red Sea shipping`, `#Regional security`

---

<a id="item-world-affairs-7"></a>
### [莫桑比克主教称逾 30 名基督徒遭斩首](https://www.bbc.co.uk/news/articles/cm3vvwq30vx2o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

一名天主教主教向 BBC 表示，在莫桑比克北部一个偏远村庄，枪手从三座教堂掳走人员后，已发现 34 具被斩首的遗体。该主教称遇害者超过 30 名基督徒。报道称，最新袭击已引发多国谴责，但未说明袭击者身份，也未提供独立核实或更多细节。

rss · BBC World · 12月31日 01:16

**「背景」** 莫桑比克北部德尔加杜角省长期存在伊斯兰武装叛乱，平民是主要袭击目标，主要叛乱派系为本土极端组织安萨尔·逊纳（Ansar al-Sunna），自 2018 年年中起与“伊斯兰国”中非省有关联。2020 年 11 月，武装分子在穆阿蒂德村杀害了 50 多名平民。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Insurgency_in_Cabo_Delgado">Insurgency in Cabo Delgado - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Muatide_massacre">Muatide massacre - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Mozambique`, `#insurgency`, `#religious violence`, `#Africa security`, `#international condemnation`

---

<a id="item-world-affairs-8"></a>
### [美联储会议纪要显示多数官员预计 2027 年继续加息](https://www.theguardian.com/business/2026/dec/30/federal-reserve-us-interest-rates-inflation) ⭐️ 7.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都认为 2027 年需要进一步加息，理由是通胀仍处于高位、经济预计将增长，且货币政策尚未收紧到足以抑制需求的程度。美联储在该次会议上一致同意加息 25 个基点，将政策利率区间上调至 4%至 4.25%，这是其年内最后一次会议。新的经济预测显示，官员们对今后数月是否需要再加息两次还是三次存在分歧。

rss · The Guardian World · 12月30日 21:20

**「背景」** 此次会议是美联储 2026 年的最后一次议息会议，纪要披露的是官员们对后续政策路径的判断，而非新的利率决定。纪要同时提到，部分官员对单次加息幅度超过 25 个基点持开放态度。

**标签**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#US economy`, `#interest rates`

---

<a id="item-world-affairs-9"></a>
### [以色列无人机袭击黎巴嫩北部叙利亚客运巴士](https://www.aljazeera.com/video/newsfeed/2026/12/31/aje-onl-nf_israeli-drone-strikes-syrian-bus-in-north-lebanon-301226?traffic_source=rss) ⭐️ 7.0/10

据半岛电视台报道，一架以色列无人机在黎巴嫩北部袭击了一辆叙利亚客运巴士。以色列方面据称表示，该巴士载有运往真主党的武器。报道未提供伤亡人数或官方确认细节，武器指控目前仅为以方说法。

rss · Al Jazeera · 12月31日 00:45

**「背景」** 半岛电视台 12 月 30 日报道称，以色列无人机当天在黎巴嫩第二大城市黎波里袭击了一辆叙利亚注册的客运巴士，这是自去年 6 月美国斡旋达成停火协议以来以色列首次袭击黎巴嫩北部。以色列第 12 频道同日称，被袭巴士载有走私武器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/30/israeli-strike-in-tripoli-marks-first-attack-in-northern-lebanon-since-june">Israeli strike in Tripoli marks first attack in northern Lebanon since...</a></li>
<li><a href="https://www.naharnet.com/">Naharnet — Lebanon &#x27;s leading news destination</a></li>

</ul>
</details>

**标签**: `#Israel-Lebanon`, `#Hezbollah`, `#Syria`, `#cross-border strikes`, `#Middle East security`

---
{% endraw %}
