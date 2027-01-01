---
title: "2026 AI Coding 个人回顾：模型、额度、Harness 与多智能体"
subtitle:
author: Zhenghao Wu
description:
featureimage:
unsplashfeatureimage:

publishDate: "2026-12-31T01:37:00+00:00"
lastmod:
draft: false
status: Finished
# In Progress, Staging, Finished, Lagacy

showmeta: true
hidereadtime: false
toc: true
math: false
charts: true
gallery: true
showinfocard: true
enablecomment: true

series:
previous:
next:

confidence: highly likely
# certain, high, highly likely, likely, possible, unlikely, rare, unknown
importance: 8
# 0-9

tags:
  - AI Coding
  - Coding Agent
  - Multi-Agent
  - LLM
  - Harness
  - 年度回顾

categories:
- Note

# type: file, link, image, and others
extramaterials:
# - type: file
#   name: placeholder
#   url: #

copyright: by
# inherit cc0 by bysa bync byncsa bynd byncnd unsplash
---

这一年，大语言模型演进得太快，让人印象深刻，以至于让我想写下一篇回顾文章。

把今年一整年的 Git Commit 记录和 AI Token 用量放到同一条时间轴上，能看到一个明显的反差：全年消耗了超过 500 亿 Token，提交的变更越来越多，但手写的代码越来越少，对代码库的掌控感也在下降。

{{< section layout="page" >}}
{{< include-html "chart-reveal.html" >}}
{{< include-html "agent-tokens-2026.html" >}}
{{< section "end" >}}

今年大模型更新更密、工具调用能力更强。年初 OpenClaw（ClawBot）带动了 Agent 的普及，到年底，同时运行多个 Agent 并行开发已成常态。但重度依赖这套工作流后，实际体验远不如发布会展示得顺畅。代码生成本身变得廉价且快速，开发瓶颈随之转移到了算力配额、工具链复杂度，以及开发者自身的调度与审查精力上。

结合这一年的使用数据和工作流变化，下面从四个层面复盘 2026 年的变化。

## 模型层：迭代加速、跑分失真与能力下沉

把今年主流厂商的发布记录放在同一张图里，头部闭源模型几乎没有平台期，轮番刷新能力上限，其余厂商也在高频跟进。过去以半年为单位的迭代周期，今年被压缩到了按月甚至按周计。

{{< section layout="page" >}}
{{< include-html "model-releases-2026-eci.html" >}}
{{< section "end" >}}

发布频率加快后，Benchmark 对实际体验的解释力正在快速衰减。去年各家主攻上下文窗口扩展，从 200K 推到 1M，落到日常开发中，绝大多数人既没有那么长的任务，也缺乏足够的 Token 资源去系统地验证其提升。今年的综合评测面临类似的问题：新模型发布后，大家仍会第一时间看 AAII 和 ECI 的最新分数，但几分的差距越来越难映射到真实体感。

基准本身的失真也更突出。年初 [OpenAI 停报了 SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)，年中又[撤回了对 SWE-bench Pro 的推荐](https://openai.com/index/separating-signal-from-noise-coding-evaluations/)，反映了这类基准普遍存在数据污染和测试用例缺陷。同时，评测结果高度依赖外围配置：在 Terminal-Bench 这类测试中，同一个模型只换一套 Harness 或调整推理档位，分数就能差出 20 个百分点以上。{{%sidenote "terminal-bench-harness" %}}
Buchanan, E. Kelly, et al. "Benchmarks as software: Terminal-Bench and the case for continuous benchmarks." arXiv preprint arXiv:2611.08417 (2026).
{{% /sidenote %}}

权威榜单参考价值减弱后，社交媒体上的片面测试反而更容易传播。我印象最深的离谱例子是：有人仅凭 10 条 DeepSWE 样本，得出匿名测试模型 Ox Alpha（80%，后确认是智谱的 GLM-5.3-Flash）领先 Claude Fable 5（65%）的结论，随后被自媒体反复转发。

实际使用下来，各家旗舰各有侧重，目前没有哪个模型能够全面领先：

- Claude 在页面设计和视频生产上优势明显，one-shot 直接出可用结果的能力很强。
- GPT 在能力与耗时的权衡上做得很好，兼顾质量和速度。
- Gemini 的世界知识和语言能力一直在线，在现在越来越难读懂 AI 生成文本的环境里，反而显得很清爽。

抛开零碎的跑分波动，今年模型能力本身有两条清晰的演进路径。

{{< figure layout="gutter"
  src="https://metr.org/assets/images/q4-2026-capability-update/1538c0aed3784eee.svg"
  alt="METR 评测中，AI 模型能独立完成的任务所对应的人类工作时长逐年增加。"
  caption="METR 用人类完成同一任务所需的时间来衡量任务跨度。今年，这一跨度大约每三四个月就翻一倍。"
>}}

- 第一条是连续自主工作的时长显著拉长。相比单轮写出一段漂亮代码，今年模型最大的进步在于长程任务的稳定性：能自己读仓库、跑测试、看报错、连续推进多轮修改而不跑偏。METR 追踪的[任务时间跨度](https://metr.org/blog/2026-11-20-q4-2026-capability-update)今年保持着每三四个月翻一倍的节奏，虽然评测数字落到真实复杂工程里依然要打不少折扣，但正是这种长程执行能力，让 AI Coding 从去年的对话补全彻底跨进了 Agent 工作流时代。

{{< figure layout="gutter"
  src="https://api-docs.deepseek.com/img/v4.1_261017_perf_cost_en.png"
  alt="DeepSeek V4.1-Flash-1017 与其他模型在 DeepSWE 1.1 的任务成功率和推理成本对比。"
  caption="DeepSeek V4.1-Flash-1017 能用更低的成本更好地完成任务（DeepSWE 1.1 数据集）。"
>}}

- 第二条是中杯模型与 Flash 模型追平甚至反超上一代旗舰，能力明显向低延迟、低成本区间下沉。以 DeepSeek 为例，9 月发布的 DeepSeek V4.1 Flash 在多项基准测试中超过了自家参数规模更大的 V4 Pro；10 月推出的 V4.1-Flash-1017 进一步提高了任务成功率，缩短了输出长度与执行时间，推进了性能与成本之间的帕累托前沿，呼应了社区常说的“DeepSeek 斩杀线”。{{%sidenote "deepseek-pareto-curve" %}}当一个模型能够以极低的成本，交付接近旗舰模型的结果时，那些价格更高、能力却没有明显优势的模型，便逐渐失去了作为日常默认选项的理由。{{% /sidenote %}}与此同时，得益于 Flash 模型较低的激活参数和推理优化，推理平台已能提供每秒数百乃至上千 Token 的输出速度。这使 Flash 模型尤其适合承担 Agent 工作流中的高频执行环节，如代码修改、工具调用、测试与迭代。



{{< figure layout="gutter"
  src="https://epoch.ai/assets/images/data-insights/laptop-open-models-eci-gap/laptop-open-models-eci-gap.png"
  alt="Epoch AI 统计显示，40B 参数以下、可在笔记本本地运行的开源模型，平均仅落后闭源前沿不到一年。"
  caption="Epoch AI 统计显示，40B 参数以下、可在笔记本本地运行的开源模型，平均仅落后闭源前沿不到一年。"
>}}

开源和端侧模型同样在快速逼近。尽管年底闭源前沿再次拉开分差，但开放权重模型在秋天已追平年初闭源旗舰的水平。Epoch AI 12 月的统计显示，40B 参数以下、可在笔记本本地运行的开源模型，平均仅落后闭源前沿不到一年。一年前的顶级模型能力，如今已经可以在本地直接运行。

## 订阅层：包月制松动、额度重置与心态反转

模型长程自主执行能力成熟后，Coding Agent 的用量迅速攀升。据 [OpenRouter 统计](https://openrouter.ai/state-of-ai/2026#ch-0)，全平台 Token 消耗达到 3.1 Quadrillion（千万亿）级别，是去年的 25 倍。过去两年，厂商习惯用 20 美元的固定月费覆盖日常使用，这套定价建立在代码补全和单轮问答的用量假设上，进入 2026 年开始全面承压。

我记得年初还能通过 GitHub Copilot 学生计划按次数调用最前沿的模型，到了 3、4 月，计费模式集中转向。几家主流 AI 编程工具相继收紧额度、调整模型访问权限，并切换到按 token 用量的计费机制：

- Anthropic 加快了用户在高峰时段的五小时额度消耗速度。[(TechRadar)](https://www.techradar.com/ai-platforms-assistants/claude/claude-is-limiting-usage-more-aggressively-during-peak-hours-heres-what-changed)
- Cursor 对旧版团队和企业方案将前沿模型划入 Max Mode，消耗速度明显加快 [(Cursor Forum)](https://forum.cursor.com/t/megathread-frontier-models-moving-to-max-mode-for-legacy-team-enterprise-plans/155053)。
- GitHub Copilot 调整订阅，从按次数计费转型用量计费。[(GitHub Blog)](https://github.blog/2026-04-08-github-copilot-is-moving-to-usage-based-billing/)
- OpenAI 推出 100 美元的 Pro 档位，并对独立 Codex 席位转向按量计费[(OpenAI Help)](https://help.openai.com/en/articles/6825453-chatgpt-release-notes#new-pro-plan-options)。

在订阅额度普遍收紧的背景下，OpenAI 也开启了“大重置时代”。

{{< include-html "reset-calendar.html" >}}

Codex 负责人 Tibo 几乎借各种节点触发 Reset：发布新模型、更新产品功能、出现服务故障，有时甚至在没有更新时也会重置。10 月 OpenAI 还推出过为期 28 天的活动，每天发布一项产品改进或重置一次额度，有时两者并行。

对重度用户而言，频繁的 Reset 确实显著提高了订阅性价比。但到了年底，X 和 Reddit 上对 Reset 的批评反而越来越多。

原因之一在于各家实现机制不同。Anthropic 和 Google 在补充额度时保留原有的刷新时间，而 OpenAI 的 Reset 会连同 7 天的使用周期一起重置。对可以自选兑换时间的 Banked Reset 来说问题不大，但对官方不定期推送的 Global Reset 而言就会带来反效果。经常有用户反映重置与自己的自然刷新时间重叠；圣诞节的几次重置也让用户抱怨，自己剩余 99% 的周额度被重置到了 100%，下一次正常刷新却被推迟了。

频繁的 Reset 也在客观上刺激了 Token 消耗：既然不确定明天会不会重置，今天省下额度就失去了意义。

当然，额度用完后也可以直接换一家。至少从今年的情况来看，程序员对模型厂商几乎没有忠诚度。

年初还在研究 Claude Code 各种使用技巧的人，几个月后可能就成了 Codex 的重度用户；Gemini 模型的能力重回前沿，大家立马把订阅预算转向谷歌。一次新模型发布、一次额度调整，甚至一次竞争对手的限时促销，都可能成为迁移的理由。过去大家可以为了 Vim 和 Emacs 吵上几十年，现在一个 Coding Agent 能不能在开发者的机器上留存半年都不好说。

![xkcd: Real Programmers](https://imgs.xkcd.com/comics/real_programmers.png)

这种低忠诚度推动了 [OpenCode](https://github.com/anomalyco/opencode/)、[Pi](https://github.com/earendil-works/pi) 等与模型供应商相对解耦的 Coding Agent 发展。开发者可以保留熟悉的操作习惯、工具配置和工作流，随时按模型能力、价格和剩余额度切换底层供应商。

这也解释了为什么各家模型厂商今年都在积极构建自家的 IDE、桌面客户端、Skills 生态和自动化工具。模型的领先优势往往只能维持几周，但让开发者迁移耗时数月搭建的工作流和记忆，成本要高得多。

## Harness 层：迁移成本、技术折旧与通用运行时

相比频繁切换模型和订阅，换掉一套磨合好的 Harness 阻力要大得多。

{{< figure layout="gutter"
  src="stackoverflow-dev-survey-2026-ai-ai-tool-switch.svg"
  alt="2026 年开发者更换 AI 工具的主要原因及其占比。"
  caption="尽管 AI 工具在过去一年经历了快速迭代，仍有约三分之一的受访开发者没有更换工作中使用的 AI 工具。（Stack Overflow Developer Survey 2026）"
>}}

一个 Anthropic 的重度用户，往往同时依赖 Claude 模型和 Claude Code 这套 Coding Harness。即使底层使用同一个模型，不同 Harness 在系统提示词、工具调用设计、上下文压缩策略和权限交互方式上的差异，也会带来不同的使用体验。长期使用积累下来的 Skills、Hooks、MCP 配置和操作习惯，在迁移时都可能需要重新适配。

这里存在一个结构性矛盾：模型厂商希望用自有 Harness 和软件生态绑定用户，对冲模型同质化，甚至通过锁定订阅的适用范围来绑定用户；第三方 Harness 则试图屏蔽底层差异，降低更换模型的成本。两者之间的博弈今年越来越明显。

今年的[标准化工作](https://aaif.io/projects)也在尝试降低这类迁移成本。继 MCP 和 Agent Skills 之后，8 月发布的 [Agent Plugins 1.0](https://agent-plugins.org/) 进一步统一了两者的打包形式，使部分扩展能力可以跨 Harness 分发和复用。[Claude Code 兼容 AGENTS.md 文件](https://claude.com/changelog/claude-code-reads-agents-md)也结束了项目提示词文件混乱的局面。

模型的快速迭代也在不断改写 Harness 的设计，许多早期工程优化正在迅速折旧。回想 2025 年的 Cline，其[系统提示词](https://github.com/cline/cline/blob/5d8172a25f7ccd2e69ce2b1c86e360e6b0be7444/src/core/prompts/system.ts)详细规定了如何拆解任务、选择工具、根据上一次调用结果决定下一步操作，以及在什么条件下结束任务。现在看，其中相当一部分控制逻辑已经不再需要显式约束。Anthropic 今年 4 月发布的 [Managed Agents](https://www.anthropic.com/research/managed-agents) 也提到了这一点。Sonnet 4.5 在上下文接近上限时倾向于提前结束任务，研究人员为此专门设计了上下文重置机制；但换用 Opus 4.5 后，这个问题不再明显，原有机制反而成了额外负担。复杂的 Harness 还可能引入不必要的推理开销。[HarnessTax](https://arxiv.org/abs/2612.05657) 使用 Claude Fable 5 进行 Terminal-Bench 4.0 测试时，Claude Code 的推理成本达到了 Pi 的 2.1 倍，而两者的任务成功率并无统计显著差异。

随着 Agent 自主执行时间拉长，以及后台任务与定时任务的普及，维持 Agent 持续在线成为新需求。今年不少重度用户为了保持 Agent 持续运行，开始随时随地抱着开着盖的 MacBook Pro 跑任务，并开始利用闲置电脑、搭建家庭服务器，来扩大规模。

这一长期运行的需求在个人 Agent 场景下尤为明显。年初流行的 OpenClaw 主要依赖用户自行部署和维护的常驻主机，而下半年推出的 Meta [Muse](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse) 和 OpenAI [Dots](https://openai.com/index/introducing-dots/) 则直接提供了独立的云端计算环境。厂商现在托管整个个人 Agent 的运行环境，用户不再需要自行维护环境。这并不是新鲜东西，之前 OpenAI 在推出 Computer Use Agent 时就尝试推广云端运行的模式。现在随着模型能力的提升，这一模式才变得真正实用。这种拥有个人秘书的感觉很“上瘾”，我预感接下来会看到云端个人 Agent 的使用场景的拓展与普及。

## Multi-Agent 层：并行边界、协作冲突与认知流失

年初借着 Antigravity 和 GitHub Copilot 慷慨的 Claude 模型额度 {{%sidenote "copilot-sidenote" %}}
老版本的 Antigravity 和 Visual Studio Code Copilot 插件的用量无法被 ccusage 插件识别，前面的年度总 token 统计中是不包含这些消耗的。所以今年的用量可能还要再多一点。
{{% /sidenote %}}，我通过 [Oh My OpenCode](https://github.com/code-yeongyu/oh-my-openagent) 体验了 Multi-Agent 在复杂任务上的潜力。年中 Codex 引入 Ultra 档位时，[OpenAI 也单独展示了不同 Agent 数量下的性能曲线](https://openai.com/index/gpt-5-6/)，部分任务的效果得到了进一步提升。

不过，真正促使我开始大规模并行使用 Agent 的原因要朴素得多。单个 Agent 自主执行任务的时间越来越长，加上前面提到的频繁 Reset，有时候仅靠一个 Agent，确实很难在短时间内消耗掉手头的额度。

目前我通常会同时推进多个项目，但每个项目只推进一项需求。这多少延续了过去多人协作开发时的习惯，尽量避免并发修改相同的文件。Git Worktree 虽然提供了工作目录隔离，但维护多份开发环境也有额外的资源开销，光是 React 项目每个 Worktree 都要维护一份独立的 node_modules，开销就不小。

单项变更内部的并行则灵活得多。早期查看 Sub-agent 的工作记录时，比较常见的用途是探索代码库，减少工具调用对主 Agent 上下文的占用。现在则可以在任务定义明确的情况下，派遣 Sub-agent 直接进行具体功能的开发。

对于复杂的开发任务，我自己也搭建了分层调度架构的 Agent Swarm 工作流，分别使用闭源和开放权重模型：思路是最强的模型使用高推理档位，只负责任务规划和派遣（Orchestrator），速度快的模型接收并执行具体任务（Worker）。涉及多个子系统的大规模重构时，我会为每个子系统分配独立的 Orchestrator，负责各自的任务拆解、调度和问题回应，下层 Agent 完成具体实现，从而提高执行效率。

这套工作流运行起来后，具体的任务分配已经很少需要我干预了。但多个 Agent 往往依据同一份技术方案并行开发，前期的一项设计偏差，到了验收阶段可能已经涉及多个子系统的返工。几个项目同时推进下来，最消耗我精力的环节反而是技术方案的审查。

今年尝试过一段时间 [GitHub Spec Kit](https://github.com/github/spec-kit) 的规格驱动开发（Spec-Driven Development），但整套流程光学习对个人开发就非常繁复，后来逐渐简化为 PRD（产品需求文档）和 ADR（架构决策记录），由 Agent 根据需求和现有代码库起草技术方案。

但模型生成的设计文档往往过于冗长，加上个人开发中相当一部分需求只有一个模糊的概念，很难在实际使用前确定具体的功能形态。我也越来越倾向于让 Agent 先完成实现，再根据使用体验调整需求。

经常出现的情况是，最终实现与我的预期相差甚远，回头查阅 ADR 却发现 Agent 完全遵循了原有的设计，反倒是我新提出的修改要求与已有的设计决策产生了冲突。{{%sidenote "context-conflict" %}}这让我想到最近几次 Claude 模型发布后，官方现在都建议简化以往冗长的提示词要求和约束，让模型自由发挥来达到最佳的效果。另外就是 context drift（上下文漂移）的现象，AGENTS.md 文件里面描述的情况已经和实际的代码库产生了偏差，导致其中的错误信息导致 Agent 在工作时需要“左右脑互搏”，浪费了很多时间。
{{% /sidenote %}}

这也是开篇提到的代码库掌控感下降的一个缩影。今年部分个人项目的设计文档比过去任何时候都要完整，但我对这些设计背后的取舍，反而越来越陌生。

## 写在 2026 年底

回看这一年，很难说自己到底比过去轻松了多少。Vibe Coding 最初只是我用来偷懒的工具，帮我捡起以往未完成的项目，也允许我试试各种异想天开的新点子；但慢慢地，它变成了我不得不认真学习、更好地去驾驭的东西，因为不用它，效率就不够高。也许未来某一天我们都会被它取代，但至少现在，总得努力成为那个不被取代的人。代码确实越写越快，但人并没有从繁琐里彻底解脱出来，只是把精力花在了别的地方。对我来说，2026 年更像是一段略显仓促的适应期：在产出突然放大、对细节的掌控感却不断稀释的拉扯里，重新摸索自己做项目的节奏。

不过，这种紧迫感和陌生感背后也有另一面。当写代码不再有那么高的门槛，Personalized Software 的时代已经来临（虽然也有很多 AI Slop，而且同质化严重，就像程序员都会开发的三件套：记账、笔记、Todo List）。许多原本由时间和精力划定的边界开始松动，人的注意力也终于有机会从具体实现里抽出来，投向更深更远的问题。

对于 2027 年，我依然抱有很高的期待。过去一年，我更多是在用 AI 解决自己已经熟悉的问题。接下来，我更期待它能帮助我进入一些过去没有能力涉足的领域，甚至参与新知识的发现与创造。如果这场变革真的会像一些 AI 研究者预测的那样深刻，我希望自己不仅能够适应它，也能够参与塑造它。
