+++
title = "无何有之乡"
description = "半年之后再看 bub 与 tape.systems：从自进化、无尽会话到新一代 Agent Infra 的底层原语。"
date = 2026-06-28
slug = "land-of-nowhere"

[taxonomies]
tags = ["agent", "bub", "tape", "context", "infra", "architecture"]

[extra]
lang = "zh"
+++

> 今子有大树，患其无用，何不树之于无何有之乡，广莫之野…… ——《庄子·逍遥游》
>
> 半年之后再回头看 [bub](https://github.com/bubbuild/bub) 和 [tape.systems](https://tape.systems)，想聊聊我对自进化和 Agent Infra 这些话题的一些看法。

## 两个问题

前些日子就已经想写些内容了，一直犹豫着没有起笔，但最近刚好有两个问题我觉得很有意思：

- 问题一：tape 是不是只是生造的概念
- 问题二：bub 会考虑实现一些自进化的能力吗

第一个问题很好解释。在表征问题的过程中，必然要引入恰当的抽象和概念。Tape 提供了一个简单健壮的抽象模型，可以用来表达 Agent 上下文里常见的主要概念：会话、主题、记忆、上下文共享（Team）等等。尽管看起来像是一个生造的词条，但并非无根之木、无源之水。

在设计上，Entry 和 View 都是相当通用的表达，Anchor 和 Handoff 是一组成对出现的概念，在其他 Agent 中也有采用，转述成 Checkpoint 就很好理解。至于 Tape 自身的命名，则和它的形式有关——作为可观测性的近似产物，采用追加记录的方式处理输入，像 [papercomputeco/tapes](https://github.com/papercomputeco/tapes) 和 [ServiceNow/TapeAgents](https://github.com/ServiceNow/TapeAgents) 也同样用了 tape 这个词。

第二个问题反而让我有些困扰，毕竟该如何定义 Agent 的自进化呢？作为一个能够写程序的 coding agent，bub 以及类似的其他造物，都可以分析自己的运行轨迹，删去干扰记录，找出指令遵循的模式，再把可复用的提示词和执行逻辑沉淀成定时任务。做梦、蒸馏、结晶这些容易带来 aha moment 的功能确实需要精心设计，它们把原本被动依赖人输入的过程，包装成看起来颇具主观能动性的结果，也能提供不少情绪价值。

但我想，“自进化”大概是从我们把用户行为偏好称作“记忆”开始偏离轨道的——毕竟面向一般用户，总需要一个更有感知和号召力的名字。如果真的要讨论进化，我反而更关心怎样更有效地把这些 Agent Trace 表征出来，用来改进模型本身，[badlogic/pi-share-hf](https://github.com/badlogic/pi-share-hf) 就是一个很好的例子。毕竟 Agent = Model + Harness，只是当下我并不在局中。

但这不是这几个月的全部。

## 无尽的长会话

最开始试图讨论 Tape 的时候，只是为了描述一个无限长的会话，原因很简单：管理大量会话列表本身就是件很困难的事，而且你经常需要召回其中的部分片段。

彼时的我并不认为记忆是一个好机制，有两个原因：

- 当时市面上大多数记忆产品，只是大模型加持下的用户画像，生成产物的校准是个已知难题。
- 倘若只有一个有效会话，为了解决跨产品或跨会话偏好积累而引入的系统，很可能是过度设计的。

以结构化日志的形式记录是一个自然的决定，因为除了会话本身，执行过程和反馈同样重要。后来花了一些时间整理，我把记忆看作建在原始记录之上的一层索引，用来提供摘要、辅助召回相关事实；这中间既有思为 [Nowledge Mem](https://mem.nowledge.co/) 的启发，也带着过去做 GraphRAG 留下来的经验。之后的几个月里，也陆续看到各种记忆产品在技术探索和现实约束的牵引下，走向了以 Trace 为地基的方案。

由于模型上下文窗口有限，为了标记任务和状态、适时切换到新的上下文窗口，我们引入了 Anchor 和 Handoff。好的设计往往心有灵犀，小米新发布的 MiMo Code 中也提出了[“无界会话”的构想](https://mimo.xiaomi.com/zh/blog/mimo-code-long-horizon)，当然，这也和几个月来 Codex 的 compact 能力持续在线脱不开关系。尽管都指向超长程任务的状态连续，但 Tape 的野心要更大一些——我甚至写过几个不同的变体和 bub 插件，用来构造一致的可观测性视图和导出数据集。

## 旧的结构

Tape 除了服务于 bub 的多人群聊和长期运行需求之外，也从社区中收获了一些案例和反馈。

在 [tape x topic](https://blog.scnace.me/post/tapextopic/) 里，Topic 作为业务抽象，在 Tape 的几个原语上构建了一整套生命周期管理方案来支持 Topic Threading，包括跨越上下文的超长主题处理。[tape x bee](https://blog.scnace.me/post/tapexbee/) 里，Bee 充分利用现有的基础设施，把 Job、Cron、Workflow 表达成一种带 profile 的 Topic。DAG、模板、异步任务和执行结果，最后仍然可以落回同一套 Tape 结构里。

Tape 的设计也并非孤例，稍晚几个月的 [The Log is the Agent](https://arxiv.org/abs/2605.21997) 同样用 append-only event log 作为 source of truth，在其上构建 working graph，并支持 replay、fork 和 lineage tracing。

Agent 需要一个更统一的事实表达空间来承载多样化能力，而不仅仅是聊天记录、memory 和召回的结果。这是 Tape 验证过的旧结构，它仍然有效。

## 新的 Infra

现在很多人都在为 Agent 构建更精巧的上下文和数据闭环。

比如 [mem9](https://mem9.ai/)、[db9](https://db9.ai/) 之类的方向，尝试把记忆、检索、数据库、文件、向量、状态和可观测性包装成更适合 Agent 使用的系统。它们当然有价值，但在我看来仍然更像是在应用层回答问题：如何让 Agent 更好地读写数据、管理上下文、形成反馈闭环。

而讨论 Agent 究竟该基于文件系统还是 Database 来管理上下文，也多少显得片面。前者觉得模型训练决定了 Agent 更常跑 `grep`、`ls` 这类操作，所以应该给它更自然的 FS 抽象；后者则强调 DB 在 scale、多租户、权限、索引、事务和查询上的成熟积累。即便 FS 抽象最后可能还是建在 DB 之上，这个分歧也说明，我们还在借用旧世界的容器来理解 Agent 和数据的关系。

不过，就像之前和 frostming 讨论时他说的那样：其实 session 只是我们对上下文隔离的一个便宜又好用的抽象而已，既然它好用，为什么不要，平白给自己加大难度呢？文件系统和 Database 其实同理。它们本来就是顺手的工具，没必要为了追求某种纯粹而硬把它扔掉。

但顺手归顺手，我还是觉得应当把更多注意力放在 Agent 和数据交互时反复出现的原语上，比如 branch 和 checkpoint。它们不是某个具体应用里的功能点，而是在描述 Agent 的行动如何在时间中存在：如何被记录，如何恢复，如何分叉，如何合流，如何重新进入，如何被构造成不同目的下的上下文、观测视图和训练数据。

最近看到的 [Durable Streams](https://durablestreams.com/) 也是一种有意思的尝试。它把自己称为 agent loop 的 data primitive。它和 [Tape](https://tape.systems/) 相同的地方在于，都试图站在 infra 视角下重新理解 Agent 的运行过程；不同的是，Durable Streams 更偏向流的协议和传输原语，而 Tape 更关心事实如何被记录、组织和派生。

我对 [DeltaDB](https://zed.dev/blog/introducing-deltadb) 也很感兴趣。Zed 说 DeltaDB 记录的是 commit 之间的 every operation，让代码、对话和变化过程可以互相追溯。这和我在漩涡构建 Luban 时和他讨论过的形态很接近：如果要利用 Tape 表达协作，可以由人和 Agent 都在上面通过锚点标记关键信息，而所有操作都被跟踪下来，从而形成对任务变更的完整线索。

所以新的 Infra 不是替代旧的 Topic 或 Workflow。

它是在承认这些结构仍然有效的基础上，继续往下追问：支撑它们的原语是什么。不是把数据库包装得更适合 Agent 使用，而是重新思考 Agent 的事实流应该如何存在。

## 结语

惠子嫌大树无用，庄子说不如种在无何有之乡，反倒免受斤斧之苦。

bub 和 tape 大概也是如此，不必急着按当下的尺度裁成什么有用之材，先放在空旷处就好。谢谢这段时间一起聊过这些问题的朋友们。
