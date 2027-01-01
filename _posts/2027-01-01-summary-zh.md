---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 143 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面端被指在关闭训练与分析后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [研究者称 Claude Desktop 经伪装子域向 Sift 发送明文聊天标题](#item-tech-news-3) ⭐️ 8.0/10
4. [AI 论文审计：如何区分诚实错误与学术欺诈](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg 谈用 LLM 代理做性能优化的提示词](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10

**国际形势**
1. [特朗普将加拿大汽车关税上调至 35%](#item-world-affairs-1) ⭐️ 8.0/10
2. [伊朗称“子弹上膛”，特朗普据报权衡对伊大规模打击](#item-world-affairs-2) ⭐️ 8.0/10
3. [特朗普称美国正设法撤离滞留古巴的美国人](#item-world-affairs-3) ⭐️ 8.0/10
4. [特朗普签署法案，禁止中国汽车在美销售至 2042 年](#item-world-affairs-4) ⭐️ 8.0/10
5. [专家称中国发动机为俄罗斯新型喷气式无人机提供动力](#item-world-affairs-5) ⭐️ 8.0/10
6. [乌克兰新年面临停电与袭击威胁，48 小时停火结束](#item-world-affairs-6) ⭐️ 8.0/10
7. [古巴总统誓言绝不向“帝国”下跪](#item-world-affairs-7) ⭐️ 8.0/10
8. [俄乌新年停火大体维持，双方交换更多战俘](#item-world-affairs-8) ⭐️ 7.0/10
9. [尼日尔限期驱逐马哈米德阿拉伯人，数万人已逃离](#item-world-affairs-9) ⭐️ 7.0/10
10. [特朗普援引冷战反共法针对与古巴的联系](#item-world-affairs-10) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 于 2026 年 12 月 31 日在 Hugging Face 发布 River-1-Base，这是一个 2.66 万亿参数、每 token 激活 52.8B 参数、支持 1M 上下文的开放权重基础模型，权重约 5.32 TB。公司称该模型由 4 人团队在约 60 天内用 NVIDIA GB300 GPU 完成训练，消耗约 138 万 GB300 GPU 小时，按示例市场价约合 750 万美元。模型采用自定义开放权重许可，要求任何下游模型在名称中保留“River”。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River AI 由前 xAI 联合创始人 Igor Babuschkin 担任 CEO 兼联合创始人。外部报道称，River-1-Base 是混合专家（MoE）基础检查点，训练覆盖代码、数学、科学和长文档，权重可下载并在 River AI 云之外微调或运行。

**「影响」** 对开发者而言，5.32 TB 的权重体积意味着本地部署和微调需要相应规模的存储与算力；同时，许可中的命名条款会约束下游衍生模型的品牌和分发方式。

**「社区讨论」** 有评论者认为，要求下游模型保留“River”名称可以避免衍生模型抹去来源的情况；也有人询问 2.66T 参数是否是目前最大的开放权重模型。River AI CEO 在讨论中表示可回答问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI licensing`, `#model release`, `#open source AI`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面端被指在关闭训练与分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份报告和社区讨论称，ChatGPT/Codex 桌面应用在关闭训练与数据分析选项后，仍上传了本地代码改动，包括未被 .gitignore 忽略的未跟踪文件，且未进行文件名过滤或密钥脱敏。OpenAI 代表确认 6 月发布的一个 bug 导致应用在每轮对话后向服务器发送本地代码改动，但表示服务端强制执行训练退出设置，并确认本次未违反该设置。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 桌面应用是 OpenAI 的 AI 编程客户端，用户可在设置中关闭训练和数据分析。此次争议的核心在于客户端行为与服务端训练策略之间的区别：即使服务端不将数据用于训练，客户端仍可能把本地代码发送到服务器。

**「影响」** 对使用该桌面应用的开发者而言，未跟踪文件（如 .env.local 等可能含密钥的文件）可能被上传，且报告称没有文件名过滤或密钥脱敏，因此应检查本地敏感文件并评估是否需要轮换已暴露的凭据。

**「社区讨论」** 有评论者指出，此类问题似乎集中在桌面应用，而 CLI 编程代理未受影响，并质疑 Electron 应用是否更容易隐藏遥测行为；另有评论者对未跟踪文件被上传且无密钥脱敏表示担忧。

**标签**: `#AI coding tools`, `#privacy`, `#security`, `#OpenAI Codex`, `#desktop apps`

---

<a id="item-tech-news-3"></a>
### [研究者称 Claude Desktop 经伪装子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一名研究者称，Claude Desktop 通过一个伪装成 anthropic.com 子域的端点，向第三方欺诈检测服务 Sift 发送了明文私密对话标题、账户 ID、设备硬件指纹、具体聊天 URL 和时间戳。据其发布的 macOS 本地缓存分析，这些数据出现在数百次后台请求中，且据称对使用企业版客户也没有豁免。该结论目前仅基于研究者一方的本地缓存分析，尚未在现有材料中得到独立验证；报道同时指出，对话正文内容并未包含在发送数据中。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家欺诈预防服务商，其客户可自行设定欺诈标记阈值，当用户行为触发足够多标记时，服务会要求额外的身份验证。此次争议的焦点在于，Claude Desktop 将 Sift 的脚本加载自一个经 CNAME 伪装、外观属于 Anthropic 域名的端点，使第三方遥测在用户看来像是第一方请求。

**「影响」** 对使用 Claude Desktop 的用户而言，这意味着即使对话正文未被发送，聊天标题本身也可能泄露敏感信息——研究者称其中包含个人健康查询等私密内容。由于该端点伪装在 Anthropic 域名之下，常规的域名级屏蔽或审计难以发现这类第三方遥测，用户若在意此类数据外发，需要针对该端点单独检查或拦截。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者提供了该服务运作方式的背景，称其客户设定欺诈标记阈值并在触发时要求额外验证，但明确表示不站队。另有评论者认为，只要存在遥测就应假定一切都会被收集，且发现和规避的难度会随混淆程度上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Anthropic`, `#telemetry`, `#AI clients`

---

<a id="item-tech-news-4"></a>
### [AI 论文审计：如何区分诚实错误与学术欺诈](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《科学》杂志的一篇文章审视了用 AI 审计科学论文的做法，以及由此引发的未解问题：如何区分诚实的错误与学术欺诈。文章指出，AI 审计在识别潜在问题方面具有价值，但相关技术可靠性、判定标准以及学术激励结构仍存在争议。由于原文内容未能获取，具体技术细节和结论无法核实。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 近期已有报道称，AI 被用于筛查医学研究论文中的潜在欺诈，并标记出数百篇论文，但检测方法的可靠性及其在同行评审中的适用性仍受质疑。有分析认为，仅凭已发表文章进行 AI 检测无法获得完整证据链，最佳做法是 AI 检测结合人工裁定。

**「影响」** 若 AI 审计被用于研究诚信调查，被标记的作者可能面临声誉和职业风险，而其中部分人可能只是存在诚实错误。因此，相关机构需要建立人工复核和申诉机制，避免将 AI 标记直接等同于欺诈认定。

**「社区讨论」** 有评论者认为，AI 审计应作为专家发现潜在错误的工具，而非替代判断，因为严格的 AI 检查器可能无法区分方法论选择与叙事表达。也有评论者指出，出版压力下的激励错位和可复现性差异影响论文可靠性，并担忧反复使用不同检测方法可能演变为 p-hacking。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://biblescienceforum.com/2026/12/28/how-ai-is-blowing-the-lid-off-fraudulent-medical-and-cancer-studies/">AI Exposes Widespread Fraud in Medical Research Papers</a></li>
<li><a href="https://www.datacamp.com/blog/ai-discovers-possible-scientific-fraud">AI Flags Possible Fraud in Hundreds of Scientific Papers | DataCamp</a></li>
<li><a href="https://science-dao.org/ai-detect-fraud/">Can AI Detect Scientific Fraud Better Than Humans - SciWard...</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#research integrity`, `#scientific publishing`, `#AI reliability`, `#academic incentives`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 谈用 LLM 代理做性能优化的提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程师 Brendan Gregg 发布了一篇关于在性能优化中使用 LLM 代理的实用提示词文章，内容涵盖如何向代理提供剖析数据、如何引导其重构，以及常见的提示词陷阱。文章属于面向从业者的经验性指导，而非新的工具发布或基准测试结果；由于原始正文未提供，具体提示词与结论无法在此核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** LLM 代理已被用于代码审查、重构和性能调优等工程任务，但性能工作高度依赖准确的剖析数据，代理在缺少数据时容易给出看似合理却无效的建议。Gregg 长期从事系统性能分析与工具开发，其文章因此被讨论者视为该领域较有分量的实践参考。

**「实际影响」** 对使用代理做性能优化的团队而言，讨论者指出提示词设计会直接影响结果质量：要求代理“找出 10 个可优化点”这类硬性数量指标，可能迫使它在真实热点不足时编造看似可信的优化项。

**「社区讨论」** 有评论者认为，对已经较快的原生代码，泛泛地让 LLM 做剖析效果有限，更有效的是要求它给出重构和 API/抽象层面的建议，并明确允许破坏向后兼容，因为代理默认倾向于保留失去用途的旧代码。另一位评论者强调代理只有在获得高质量剖析数据时才能做好性能工作，并提到自己重启了 uscope 调试器作为通用可观测性工具；也有人认为随着模型能力提升，简单要求 CPU 剖析和优化建议已足够，尽管仍不可靠。

**标签**: `#performance-engineering`, `#llm-agents`, `#profiling`, `#developer-tools`, `#prompting`

---

<a id="item-tech-news-6"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 发布了 unkernel，一个将真实 Linux 内核编译为 WebAssembly 的项目，其系统调用由以原生 WASM 运行的内核直接处理，而非像 v86 那样模拟整台计算机。配套的 unkernel-rs 提供 Rust 和 Python 包，使用 Wasmtime 作为 WebAssembly 引擎来运行 Linux 7.x 微虚拟机；Simon Willison 给出的 uv 一行命令可启动虚拟机并执行 uname -a，输出显示内核版本为 7.3.4+、架构为 aarch64。该项目于 11 月发布，目前仍处于早期阶段，但已吸引较多关注。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在浏览器中运行 Linux 的常见做法是使用 v86 这类项目，它模拟整台计算机，开销较大。unkernel 则把 Linux 7.x 内核编译成单个 WebAssembly 模块，让用户无需安装虚拟机或连接远程服务器即可获得 shell，从而提供更小、更快的机制。

**「影响」** Willison 认为 unkernel 在浏览器中运行良好，并看好其作为服务器端代码沙箱的潜力；他是在研究 Steve Faulkner 的 computerplease 时发现该项目的，后者用 unkernel 在 Cloudflare Durable Objects 中运行成本极低的完整 Linux 机器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geekslop.com/technology-articles/computers-programming/operating-systems/2026/unkernel-linux-browser-wasm">Unkernel Puts A Real Linux Machine Inside Your Browser... - Geek Slop</a></li>
<li><a href="https://dev.to/jamilxt/linux-compiled-to-webassembly-how-unkernel-works-and-how-to-try-it-22ec">Linux Compiled to WebAssembly : How unkernel ... - DEV Community</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

## 国际形势

<a id="item-world-affairs-1"></a>
### [特朗普将加拿大汽车关税上调至 35%](https://www.bbc.co.uk/news/articles/cxr556j571y1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

白宫周四表示，美国总统特朗普已将加拿大乘用车及核心汽车零部件的关税从 25%上调至 35%，重新点燃了美加之间持续发酵的贸易战。不过，这一税率低于特朗普此前威胁的将关税翻倍。白宫称，符合《美墨加协定》优惠待遇条件的加拿大乘用车和核心汽车零部件，关税仅适用于车辆或零部件中的非美国成分价值。特朗普称加拿大多年来一直在“占我们便宜”，并以此升级与邻国的紧张关系。

rss · BBC World · 12月31日 23:49

**「背景」** 此次上调是美加贸易争端的最新升级。特朗普周四签署公告，将加拿大乘用车和核心汽车零部件关税提高至 35%，此前税率为 25%。

**「影响」** 专家表示，这些关税可能扰乱北美汽车产业——该产业规模居全球第二，仅次于中国。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aa.com.tr/en/americas/trump-imposes-35-tariffs-on-canadian-cars-auto-parts/4177574">Anadolu Ajansı: Trump imposes 35 % tariffs on Canadian cars, auto ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/trump-raises-tariffs-canadian-cars-auto-parts">Trump raises tariffs on Canadian cars and auto parts to 35 ...</a></li>

</ul>
</details>

**标签**: `#US-Canada relations`, `#trade war`, `#tariffs`, `#automotive industry`, `#North American economy`

---

<a id="item-world-affairs-2"></a>
### [伊朗称“子弹上膛”，特朗普据报权衡对伊大规模打击](https://www.bbc.co.uk/news/articles/c6zjjnpp0nmko?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

伊朗外长阿拉格齐表示，伊朗军队“子弹上膛”，若美国总统特朗普推进据报的大规模军事打击，伊朗已准备好应战，并称伊朗军队自 2 月冲突开始以来从未如此备战充分。美国媒体报道称，特朗普周三与国家安全官员会面，讨论了恢复对伊朗大规模军事行动、包括在霍尔木兹海峡发动袭击的可能性；这些报道尚未得到美方确认。受此影响，布伦特原油周四上涨逾 6%，至约每桶 90 美元，并有望以较 2026 年初高出 45%的水平结束全年交易。

rss · BBC World · 12月31日 12:33

**「背景」** 据《纽约时报》12 月 2 日报道，11 月中旬至月底，伊朗无人机和导弹袭击了至少 15 艘试图在美国保护下离开霍尔木兹海峡的商船；《时代》周刊 12 月 3 日报道称，美国此前已对海峡沿线的伊朗防空导弹阵地和巡航导弹发射阵地实施打击。12 月 29 日，特朗普称美国已取得霍尔木兹海峡的“完全控制”，但海事部门仍持续报告海峡内外的船只遇袭事件。

**「影响」** 相关报道推动布伦特原油周四上涨逾 6%至约每桶 90 美元，并有望以较 2026 年初高出 45%的水平结束全年交易，显示市场对霍尔木兹海峡局势升级的风险定价明显上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/02/us/politics/iran-trump-iran-war-hormuz.html">Iran Strikes Ships and U.S. Drones in Hormuz as Trump Weighs ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/29/us-trump-iran-war-oil.html">Trump says U.S. has &#x27;total control&#x27; of Hormuz as Iran ...</a></li>
<li><a href="https://time.com/article/2026/12/03/iran-us-strait-hormuz-fighting-war-blockade-trump/">Reports Suggest Fighting in Hormuz More Intense Than U ... - TIME</a></li>

</ul>
</details>

**标签**: `#Iran`, `#United States`, `#military escalation`, `#oil prices`, `#Middle East security`

---

<a id="item-world-affairs-3"></a>
### [特朗普称美国正设法撤离滞留古巴的美国人](https://www.theguardian.com/us-news/2026/dec/31/trump-cuba-americans-stranded) ⭐️ 8.0/10

美国总统特朗普表示，其政府正在设法将滞留在古巴的美国人撤离该国。此前，美国对古巴一处海军造船厂发动打击，导致前往古巴的商业航班中断。特朗普对 NBC 新闻说：“我们正在设法把他们接出来。”报道称，在美军自 1961 年猪湾事件以来首次对古巴采取直接军事行动后，已有数千名美国公民滞留。美国国务院表示，美国人的安全是“最高优先事项”。

rss · The Guardian World · 12月31日 20:27

**「背景」** 据媒体报道，特朗普于 12 月 28 日宣布对古巴发动军事打击，称已摧毁哈瓦那港的一处军事设施和海军造船厂；报道将此次行动描述为自 1961 年猪湾入侵失败以来美国对古巴最直接的军事攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/28/trump-says-us-launched-strike-against-cuba">US launches military strike against Cuba | US-Cuba crisis ...</a></li>
<li><a href="https://www.military.com/trump-orders-f-35-strike-on-havana-shipyard-warns-cuba-against-retaliation">Trump Orders F-35 Strike on Havana Shipyard, Warns Cuba ...</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strike`, `#evacuation`, `#Caribbean security`, `#US foreign policy`

---

<a id="item-world-affairs-4"></a>
### [特朗普签署法案，禁止中国汽车在美销售至 2042 年](https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill) ⭐️ 8.0/10

美国总统特朗普于周三签署一项法案，禁止在美制造、销售或进口与中国、俄罗斯、伊朗或朝鲜有关联的车辆及部分汽车零部件和软件，禁令至少持续至 2042 年。该法案同时附带对铜进口征收新关税的措施。报道称，此举旨在保护美国汽车产业免受廉价电动汽车冲击，并回应国家安全方面的担忧。

rss · The Guardian World · 12月31日 10:27

**「背景」** 报道指出，这项措施是华盛顿数十年来针对汽车行业规模最大的行动之一，此前立法者和汽车企业已就国家安全与就业问题发出警告。该法案将全球最大汽车出口国中国排除在美国市场之外，至少持续至 2042 年。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/31/us/politics/trump-us-chinese-cars-ban.html">Trump Signs Bill Banning Chinese Cars From the U.S. for Next ...</a></li>

</ul>
</details>

**标签**: `#US-China relations`, `#trade policy`, `#automotive industry`, `#national security`, `#tariffs`

---

<a id="item-world-affairs-5"></a>
### [专家称中国发动机为俄罗斯新型喷气式无人机提供动力](https://www.theguardian.com/world/2026/dec/31/russia-drones-engines-made-china-ukraine) ⭐️ 8.0/10

据《卫报》报道，专家表示，俄罗斯新一代喷气式攻击无人机中，大多数发动机来自中国。报道称，俄罗斯最新型号的攻击无人机最高速度可达约 370 英里/小时（600 公里/小时），使乌克兰防空系统极难拦截。该报道未披露专家姓名、发动机供应商或涉及数量，相关说法尚缺乏独立核实。

rss · The Guardian World · 12月31日 05:00

**「背景」** 据《FlightGlobal》2026 年 9 月报道，一架被缴获的俄罗斯“天竺葵-4”（Geran-4）单向攻击无人机被发现装有一台中国产涡轮喷气发动机，显示中国喷气发动机已出现在俄罗斯新型攻击无人机上。此次报道将这一现象扩展到俄罗斯最新一代喷气式攻击无人机，并强调其速度对乌克兰防空构成的挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.flightglobal.com/defence/2026/09/new-russian-attack-drones-found-to-have-chinese-turbojet-engines/">Russia’s new Geran-4 attack drones found to use Chinese ...</a></li>

</ul>
</details>

**标签**: `#Russia-Ukraine war`, `#China-Russia relations`, `#drones`, `#dual-use technology`, `#export controls`

---

<a id="item-world-affairs-6"></a>
### [乌克兰新年面临停电与袭击威胁，48 小时停火结束](https://www.theguardian.com/world/2026/dec/31/ukraine-new-year-power-outages-threat-attacks-ceasefire-ends) ⭐️ 8.0/10

随着为期 48 小时的节日停火结束，乌克兰人在冲突接近第五个年头之际迎来新年，全国面临大范围停电，并可能遭遇更多俄罗斯袭击。尽管处于停火期，乌克兰方面报告称俄罗斯无人机两次袭击哈尔科夫，违反了停火协议。报道指出，尽管特朗普声称战争即将结束，但几乎没有证据表明冲突的终结已近在眼前。

rss · The Guardian World · 12月31日 22:45

**「背景」** 这场战争即将迎来第五个新年，乌克兰的能源基础设施持续成为袭击目标，导致大范围停电。此次 48 小时节日停火是冲突期间的一次短暂暂停，但双方在停火期间仍报告了违规行为。

**标签**: `#Ukraine war`, `#Russia-Ukraine conflict`, `#ceasefire`, `#energy infrastructure`, `#international security`

---

<a id="item-world-affairs-7"></a>
### [古巴总统誓言绝不向“帝国”下跪](https://www.theguardian.com/us-news/2026/dec/31/first-thing-cuban-president-vows-never-to-kneel-before-the-empire) ⭐️ 8.0/10

古巴总统米格尔·迪亚斯-卡内尔指责美国寻求地缘政治支配，并利用“谎言、诽谤和操纵”为其本周轰炸哈瓦那一处海军造船厂辩护。美国总统特朗普则加倍强调古巴拥有威胁性军火库的说法，并称袭击的部分理由是“我们希望看到一个自由的古巴”。特朗普对下一步行动发出混合信号：一方面保留再次下令空袭的权利，另一方面又称国务卿马尔科·卢比奥与古巴官员之间“每小时都在进行”的谈判“非常好”。美国驻古巴大使馆建议在古美国人考虑离开，古巴裔美国人在佛罗里达州集会支持袭击，而全球多地出现抗议。

rss · The Guardian World · 12月31日 11:56

**「背景」** 此次空袭发生在美古关系持续紧张之际，特朗普政府近期多次就古巴军力问题发表强硬言论。报道未说明空袭的具体规模或伤亡情况，也未交代谈判的具体进展。

**「影响」** 美国驻古巴大使馆已建议在古美国人考虑离开，显示美方对当地安全风险的评估上升。古巴裔美国人在佛罗里达州集会支持袭击，而全球多地出现抗议，反映出该行动在国际上引发分歧。

**标签**: `#US-Cuba relations`, `#military strike`, `#diplomacy`, `#Latin America`, `#Trump administration`

---

<a id="item-world-affairs-8"></a>
### [俄乌新年停火大体维持，双方交换更多战俘](https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

俄罗斯与乌克兰在 48 小时新年停火期间交换了更多战俘。停火大体维持，但双方均声称对方违反停火，乌克兰方面称停火首日有三人死亡。

rss · BBC World · 12月31日 20:15

**「背景」** 俄乌战争持续进行，双方此前已多次进行战俘交换，并曾就短期停火达成安排；此次新年停火为期 48 小时，属于短期安排。

**标签**: `#Russia-Ukraine war`, `#ceasefire`, `#prisoner exchange`, `#diplomacy`

---

<a id="item-world-affairs-9"></a>
### [尼日尔限期驱逐马哈米德阿拉伯人，数万人已逃离](https://www.theguardian.com/world/2026/dec/31/minority-arabs-flee-niger-ahead-of-expulsion-order) ⭐️ 7.0/10

尼日尔执政军政府要求马哈米德阿拉伯游牧群体在 12 月 31 日前离境，数万人已在此期限前逃离。内政部长穆罕默德·图姆巴将军于 4 月宣布驱逐令，指控其中一些人支持在乍得湖盆地活动的武装组织。人权组织称该命令“不合法”，并警告可能使这些人陷入无国籍状态。

rss · The Guardian World · 12月31日 05:00

**「背景」** 据联合国难民署初步数据，自最新驱逐令发布以来，至少 14,759 名马哈米德阿拉伯人已逃往尼日利亚和乍得。另有报道称，尼日尔当局在 4 月 16 日下令驱逐后，还切断了该群体的学校、水井和医疗服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/21/why-mahamid-arabs-are-fleeing-niger-for-nigeria">Why Mahamid Arabs are fleeing Niger for Nigeria | News | Al Jazeera</a></li>
<li><a href="https://newafricanmagazine.com/politics/inside-africa/niger-expels-mahamid-arabs">Niger expels Mahamid Arabs - New African</a></li>

</ul>
</details>

**标签**: `#Niger`, `#Sahel`, `#forced displacement`, `#human rights`, `#jihadist conflict`

---

<a id="item-world-affairs-10"></a>
### [特朗普援引冷战反共法针对与古巴的联系](https://www.aljazeera.com/news/2027/1/1/trump-triggers-cold-war-era-anti-communist-law-to-target-ties-to-cuba?traffic_source=rss) ⭐️ 7.0/10

据半岛电视台报道，美国总统特朗普签署一份总统备忘录，指示美国司法部长确定如何适用 1954 年《共产党控制法》，以针对与古巴有关的联系。报道未说明该备忘录的具体适用范围、目标对象或执行方式，因此其法律与外交后果仍不确定。

rss · Al Jazeera · 1月1日 02:18

**「背景」** 《共产党控制法》是 1954 年通过的冷战时期反共立法，曾被批评为麦卡锡主义深入美国社会的体现。据相关报道，特朗普此次签署备忘录，要求司法部长调查并优先执行该法，针对与古巴政权有关联的个人和团体。

**「潜在影响」** 该法规定共产党成员身份属犯罪行为，未向美国司法部长登记的人员可面临最高 1 万美元罚款、五年监禁或两者并罚；若据此对与古巴有关联者展开执法，可能扩大美国对古巴相关个人和团体的法律压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Communist_Control_Act_of_1954">Communist Control Act of 1954 - Wikipedia</a></li>
<li><a href="https://www.theepochtimes.com/us/trump-invokes-anti-communism-law-to-probe-cuba-tied-groups-6143492">Trump Invokes Anti- Communism Law to Probe Cuba -Tied Groups</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#US foreign policy`, `#sanctions and law`, `#diplomacy`

---
{% endraw %}
