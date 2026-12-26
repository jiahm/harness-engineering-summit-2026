# 03　7 人用 Harness 组织数百个 Agent 从零研发大模型

> **免责声明**　资料由参会者个人整理，不代表主办方、讲者或其所在机构的立场。内容可能有误，相关权利归原权利人。请勿擅自转载或商用。 [更正或下架反馈](https://github.com/jiahm/harness-engineering-summit-2026/issues/new)

**关浩祥**　北京中关村学院 · 博士　｜　Harness Engineering　｜　议程 10:50

[回放与图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3)　·　[本场相册](https://jiahm.github.io/harness-engineering-summit-2026/实拍相册.html#t3)　·　[回到全天索引](../全天内容索引.md)　·　[官方 PDF](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf>)

同样一组 Agent，清洗训练数据、提高训练吞吐和改网络结构，为什么要用三套不同的协作方法？关浩祥把七人团队的研发过程拆开，看一次反馈要等多久、能否自动验收，以及研究者什么时候应该出手。

> 录音开头只有前一句的尾音。官方 PDF 共 30 页，可以补看实拍未覆盖的章节页，例如第 5、23 页。64 卡训练时长，讲者口述为 12 小时，课件第 21 页标作 12.7 小时。

*以下按录音逐段整理，保留讲者措辞，略去部分口头重复。〔〕标明听辨情况。小标题和图注由整理者添加。*

## 从十亿级智能体模拟回到基座模型

[00:00](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=0>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-0)　[对照课件第 1 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=1>)

![关浩祥《7 人用 Harness 组织数百个 Agent 从零研发大模型》](<../媒体/照片/a48.webp>)

*现场实拍　10:51:36　关浩祥《7 人用 Harness 组织数百个 Agent 从零研发大模型》*

[00:00](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=0>)　**关浩祥**　其实去年我也是来到咱们这个活动，当时其实是一名听众。那今年其实很荣幸能够收到主办方的邀请，来跟大家分享，我们在用 Harness Engineering 的方法组织数百个 Agent，能够在三个月内从零跑通大模型训练、从零到一构建大模型全流程的这样一个经验的分享。

![读博初期的研究课题，十亿级智能体的社会模拟与真实落地](<../媒体/照片/a49.webp>)

*现场实拍　10:51:56　读博初期的研究课题，十亿级智能体的社会模拟与真实落地*

[00:20](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=20>)　首先先自我介绍一下，我现在是中关村学院和中科大的一名联培博士。那其实我博士最开始的时候，其实是研究这个多智能体系统，多智能体的一个 Harness Engineering。那其实当时我们构建过一个十亿规模的多智能体系统，用来做这种社会问题相关的研究。

[00:40](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=40>)　当时也是获得了今年的这个 NeurIPS Oral，然后也用于中央广播电视总台的一些实际业务当中。那其实在做了这些相关的工作之后，我们当时就在思考。我们发现其实很多时候，我们模型应用的瓶颈其实是在模型智能性本身。

![从研究多智能体系统转向基座大模型训练](<../媒体/照片/a51.webp>)

*现场实拍　10:53:22　从研究多智能体系统转向基座大模型训练*

[00:57](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=57>)　那比如说最近出了这个 GPT Astra 以及这个 Skydive，大家都知道，可能对这个具身领域的应用其实带来了非常大的冲击。那可能大家都在思考，这个具身里面，比如说 VLA 模型，它到底最后怎么发展？

[01:09](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=69>)　其实这些很多东西的背后，都是我们发现，模型的智能性在主导一切，模型它在吞噬一切的能力。很多时候我们自认为可能模型不会被吞噬的一些能力，可能最后都已经被集成到基模当中了。那所以其实在有了这样的一些发现之后，我们团队其实后面就是进一步转型，去探索模型智能性本身，研究基模本身的训练。

[01:33](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=93>)　但其实有一个现实的问题，就是因为我们团队的人非常少。那本身基模训练其实是一个需要，比如说不同的、大的一些团队一起去合作的事情。比如说可能在一些大厂里面，可能一个基模团队就分成了数据的 team、算法的 team、Infra 的 team。那我们就几个人，到底怎么能够去解决这样的问题呢？

[01:56](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=116>)　那我们知道现在其实这种 RSI 的范式，或者说 AI for AI，AI 自己去进化自身的范式，其实应用非常广泛。那其实我们就可以用这种 AI for AI 的方法，通过一些 Harness Engineering 的组织，能够实现说我们通过几个人就能够撬动这个大模型训练的全流程。

## 单人编程工具遇到多人长期研发

[02:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=135>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-1)　[对照课件第 4 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=4>)

![模型研发的四个环节，底层 Agent、数据工程、训练 Infra 和算法设计](<../媒体/照片/a52.webp>)

*现场实拍　10:53:50　模型研发的四个环节，底层 Agent、数据工程、训练 Infra 和算法设计*

[02:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=135>)　**关浩祥**　所以接下来就是相关的分享。首先会说到我们到底用什么 Harness，我们用的 Agent Harness 是怎么设计的。然后我们就会深入到模型训练的三个最核心的部分，数据、Infra、算法，去给大家讲解我们到底是怎么针对这三部分去设计对应的一些 Harness。

![现有单人 Coding Agent 难以满足多人长周期研发的需求](<../媒体/照片/a53.webp>)

*现场实拍　10:54:07　现有单人 Coding Agent 难以满足多人长周期研发的需求*

[02:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=154>)　那首先是这个 Agent Harness。其实最开始的时候，我们也去用了现在这些市面上已有的一些 Harness，比如说 Codex、Claude Code、Antigravity，它们都很好用。但是我们发现，对于我们这种模型训练这种长周期的研发任务，它们其实往往还是不能够满足我们的需求。

[02:51](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=171>)　比如说这些工具，它们其实往往，它们的会话都是独立在个人的电脑上面的。那我们团队可能很多时候会有一些不同的分工，比如说可能有的同学负责算法，有的同学负责 Infra。那现在这种交流更多的可能只能说，我让 Agent 写一个 Markdown 文档发给你，你给你的 Agent 看一下。

[03:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=190>)　然后你的 Agent 再写一个文档返回给我，然后我再让我的 Agent 看一下。就是我们之间的会话它是孤立的，没有办法说我们在同一个 Session 当中去做同样的一个任务。

[03:21](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=201>)　另外一个就是，往往我们去做模型的研发，或者说做一些这种算法的 Auto Research，它其实是一个动辄可能要数小时、几十小时，可能要一两天的一个事情。那这种长任务，它其实并不适合绑定在我们的个人电脑本地。

[03:37](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=217>)　但其实我们知道，像现在这种 Codex、Claude Code，它往往就是和你本地的一个环境去绑定的。如果说你一旦本地出现了什么问题，比如说断网了，或者说甚至文件丢失了，你可能一些很重要的一些数据就没有了。所以这个也是我们当时遇到的一个问题。

[03:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=235>)　然后同样的还有一个问题，就是被动。其实我们团队可能平时会有很多一些线下的交流。那这些交流其实很多时候是局限在人与人之间。那像这种 Claude Code、Codex 这些 Harness，其实它们更多的是执行我们给它说的一个任务，执行完之后再等待我们输入下一个命令。

[04:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=255>)　它其实不是一种主动的，或者说像现在这种 Personal Agent 一样的一些产品，它能够主动地参与到我们的一些协作当中。这个其实我们也是发现，当时对我们小团队的推进来说，非常卡效率的一个点。

## ZGent 共享会话，离开电脑后任务继续

[04:28](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=268>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-2)　[对照课件第 7 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=7>)

![ZGent 的客户端、任务调度、后台常驻服务和存储快照](<../媒体/照片/a56.webp>)

*现场实拍　10:56:11　ZGent 的客户端、任务调度、后台常驻服务和存储快照*

[04:28](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=268>)　**关浩祥**　那所以说我们其实是自己做了一套 Agent Harness。这个其实是我们内部自研的一套 Harness，这个 Harness 其实它叫 ZGent。它其实就是把我们认为的一些有用的、真的能够提高我们效率的一些 Harness 的设计，集成到了一个统一的平台当中。

[04:43](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=283>)　那其实我们开发了这个项目之后，最近出的一些 Personal Agent 的产品，比如说 Muse、Dots，其实我们发现里面有很多的功能的设计，和我们当时做的一些设计是不谋而合的。

![多人共享实时 Session 与跨会话 Bridge](<../媒体/照片/a57.webp>)

*现场实拍　10:56:28　多人共享实时 Session 与跨会话 Bridge*

[04:56](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=296>)　具体来说，比如说刚刚我们提到的三个痛点的第一个痛点，就是怎么能够让多人共享同一个 Session。其实我们在我们的 Harness 当中就是做了这样的一个设计，就是我们能够把不同的团队成员拉入同一个会话当中，让不同的成员能够在同一个会话当中去工作。

[05:13](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=313>)　比如说我负责 Infra，那我可能就提供一些我这方面的一些见解。负责算法的同学可能就提供一些他这方面的见解。同时我们甚至可以让不同的 Session 之间能够让它们互相地交流。

[05:26](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=326>)　比如说我这里有一个做某个实验 A 的 Session，有个做实验 B 的 Session。那其实我们希望它们两个能够交换一些它们在，比如说收获到的一些实验结果上面的一些发现。我们其实可以做到让这两个 Session 之间互相地交流，能够让它们互换相互的实验结果。

![7×24 服务端常驻的 C/S 分离架构](<../媒体/照片/a58.webp>)

*现场实拍　10:57:16　7×24 服务端常驻的 C/S 分离架构*

[05:44](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=344>)　那另一个就是刚刚说到了这个常驻于我们本地的工作环境下的一个问题。所以说我们设计的时候，我们最开始设计的就是这种 C/S 分离的架构，就是你的 Session 其实是运行在 Server 上的，你的 Client，你的客户端，不管你什么时候接入，其实都不影响你的任务的运行本身。

[06:03](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=363>)　那从而的话，我们对于这种，比如说像模型训练这种，你可能要长时间监控一两天、监控训练进度的这样一个任务的话，它其实就能够非常稳定地持续运行。

## 接入会议、钉钉和算力集群

[06:13](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=373>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-3)　[对照课件第 10 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=10>)

![ZGent 如何接入会议室、钉钉和算力集群](<../媒体/照片/a59.webp>)

*现场实拍　10:58:02　ZGent 如何接入会议室、钉钉和算力集群*

[06:13](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=373>)　**关浩祥**　那同时对于刚刚提到的，我们说这个 Agent 它被动的问题，其实我们也是通过一些方法，也是像现在这种 Personal Agent 通用的一些方法，能够让它从被动转移到一个主动的状态。

[06:27](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=387>)　我们会把它们接入到我们日常的一些办公软件，甚至是我们的一些会议室的实时语音当中，它就能够参与到我们真正的一些，比如说技术上的一些，或者说项目推进上的一些交流。然后它有了这样的一些 Context 之后，它就知道自己应该去做什么。

[06:44](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=404>)　然后我们还会给它接通我们内网的 CPU 和 GPU 集群的权限。那有了这样的一些权限，以及这样的一些 Context 之后，它就很好地能够针对我们讨论的一些、交流的一些内容，自动做任务拆解，然后自动地去完成它认为它觉得要做的事情，从而其实能够大大地提升我们整体的一个工作的效率。

[07:04](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=424>)　有了这样一个 Harness 之后，那我们可以深入地看一下，对于我们训练的每一个环节，数据、Infra 和算法，到底有哪些特定的一些 Harness 去相应地设计。

## 海量原始数据应该交给谁处理

[07:16](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=436>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-4)　[对照课件第 12 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=12>)

![模型训练数据总量与实体图书册数的换算](<../媒体/照片/a61.webp>)

*现场实拍　10:58:50　模型训练数据总量与实体图书册数的换算*

[07:16](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=436>)　**关浩祥**　首先是这个训练的数据。其实大家都知道，训练的数据是非常重要的。像现在比如说像这个 DeepSeek 或者说 GLM，它的训练数据高达 15T 到 30T 的 Token。那相当于其实就是，比如说可能六七座这种大型的国家级的图书馆藏书的总量。

[07:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=454>)　所以训练数据本身，数量和质量都非常重要。像应该是前两周，像这个 Anthropic，他们还说要提高自己在这个 Frontier Large Language Model 上面的一些限制。那它把限制首要就给了这个 LLM Pretraining Data。所以其实大家都知道训练数据是非常重要的。

![原始数据的噪声、种类与传统团队分工](<../媒体/照片/a62.webp>)

*现场实拍　10:59:26　原始数据的噪声、种类与传统团队分工*

[07:51](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=471>)　但是训练数据本身就是一个 dirty work。它本身其实原始数据的噪声特别高，种类特别多，没有办法靠一套固定的规则去洗干净。传统上，像现在这些大的一些基模团队，他们可能还是依赖于不断地招更多的一些成员过来，大家一起去把数据的事情做好。

[08:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=490>)　比如说像这个 MiniMax-M4，现在这个〔听不清〕模型是国模的“双十一”。其实它就说自己需要各领域的专家分别构建 28 个方向的任务与测试。比如说像这种软工，像这种工业设计，像这种 Computer Use、金融等等。那所以传统上，对于这种需要大批量的跨领域人力的这种数据工程，我们一个小团队是怎么样能够高质量地完成的？

## 从数学推理短板到训练环境的自动构建

[08:37](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=517>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-5)　[对照课件第 14 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=14>)

![用多智能体系统自动找出模型短板，按领域分工完成数据清洗与合成](<../媒体/照片/a63.webp>)

*现场实拍　11:00:13　用多智能体系统自动找出模型短板，按领域分工完成数据清洗与合成*

[08:37](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=517>)　**关浩祥**　其实本质上就是通过这样一条 Loop。我们首先会让 Agent 自己去找出自己的能力缺陷在哪里，就是可以通过一些快速的评测方法找出来。然后做了这样一个评测之后，比如说它可能缺数学方面的能力，它可能缺代码方面的能力，那我们就可以构建对应的一些专家的 Agent，能够自动地让它去寻找能够补充这些能力的数据。

[09:01](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=541>)　那数据其实主要有两个来源。一个来源其实就是这种公开数据，就像现在这种，比如说一些公开的运营的平台，或者说是 Hugging Face、ModelScope 这样一些平台，上面其实都有不少这种高质量的开源的相关数据。它会自动地在网上开源数据当中寻找。

[09:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=555>)　那如果没有怎么办呢？没有的话，它其实也可以去通过后期一些环境构造的方法，能够自动搭建一些训练的任务，来去做比如说后面的监督学习或者强化学习。然后收集数据，训练完成之后，它会重新地去评估这个模型的能力。通过这样反复的迭代，它就能够完成它的能力短板的一个提升。

![ZGCM-1 的数学推理数据优化与竞赛评测结果](<../媒体/照片/a64.webp>)

*现场实拍　11:01:09　ZGCM-1 的数学推理数据优化与竞赛评测结果*

[09:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=574>)　举个例子来说，比如说当时我们在做这个第一版模型的时候，其实我们是想探索一个小模型，它的推理能力到底能够被提高到什么样子。我们就把数学推理定义为我们的一个核心目标。

[09:50](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=590>)　那我们给这个系统下达完这个目标之后，它就自己去开源数据当中去找了很多，比如说一些数学相关的论文、一些教材等等，然后把它清洗好，对应到我们整个自动的一个格式当中，然后加到我们训练数据当中。

[10:04](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=604>)　同时我们可以看到，这个系统其实它发现很多这些开源的数据，它其实可能会有一些缺失。那怎么办呢？它其实自己提的一个方法，就是我们用一些更高质量的一些模型去把这些题目给重写，或者说是把一些数学相关的教材，把它换一种表达方式，把它变成一种比如说数学笔记这样的方式去增强，相当于是做一个 Data Augmentation，数据增强。

[10:29](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=629>)　那从而能够不断地去提高它的质量。通过不断的反复迭代，其实我们可以看到，我们当时做的这个 7B 模型，在当时其实能够比肩当时参数量大很多的一些闭源模型，在一些这种数学竞赛的一些 Benchmark 上面。那这个例子说的更多的是，它怎么去通过开源的一些数据去提高它自己的能力。

![ZGCM-1.5 的训练任务与测试环境，NL2Repo 和 BioMystery](<../媒体/照片/a65.webp>)

*现场实拍　11:02:23　ZGCM-1.5 的训练任务与测试环境，NL2Repo 和 BioMystery*

[10:52](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=652>)　那对于一些大家可能现在更关心的、更前沿的一些领域，比如说这个 NL2Repo，代表的是这种前沿的软工的能力，又或者说是 BioMystery，它代表的是这种 AI for Science，生物、生信领域这些能力。可能开源数据它没有很好的一些训练的语料，怎么办呢？

[11:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=670>)　那我们这套系统它也可以去自己去构建对应的一些环境，然后让这个模型去做监督学习或者说是强化学习。比如说对于这个 SWE 领域呢，它其实就会自动地去网上找一些真实的代码仓库，然后自己给自己出题，自己给自己生成一些，比如说需要去调整某一个功能的这样一些难题，然后通过这些题目去提高模型的能力。

[11:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=694>)　比如说对于这个生信，那它可能就会去找一些这种，比如说蛋白质、基因的一些公开的数据库，去里面针对一些比如说位点，提出对应的一些问题。那通过这样一套流程，其实我们当时这个模型也能够通过 27B 的规模，超越比如说参数量比它大 10 到 20 倍的一些参数模型。

## 哪些数据任务适合批量交给 Agent

[11:57](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=717>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-6)　[对照课件第 17 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=17>)

![数据工程中的任务区间与 Agent 批量处理的适用范围](<../媒体/照片/a66.webp>)

*现场实拍　11:03:28　数据工程中的任务区间与 Agent 批量处理的适用范围*

[11:57](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=717>)　**关浩祥**　那这个就是数据方面的一些例子。它也可以给我们一些更加广泛的启示。其实所谓的数据工程，它代表的是这种海量重复的中等智力的工作。就是对于一些简单的工作，我们可能通过一些固定的脚本就能够完成。

[12:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=735>)　而对于一些太前沿、太难的任务，有可能 Agent 现在还没有办法自动地去完成。但就是对于这种需要中等智力的，并且是海量重复的工作，其实 Agent 现在往往是最好接手的，这是它们的舒适区。那对于这种问题，其实我们的方法就是通过少量的人工样例，结合一些大模型清洗的规则，就能够很好地完成。

[12:38](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=758>)　比如说对于我们这种企业内部的一些知识库的文档的整理，对于一些非结构化的这种多模态的数据的整理，或者说是对于我们自己的一些 AI 应用的线上的一些日志的整理。那这些任务其实都能够很好地让我们现在的 Agent 去自动化地完成。

## 为什么训练基础设施适合自动迭代

[12:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=775>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-7)　[对照课件第 19 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=19>)

![DeepSeek 与 MiniMax-M4 的 Infra 优化案例](<../媒体/照片/a68.webp>)

*现场实拍　11:04:32　DeepSeek 与 MiniMax-M4 的 Infra 优化案例*

[12:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=775>)　**关浩祥**　然后数据完成之后，接下来是另一个部分，就是我们所谓的训练的 Infra。大家都知道这个 Infra 是非常重要的，它直接决定了大模型训练成本和推理部署的上限。比如说现在这个 DeepSeek，成本能够做到这么低，本质上是它通过 Infra 的一些极致的优化，将它的 KV Cache 能够做得特别的好。

[13:14](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=794>)　然后它甚至在它的技术报告当中，可能有一半的篇幅以上都讲什么？它怎么优化这个 Infra。以及像现在这个 MiniMax-M4，最新出的这个国模的这个模型，它的技术报告的首页，它甚至用一张图来讲他们怎么通过 Infra 的优化，能够在国产芯片上达到一个更好的效率。

[13:32](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=812>)　所以 Infra 本身是一个非常重要的事情，但是往往这种底层的优化，它是需要一个庞大的专业系统团队。那我们 7 个人怎么能够通过 AI 做好这个 Infra 优化呢？其实我们也跟不少做 AI Infra 领域的一些专家交流，Infra 里面有两个非常核心的点。

## 先做性能剖析，再验证结果一致性

[13:52](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=832>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-8)　[对照课件第 20 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=20>)

![Infra 优化中的性能剖析与结果一致性评估](<../媒体/照片/a70.webp>)

*现场实拍　11:06:29　Infra 优化中的性能剖析与结果一致性评估*

[13:52](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=832>)　**关浩祥**　第一个点就是所谓的 Profile，性能剖析。往往我们在做 Infra 真正的优化之前，我们其实得去对它做一个详细的性能剖析。看看它的性能瓶颈到底在哪，是某一个通信和某一个计算没有重叠，还是说因为我们的这种多卡并行的策略，导致可能它的显存利用不足，或者说是通信占了更大的一个比重呢？这些是我们在做真正的优化之前需要去剖析的。

[14:19](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=859>)　那另一个就是结果一致性评估。就是我哐哐哐做了很多的优化，那如果最后发现，它实际上优化前和优化后两个系统它是不等价的，那可能就会出一些这种，比如说数值不一致的这样一个问题。那对于我们这个训练的稳定，其实是会有非常大的一些影响。

[14:38](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=878>)　所以结果一致性评估也是非常重要的。但是这个结果一致性评估它其实非常快。所以就是对这种反馈极快、结果又客观可验的问题，其实我们针对这些问题，就是所谓的这种 Infra 的问题，我们有对应的 Harness 的设计。

[14:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=895>)　它的方法就是我们直接给这个 Agent 开放我们整个 GPU 和 CPU 集群的权限。然后我们人工基本上不给它一些具体优化方案，就让它自己迭代。比如说它可能会去首先 Profile 到，可能哪个系统〔听不清〕，或者说性能的瓶颈，它就自己去改代码。

[15:12](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=912>)　改完代码之后，它可能通过几十分钟的评测，它就能快速地知道，哎，我这个代码到底改得有没有效？如果没效呢，那我就继续去改。就通过这样的，让它自主地不断地迭代，它其实就能够把这个性能优化很好。

## 64 卡训练从 41 小时到 12.7 小时

[15:25](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=925>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-9)　[对照课件第 21 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=21>)

![ZGCM-1.5 实例，Agent 自主迭代 11 步，将 64 卡训练时间从 41 小时降到 12.7 小时](<../媒体/照片/a71.webp>)

*现场实拍　11:06:57　ZGCM-1.5 实例，Agent 自主迭代 11 步，将 64 卡训练时间从 41 小时降到 12.7 小时*

[15:25](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=925>)　**关浩祥**　那这个也是我们当时训练里面的一个例子。我们用这个 AI Agent 去自主迭代，能够将一个 64 卡训练的时间从 41 小时降到 12 小时，就相当于可能同等的时间，我本来可能训一个，但现在我能训三个了。

[15:39](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=939>)　那到底是怎么做到的呢？其实就是通过这个 Agent 自主迭代。比如说它最开始发现，可能是因为我们在用多 GPU 去进行这个并行的计算的时候，可能这个计算负载不均衡。那通过一些调整，能够自主地调整过来，然后它去优化它的算子，优化它的一些数据预取的方面。

![训练 Infra 的反馈周期与自动测试](<../媒体/照片/a72.webp>)

*现场实拍　11:07:36　训练 Infra 的反馈周期与自动测试*

[15:59](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=959>)　所以其实对于这种能够快速迭代的方法的话，AI Agent 其实现在已经做得很好了。它对我们的一个启示就是，像这种反馈特别快、能够自动化测试的这种复杂工程，我们放手让它做，是效果最好的。

[16:13](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=973>)　比如说最近可能有个特别火的 Prompt，就是比如说直接跟这个 Gemini 说：“你帮我把这个系统的效率优化 100 倍。”那它可能就能够做得特别好。它不一定能够给你优化 100 倍，但就是对于这种比如说比较好评估、比较好快迭代的这种问题的话，它就是能够给你带来几十倍效果的提升。

[16:35](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=995>)　因为这些其实是 AI 最适合做的一些事情。比如说这种数据库的，或者是后端接口的一些调优，又或者说是我们对于一些 AI 应用，我们希望能够对它做一些降本增速的事情。那这些其实是现在 AI Agent 特别适合做的。

## 算法迭代慢，上卡前怎样筛方案

[16:51](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1011>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-10)　[对照课件第 24 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=24>)

![模型网络架构、优化器与训练稳定性、损失函数与训练目标](<../媒体/照片/a73.webp>)

*现场实拍　11:08:25　模型网络架构、优化器与训练稳定性、损失函数与训练目标*

[16:51](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1011>)　**关浩祥**　然后最后就是这个算法设计的部分。那在这个大模型训练里面，算法包括哪些东西呢？它其实比如说包括我们的架构、你的优化器的选择，比如说你的训练目标的选择，以及一些，比如说数据方面的一些课程学习这样一些算法。

[17:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1030>)　那算法设计其实和 AI Infra 有一个比较大的不同。对 Infra，我们可能非常快地能够知道，比如说我的这个 Infra 优化到底有没有效，它到底有没有改变我这个训练的精度，并且它的指标可能也是偏少的。

[17:26](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1046>)　但是对于算法设计它并不是这样的，它往往可能需要很长的周期，你才能知道某一个算法设计它是否有效，并且它可能同时要盯着，比如说模型的激活、梯度、收敛多个指标。那这个东西其实很大程度上是依赖于我们大模型研究者本身的经验的。

![算法设计中上卡前的筛选流程与人机分工](<../媒体/照片/a74.webp>)

*现场实拍　11:09:22　算法设计中上卡前的筛选流程与人机分工*

[17:43](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1063>)　所以其实对于这种往往特别依赖人类经验的这样一个问题，我们尝试下来就会发现，我们在 Harness 上面的一个设计，最大的一个点就是要做到人机协同。就是我们不能把所有的事情都交给 AI Agent 做。

[17:59](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1079>)　它可能比如说调研了一番，发现有很多东西能够尝试，但是它本身的 Taste 其实不能够帮助它很好地选择出来，到底应该按什么样的顺序去尝试。它可能会都试一点，那这样子就会导致你的算力的一个浪费。

[18:14](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1094>)　但是我们人类专家可能很快地就能够通过一些极短的、非常快的一些实验，能够判断出来，可能只有这几个方案是值得尝试的。那所以对于这种算法设计，这种验证周期长、试错成本高的这样一件事情，我们觉得人机协同是非常重要的。

## FP8 训练里研究者的一次提示

[18:29](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1109>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-11)　[对照课件第 26 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=26>)

![TWEO 实例，FP8 训练中的激活值与损失曲线](<../媒体/照片/a75.webp>)

*现场实拍　11:10:03　TWEO 实例，FP8 训练中的激活值与损失曲线*

[18:29](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1109>)　**关浩祥**　比如说其实当时我们是在研究，怎么能够通过 FP8 的一些训练去提高它的训练的一个效率。那其实最开始我们就发现了很多这种训练不稳定的一些问题。那其实我们负责做算法的同学，他很快地就能够判断出来，可能是这个训练精度里面有一些激活值的一些问题，导致了这样一个训练的波动。

[18:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1133>)　所以当时就是他直接给 Agent 提了这个思路，让它去查。Agent 一查发现，把图一画出来，确实是这样的一个问题。然后他再给它提了一些思路，让它去快速地改正，最后就能够很快地去减少它的训练的不稳定性，并且也是大大降低了这个试错的成本。

![算法设计中的试错成本与人机协同](<../媒体/照片/a76.webp>)

*现场实拍　11:10:49　算法设计中的试错成本与人机协同*

[19:11](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1151>)　同样的，对于这种偏长周期、需要人类经验的事情，我们给一个启发就是，最好现在还是需要人机协同。就比如说这种工业的一些仿真，或者说是一些专业的影视的后期调色等等。这些任务可能现在的模型还没有很好的一些 Insights，还是需要我们人类的一些智慧。

[19:32](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1172>)　当然我的判断可能过一两年，这些任务可能又会被基模给吞掉。那到那个时候，可能我们又得去发现一些更加需要人类智慧的一些任务了。

## 两代项目的 211 次评分

[19:43](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1183>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-12)　[对照课件第 28 页](<../官方课件/03 关浩祥｜7 人用 Harness 组织数百个 Agent 从零研发大模型.pdf#page=28>)

![两代项目 211 次一线评分，快反馈工程已达 L4，架构算法与定目标仍在 L2](<../媒体/照片/a77.webp>)

*现场实拍　11:11:15　两代项目 211 次一线评分，快反馈工程已达 L4，架构算法与定目标仍在 L2*

[19:43](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1183>)　**关浩祥**　那综合上面我们数据 Harness 以及这个数据、Infra 和算法的一些评估，其实我们后面也是让我们团队的一些同学一起来打一个分。就像这个自动驾驶一样，分成 L1 到 L5，L5 是自动化程度最高。

[20:00](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1200>)　其实我们也可以发现，大家还都是觉得，像比如说实验运行的监控、模型部署这种快反馈、快验证的这些任务，它的自动化程度往往已经是比较高了，比如说到 L4 这个级别。但是对于一些偏算法设计的任务，它可能还是处于一个比较低的自动化的状态。

![两代开源模型的下载、论文与学术报告](<../媒体/照片/a78.webp>)

*现场实拍　11:11:52　两代开源模型的下载、论文与学术报告*

[20:16](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1216>)　那通过这套方法，其实我们也是在这个开源社区有了一定的关注度，并且我们相关的工作也是登上了这个今年的 NeurIPS，做了特邀报告。

![按任务特点设计不同的 Harness，全部成果已开源](<../媒体/照片/a79.webp>)

*现场实拍　11:11:57　按任务特点设计不同的 Harness，全部成果已开源*

[20:26](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1226>)　然后我们分享其实到这儿就快结束了。其实我觉得总的下来，最核心的一个点就是我们还是需要针对我们所研究的任务不一致，我们去针对性地设计不同的 Harness。比如说对于一些快验证、快反馈的，那可能我们就让 Agent 去做。对于一些可能需要更多人类的 Insights，我们可能更多地还是需要人机协同。对，大概分享到这里，谢谢大家。

## 问答｜怎样让 Agent 主动参与

[20:52](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1252>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-13)

[20:52](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1252>)　**主持人**　好，下面是那个提问时间，有问题大家可以举手提问。好，您。

[21:01](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1261>)　**观众**　您好，关老师。我特别感兴趣的就是刚刚您一开始提到的，就是您设计的这个 Harness，它从 AI 从被动到主动的这个过程当中的优化，您有哪些具体的实践和思考呢？

[21:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1275>)　**关浩祥**　非常好的问题。首先的话，我们认为能让它从被动到主动，首先有一个点是特别关键的，就是它得先有足够的 Context。其实我们很多时候给它那些 Context，给它丢一个文档，其实是我们总结下来的一个文档。

[21:29](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1289>)　那其实比如说我们平时开会的时候有很多交流，可以理解成是我们人类的 CoT，就是我们怎么去决定这个事情是有用的。那这个其实首先你得把这些 Context 给到它，它才能够更好地主动地参与到你们的工作当中。

[21:43](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1303>)　如果它缺少这些 Context，它其实有时候可能会做出一些你觉得不太合理的事情，就是可能它并不符合你们实际上讨论下来的一个结果。所以首先是你得把这些 Context 给到它。

[21:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1315>)　所以说我们把它接入到了我们日常的办公软件，我们用的是钉钉。然后也把它接入到了我们日常会议的一些交流当中，它其实就是我们会议的一个成员，我们有一些这种 ASR 的设计。

[22:09](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1329>)　那有了这个之后，另一方面就是怎么能够定时地去唤醒它。其实唤醒它，在我们这个模型训练当中有很多的任务。比如说我们模型训练的时候，可能会有一些定时的任务，让它去主动监控一下这个实验。然后比如说如果发现问题的话，就让它主动去解决。

[22:28](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1348>)　然后又或者说是另一些这种 Auto Research 的任务的话，也会让它去主动盯一下，哪个环节比如说它觉得可能需要人参与的，那它就直接在钉钉上反馈给我们。就相当于有了足够的 Context，并且给了它足够的权限，它就能够从一个被动的角色变成一个主动的角色。

[22:45](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1365>)　**观众**　好，谢谢。

[22:48](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1368>)　**主持人**　OK，好，我们继续。

## 问答｜会议里没有说出口的否定怎么办

[22:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1373>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-14)

[22:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1373>)　**观众**　那您刚才分享的这个 Context 里面，它可能会有一些脏数据。比如说我们的会议上面有形成一个结论，但是这个结论，比如说通过一个摇头，或者说通过一个沉默，我们人和人之间知道说，哎，这个结论其实并不成立。

[23:08](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1388>)　但是它在 ASR 或者说在它的转录里边，就收录了这个文本。那我们怎么能够去，就是说，从您的经验来讲，这里边有没有这样一个脏数据的清理的问题，或者说最终有没有一个人工介入审核的这样一个情况？

[23:23](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1403>)　**关浩祥**　有的，有的。就是我们当时也发现，可能现在这些 ASR 本身做得不好，可能它去把我们说的话转成文字的时候，它其实可能就本身有一些信息的损失。就导致可能它最后做出来的这些，比如说它觉得要去做的一些一二三四五六这些事情，可能有些奇怪。

[23:40](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1420>)　那这个时候我们会有一个 Review 的过程。就它可以先在比如说我们钉钉群里面跟我们说，它今天听到我们会议，它觉得什么什么什么，然后它觉得它应该去做什么。那我们相当于会有一个审批的流程。那如果我们觉得它哪里做得不对，我们其实就会在那个时候跟它说，让它去改。对。

[23:59](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1439>)　**主持人**　OK，好。再来，刚刚举手的。谢谢。

## 问答｜怎么验证一次优化真的有效

[24:07](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1447>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-15)

[24:07](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1447>)　**观众**　老师您好。您刚才提到你们做 Infra 这边的时候，很重要一个是先去做一个 Verify，就是验证的环节。然后包括其实在很多的，包括你是在做产品评估，还是做模型的这个领域，验证和评估是整个闭环的最关键的一环。

[24:28](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1468>)　那么你们在做这个环节的时候，你们当时的一个整体思路是什么东西？然后你们当时遇到哪些挑战，或者说你们觉得最需要首先去攻克的问题是什么？

[24:41](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1481>)　**关浩祥**　好，非常感谢。其实我觉得，本身验证这个事情还是要结合比如说我们的任务去设计。比如说在这个 AI Infra 领域，有一个验证的问题就是你的系统，比如说优化之后，它的数值精度到底有没有改变。

[24:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1495>)　那其实本身可能因为一些底层的算子设计的原因，你可能同样的一个配置跑两次，它可能还是会有一些数值精度上的一些波动。所以说我们在做这个评估的时候，首先就得去先把本身它合理的这个波动给排除。

[25:11](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1511>)　所以我们可能会首先先用比如说不同的一些随机数的一些算子，对它系统本身先做一个，比如说能够先让它在同一个配置下先跑多轮实验，然后看看它正常的波动范围在哪。然后假如说我们现在做了一个优化之后，我们再看看它是否是在超出这个波动范围之外做了一些有偏的一些改变，导致它可能数值精度发生一些不稳定性。

[25:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1536>)　那这个其实是相当于针对我们这个 Infra 的问题，我们需要在这个评估上考虑的事情。那对于一些其他领域的，可能就得去针对对应领域做一些评估上面的一些调整。对。

[25:50](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1550>)　然后至于说到这个最大的一个挑战的话，其实我觉得在 Infra 领域，比如说我们当时在做的时候，可能是好几个月之前了，其实那个时候模型的这个改 Infra 能力还不是那么强。像现在的话，像 GPT-6.3 Astra 和这个 Gemini，什么 Carbon、Neon，我们觉得它 Infra 做得特别好。

[26:13](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1573>)　当时其实它改起来的话还是有些困难，它可能会揪着一个点一直不放。它可能就是一直觉得，可能就是这个地方没改好，就一直深挖。但它其实往往能跳出来看一下别的地方，它是能够改得更好的。这个我认为是模型智能性本身的问题。

[26:31](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1591>)　对，它可能比如说下一个模型出来之后，它也就能把这个问题解决了。

[26:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1596>)　**观众**　你们跳出来深挖，你们会主动去纠偏它吗，这个问题？

[26:40](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1600>)　**关浩祥**　当时的话，因为它没法改那么好，所以说我们会主动纠偏。但是现在我们在 Infra 领域其实已经把非常多的工作直接 Hand off 给 Agent 了。

[26:48](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1608>)　**观众**　那刚刚还有一个问题您没提到，就是你们做 Verify 这一个整体的思路是什么？

[26:54](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1614>)　**关浩祥**　这个整体的思路的话，也是刚刚那个 Workflow 里面说的嘛，就是先让它去 Profile。Profile 之后，比如说它发现了某一个瓶颈，那它就针对这个瓶颈去改。改完之后它就 Verify，如果有改进的话，它就把这个优化留下来。没有改进的话就不留下来。然后相当于你就不断地积累一些有用的优化。

[27:16](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1636>)　**观众**　好，谢谢。

## 问答｜人怎么参与开发

[27:25](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1645>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-16)

[27:25](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1645>)　**观众**　老师，您好。就是我比较感兴趣的一点就是说，这个人机，您刚刚就是在很多的流程当中都提到了人机的一个交互，尤其是在这个〔听不清〕，偏这种后端的时候，其实它可能更多。但是在实际的开发过程当中，对于这个人机的一个结合，您有什么样的一个经验？

[27:51](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1671>)　就是如果是纯人工去开发的话呢，其实它是一个纯解题的这么一个过程。而现在变成了人机协同之后，挑错的问题，或者是说挑错的一个能力，是怎么样取得了一个保证？

[28:08](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1688>)　**关浩祥**　好，非常感谢。其实我觉得您提到这个问题，我理解它就是，像现在可能我们把很多的一些工作都 Hand off 给 Agent 了，然后它哐哐去做，可能做到什么时候它给我们汇报。那可能它汇报的时候，其实我们已经不太对这个系统有一些非常全面的了解了，就导致可能我们没有办法做一个很好的评估吧。

[28:30](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1710>)　我觉得这个其实也是我们现在团队可能会遇到的一些问题。就是对于一些非常深入的问题，可能我们自己确实也得去学习、了解一段时间，才能够给它提一个更好的建议。

[28:41](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1721>)　那我个人认为的话，首先就是我们得先判断好，我们应不应该去了解。如果我们应该自己去学的话，我们还是得去学习。不然的话，其实没有办法去很好地指导这个 Agent。

[28:57](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1737>)　像现在比如说能够做到一些最前沿的数学突破的，比如说能够把一个猜想解决，比如说什么 P 不等于 NP，研究 P 不等于 NP 的这样一个问题的一些专家，其实他们本身也是数学领域最强的、本身就在研究这些问题的一些专家。只有他们才能够很好地指导 Agent 去解决这样的一些问题。

[29:17](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1757>)　所以我觉得本身自己的一个学习也是非常重要的。不然的话，其实问题一旦深入，你就没有办法很好地做到一个人机的协同。当然现在也有所谓的这个“大睡理论”，就是你不管也行，反正可能过个半年之后，可能 Agent 已经能够帮你完全解决了。

[29:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1776>)　**主持人**　好，我们再最后一个问题啊。

## 问答｜怎样发现需要专家审查的数据

[29:39](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1779>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t3-17)

[29:39](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1779>)　**观众**　老师您好，因为我也是个算法工程师，所以对今天您的分享其实是比较有共鸣的。然后我的感受是，就是对于训练 Infra 相关的，不管是训练工程还是部署工程，其实 Agent 都做得比人要好很多，我只要定好目标就可以了。

[29:57](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1797>)　然后在算法这一块，我感觉合作也是比较顺畅，就相当于是个人机协同，它也是一个算法工程师，在跟我在决策的合作。但就是现在对于数据这一块，其实我的感受是，因为我们是做一些垂域的后训练的这样一些事情，然后我们也有人工专家的团队。

[30:14](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1814>)　但是这个 Agent 它并不知道什么时候它到底行不行。比如有些数据，我们希望它去做一些精细的审查，或者是强化学习，或者是一些 Benchmark，是非常重要的。但是它在这个过程中，它可能有两种情况。要么是它会过度自信，它会给我们抓出一些很多不需要的问题。

[30:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1836>)　然后要么是它其实并不能发现，它找不出来问题，它遗漏了。就是对于数据这一块，人机边界是什么样子的？其实我一直没有太想出来，不知道你们有没有过什么样的实践？

[30:47](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1847>)　就是怎么样能够让 Agent 知道，它在这块数据上其实是不太能够审查好，它需要人类专家去介入，而不是最后我们的所有的标注团队或者人类专家需要再去重新再整个看一遍。这块您看有什么建议？

[31:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1862>)　**关浩祥**　这块的话，其实我们在去做不同领域的数据的一些清洗，包括环境的合成的时候，会积累一套针对那个环境的一些 Skill。就是因为最开始我们肯定也是发现，它 Agent 可能一些问题上能够做好，可能一些问题上做不好。

[31:19](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1879>)　那我们就让它，相当于我们人类给它 Verify，然后让它把相关的一些 Skill 积累一下，可能下一轮它在做的时候就会更好。所以我们最后迭代的其实就是这个 Skill。有了这个 Skill，其实长期来讲，不管你换一套基模，换一个 Harness，它其实也能够做得比较好。

[31:39](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1899>)　**观众**　谢谢。

[31:40](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/3.mp3#t=1900>)　**主持人**　OK，好，谢谢我们关〔听不清〕的这个精彩分享。然后现场是有一些邀请……〔录音结束〕
