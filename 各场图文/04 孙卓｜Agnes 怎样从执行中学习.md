# 04　Agnes Harness 的架构设计与进化机制

> **免责声明**　资料由参会者个人整理，不代表主办方、讲者或其所在机构的立场。内容可能有误，相关权利归原权利人。请勿擅自转载或商用。 [更正或下架反馈](https://github.com/jiahm/harness-engineering-summit-2026/issues/new)

**孙卓**　爱思人工智能 · 合伙人　｜　Harness Engineering　｜　议程 11:30

[回放与图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4)　·　[本场相册](https://jiahm.github.io/harness-engineering-summit-2026/实拍相册.html#t4)　·　[回到全天索引](../全天内容索引.md)

从搭建一座 3D 南京城到让机器人执行配电操作，孙卓讨论了规划模型、快速决策和设备接口怎样配合。后半段把改进分成三个层次，区分复盘更新工作流、用任务数据做后训练，以及模型在运行中学习。

> 现场投影题名《Agnes Harness 从模型能力到物理世界的执行与持续进化》。演示视频中的解说与现场发言分开标记。

*以下按录音逐段整理，保留讲者措辞，略去部分口头重复。〔〕标明听辨情况。小标题和图注由整理者添加。*

## 从 110 个 AI 协作搭建 3D 南京说起

[00:00](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=0>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-0)

![Agnes Harness　从模型能力到物理世界的执行与持续进化](<../媒体/照片/a80.webp>)

*现场实拍　11:29:58　Agnes Harness　从模型能力到物理世界的执行与持续进化*

[00:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=10>)　**孙卓**　喂，大家上午好。我是今天上午最后一个，可能分享更多的是我们在 Harness 里面做出的一些成果吧。可能讲得没有刚才那位这么的技术啊。

[00:24](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=24>)　我们的公司是一家 base 在〔地名听不清〕的基础模型公司，我们自己有文本、图片，还有视频模型。然后我们的视频模型，文生视频的这个模型，是在 12 月 7 号打 AA 榜单的时候，是排在〔名次听不清〕，后面又有 PixVerse 和另外一家的基础模型公司，在 12 月 7 号后面就超过了我们。所以基本上是处在多模态你追我赶的一个状态。

[00:47](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=47>)　我们的主要面向 B 端客户的这个产品，就是通过我们的 Harness 去做企业的 Agent 落地。然后包括我们即将开放一个后训练的服务，给到有这种模型后训练需求的 C 端和 B 端。

![110 个 AI 造出 3D 南京，成本降了七成](<../媒体/照片/a82.webp>)

*现场实拍　11:30:49　110 个 AI 造出 3D 南京，成本降了七成*

[01:05](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=65>)　下面是一个我们刚刚做下来的一个 Demo，是最高并发 110 个去做一个 3D 的数字南京。给大家看一下。

[01:30](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=90>)　对，这个项目实际上是由最高并发 110 个子 Agent，通过 13 个小时的这个〔听不清〕，然后在一个编排的模式下，可以减少大约 70% 的成本。我们评估 Harness 的维度，一个是它的任务通过率，第二个就是考量它的成本是否有一个大幅度的降低。

![这座 3D 南京城，如何体现了 Agnes Harness 的核心能力？](<../媒体/照片/a83.webp>)

*现场实拍　11:31:40　这座 3D 南京城，如何体现了 Agnes Harness 的核心能力？*

[01:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=115>)　刚才这个做个简单总结啊。这个可以看到，Blender 三维建模用了 2.1 个小时，然后做这个可交互的网页花了 10.9 个小时，AI 协同总耗时是超过 13 个小时。

[02:11](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=131>)　那这里面的话，第一点就是通过编排去实现一个单项成本的降低。第二个就是通过 Agent 之间的每一轮的 RSI，就是通过它自己的 Prompt 的沉淀，包括 Skills 的一个优化，然后在接下来不断地〔现场杂音〕，这个过程中是持续地下降了成本。所以它是越跑效率越高的一个架构。

## 统一底座如何连接模型、技能和设备

[02:45](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=165>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-1)

![大模型正在跨越“生成”到“执行”的边界](<../媒体/照片/a84.webp>)

*现场实拍　11:32:40　大模型正在跨越“生成”到“执行”的边界*

[02:45](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=165>)　**孙卓**　但实际上现在我们已经看到，就是基模能力也在不断变强吧。就是本身模型也在〔听不清〕这个系统。那为什么我们还需要一个系统？其实这里面系统还是对于，无论是 C 端还是企业客户，有很多的不可替代的一个优势。

![统一运行底座，连接模型、技能、应用与物理设备](<../媒体/照片/a85.webp>)

*现场实拍　11:32:58　统一运行底座，连接模型、技能、应用与物理设备*

[03:09](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=189>)　这个是我们的一个 Harness 架构。就是我们的 Harness 对比其他的，像 DeepSeek Harness，还有这个 Codex、WorkBuddy 这样的产品，它有两个差异化的特点。第一个特点就是，它更像一个散装乐高积木，就是把这种标准模块给到用户，让他们可以快速地根据自己的需求去落地匹配业务的 Agent。

[03:33](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=213>)　那我们对外说，其实我们是一个更适配 FDE 的一个 Harness。那么我们做到了一个前后端的解耦，就是可以方便企业的软件开发人员，或者是这个 FDE 团队，用我们的这种封装好的标准模块去快速落地适配业务的 Agent。

[03:54](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=234>)　第二块就是，我们可以通过我们 Harness，通过我们自己做的一套 MHS 的协议连接具身设备。这里面的话我们是做了两套协议，一套协议是对具身的一个控制，第二块是它内部的一些传感器，通过我们这套〔协议名称听不清〕，把实时的这种动作的反馈数据给到我们这个 Harness 平台。

[04:23](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=263>)　那么通过一个完整的、统一的这个 Agent 的一个控制平台，通过自然语言去跟单台的具身设备，或者是多台的具身设备去做一个交互，来发挥它的能力。

## 记忆与工作流如何交给现场开发团队

[04:37](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=277>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-2)

![模型、决策、工作流、记忆的协同](<../媒体/照片/a86.webp>)

*现场实拍　11:34:22　模型、决策、工作流、记忆的协同*

[04:37](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=277>)　**孙卓**　我们的 Harness 实际上包括几个模块。第一个模块就是我们的文本模型，它负责整个的规划跟决策。然后第二块是一个比较轻量级的决策模型，大概率是在几 B 以内的一个参数。然后第三块就是这个 Agent Loop。我们也封装了像沙箱的服务、记忆的服务跟编排的服务。

[05:04](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=304>)　未来的话，我们是会考虑在 Harness 里面把一些插件作为付费的插件，向企业去进行一个商业化变现。

![封装核心能力，赋能 FDE 快速开发](<../媒体/照片/a87.webp>)

*现场实拍　11:35:00　封装核心能力，赋能 FDE 快速开发*

[05:17](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=317>)　这个是我们封装的一些基础模块吧。就是里面包含我们自己的模型，或者是企业它想要用到的一些指定的模型。然后我们这里面还帮企业去做这个镜像的一个部署，包括结合这个 Infra 的一些推理优化的工作。

[05:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=336>)　然后第二块就是记忆，第三块是沙箱，然后是搜索与工具调用、上下文管理、运行状态监测等一系列的标准化模块，我们都给企业用户封装好。

[05:48](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=348>)　那么 FDE 团队也可以快速地，就是根据我们这个前后端解耦，去落地这个前端 UI。那么保证后台代码不变，这样的话也可以比较短时间地去结合自己的业务，去做一些 Agent 或者产品的开发。

## 规划和快速决策怎样配合

[06:06](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=366>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-3)

![LLM 规划与 Jev / Sys1 快速决策](<../媒体/照片/a88.webp>)

*现场实拍　11:35:48　LLM 规划与 Jev / Sys1 快速决策*

[06:06](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=366>)　**孙卓**　我们在控制具身这里，实际上是做了两步。第一步是用我们的模型去做整个任务的规划。第二步的话，是通过我们自己做的这个 Jev 的模型，去把比较简单的、好判断的这种任务去做一个快速的执行。

[06:29](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=389>)　这里面有一个，我们自己用我们的这个文本模型搭配这个决策模型，对比 GPT Terra〔拼写待核〕，在同样一个虚拟环境下，控制这个机器狗走出这个门的这样一个任务下，同样一个 Prompt，我们实际上花了不少时间。那么背后它对应的这个决策，对 AI 消耗的这个成本来说也是更低的。

[06:54](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=414>)　所以这个 Demo 基本上就是为了印证一个文本搭配一个决策模型，去替代一个大模型这样的一个逻辑。

![九项基准评测，Harness 与模型协同的真实表现](<../媒体/照片/a90.webp>)

*现场实拍　11:36:59　九项基准评测，Harness 与模型协同的真实表现*

[07:13](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=433>)　然后我们也自己评估了一下自己的 Harness，对比其他的这个 Harness 产品，能力到底是排在一个什么样的水平。我们这里面对比的是包括像 DeepSeek Harness 加上 DeepSeek V4.1-1017 这个版本。然后我们单看这个 Harness 能力的话，我们其实在很多的这个专项能力上，都表现还不错。

## MHS 接口把指令送到物理设备

[07:39](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=459>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-4)

![MHS，连接智能体与物理设备的标准接口](<../媒体/照片/a92.webp>)

*现场实拍　11:37:28　MHS，连接智能体与物理设备的标准接口*

[07:39](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=459>)　**孙卓**　对，然后后面的话，就是讲一下我们的这个 Harness 如何去跟物理世界去做连接。本质上这个 MHS 协议是 Anthropic 今年 8 月份提出来的，就是可以通过一套完整的硬件的协议标准，去让大语言模型去控制具身。

![从指令到动作，跨设备执行链路](<../媒体/照片/a93.webp>)

*现场实拍　11:37:53　从指令到动作，跨设备执行链路*

[08:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=482>)　这里面就分为三个步骤，第一步是大语言模型去理解这个任务，第二步我们可以通过协议传递指令，然后再完成这个终端具身设备的一个动作的执行。

[08:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=495>)　这里面是我们跟一个企业客户做的一个案例。

## 演示｜配电操作中模型和机器人各做什么

[08:24](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=504>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-5)

![天创机器人合作实践，现场演示视频](<../媒体/照片/a94.webp>)

*现场实拍　11:37:54　天创机器人合作实践，现场演示视频*

[08:24](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=504>)　**演示视频**　〔开头被杂音遮盖〕现场解决方案的前沿探索。双方的合作呢，不是简单地把大模型安装到机器人身上，而是共同去解决具身智能在电力巡检场景中看得懂、想得清、做得准的问题。

[08:40](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=520>)　在技术分工上，爱思科技主要是提供 VLM 视觉语言模型和任务模型，负责对我们的设备、操作指令和作业场景进行理解。那天创机器人呢，则是提供机器人的本体、运动控制和现场作业的能力，并重点去解决模型图像坐标与真实物理世界运动尺度的对齐问题。

[09:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=542>)　以配电操作为例，过去机器人已经能够完成按按钮、拧旋钮的动作。但当指令变成比如说“按下第二排第三个按钮”，或者是“将右侧的第二个旋钮拧到指定位置”的时候，难点就不只是去执行动作了，而需要准确地理解设备的布局、目标位置和操作顺序。

[09:24](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=564>)　模型如果过于关注执行能力的话，就可能会出现会操作但是找不准，或者是理解不准确的问题。

[09:33](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=573>)　那双方的合作的核心就是把爱思科技的场景理解与任务推理能力，同天创机器人的空间标定、运动控制和真机执行的能力结合起来，形成从理解指令、识别目标、空间定位、动作规划到安全执行的完整闭环。目前……〔视频停止〕

[09:52](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=592>)　**孙卓**　这里面实际上就是我们跟这些具身，包括机器人的企业合作，解决了他们之前在实际场景中的能力泛化问题。然后我们是通过这个文本加决策模型这样一个组合，去降低任务在执行过程中的这样一个延时的问题。

## 工作和复盘构成两轮循环

[10:16](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=616>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-6)

![工作与复盘双循环，把经验沉淀为能力](<../媒体/照片/a97.webp>)

*现场实拍　11:40:08　工作与复盘双循环，把经验沉淀为能力*

[10:16](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=616>)　**孙卓**　后面就讲一下我们自己做的一个 RSI 的逻辑。实际上它包含了几层。就是第一层的话，是在 Harness 去做一个 RSI，就是可以把每一轮交互过程中成功的经验沉淀到系统提示词层，然后封装成 Skills。

[10:37](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=637>)　包括一些常用的这种业务能力，把这个能力固化在这个工作流层。然后包括可以修改这个模型在调用工具时候的代码。那么通过这四个层面的优化，可以把相应的这个能力，持续地在我们的 Harness 层面去做一个提升。

![RSI 任务优化效果，四个内部案例](<../媒体/照片/a98.webp>)

*现场实拍　11:40:44　RSI 任务优化效果，四个内部案例*

[10:59](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=659>)　那这里面我们也做了这个三个案例去看它的效果。在〔听不清〕发布，包括 3D 场景构建，包括机器臂抓放物品，包括这个入库验收等一系列的案例里面，可以实现任务执行准确度的一个大幅提升，同时可以把执行成本做一个下降。

## 把真实任务反馈带回后训练

[11:23](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=683>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-7)

![后训练驱动，两轮 RSI，三项评测持续提升](<../媒体/照片/a99.webp>)

*现场实拍　11:41:05　后训练驱动，两轮 RSI，三项评测持续提升*

[11:23](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=683>)　**孙卓**　我们也有对比一些 Benchmark。这个是跑了两轮 RSI 之后，在三个榜单上的一个基点的提升，就是分的提升。第一个是 Humanity’s Last Exam，第二个是做自动化的 AutomationBench，第三个是做长期编程任务的 DeepSWE。

[11:38](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=698>)　举例，这个长期编程任务的这个榜单，在两轮 RSI 之后，它可以提升 23.08 个点数的一个成绩。就说明这个 RSI 在迭代效率上还是有明显的这个成绩的。

![真实任务驱动的模型自动化训练闭环](<../媒体/照片/a100.webp>)

*现场实拍　11:41:42　真实任务驱动的模型自动化训练闭环*

[11:58](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=718>)　对，然后其实 RSI 对于企业的意义来说，它主要给我们解决了两个问题。第一个是人在模型后训练过程中的人为操作失误问题。之前我们自己做一些模型后训，也会经常有一些效果不达预期的〔现场杂音〕。但是上了这套 RSI 之后，实际上是减少了人在这个过程中的一些对后训练的干扰。

[12:26](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=746>)　第二个比较核心的点就是，可以比较大地拉升我们显卡利用率。之前我们的推理卡片只有在工作日的白天用得比较多，实际上很多夜晚的时间是闲置的。那通过这样一个 AI 自主驱动去做模型后训，这样的能力实现之后，可以极大地拉升我们在这个显卡利用率层面的一个〔句尾听不清〕。

## 演示｜从对局记录里提取经验

[12:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=773>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-8)

![王者荣耀 3v3 对局演示](<../媒体/照片/a101.webp>)

*现场实拍　11:43:00　王者荣耀 3v3 对局演示*

[12:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=773>)　**孙卓**　这个是一个我们 Harness 自己组建的一个王者荣耀的战队。然后我们在线上做了一个三小时的直播。就是它的逻辑是用我们的文本模型做整个游戏的战术规划，然后用我们的 Jev 模型做摇杆的操作、走位。

[13:11](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=791>)　那每一轮的这种交互，它都会有一个明显的这种胜率的提升，就是它在持续地学习相关的一些〔被演示声音盖住〕。

[13:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=816>)　下面一个层面，就是刚才有提到，其实是两个层面的事情。第一个层面是 Harness 层面的自我进化。通过把成功经验沉淀在 Prompt 层，沉淀在这个 Skills 层，沉淀在 Workflow 层，沉淀在调用工具的方式层面里面。这是第一部分。

[13:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=833>)　第二部分的 RSI 是在这个模型的后训练层，由 AI 自主驱动整个后训练的一个流程，去减少人为的干扰，提升我们自己租赁的这个显卡的利用率。

## TTT 与运行中的权重更新

[14:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=842>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-9)

![TTT 让模型在运行时更新权重](<../媒体/照片/a102.webp>)

*现场实拍　11:43:15　TTT 让模型在运行时更新权重*

[14:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=842>)　**孙卓**　那么第三个层面实际上是，能否在执行任务过程中实时地修改模型的权重，让这个模型本身更适配未来的这个同类任务？所以我们在这里面尝试了 Test-Time Training 这个方向。这个概念是今年 8 月份 Ilya 提出的。

[14:22](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=862>)　那我们在这里面实际上在一个 0.9B 的 Jev 模型上做到了一个验证，就是更新的层面是在 LoRA 层面。那么每 30 分钟的话，可以让模型实时去修改自己的权重。从这个任务的执行，到经验数据的收集，然后到 Test-Time 的一个训练，然后再到模型本身的权重的更新。

[14:44](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=884>)　那么最关键的其实也是最后的一个再次验证的这个环节，就是模型权重修改之后，是否真正地让这个任务的执行变得更有效。

## 机械臂如何从每一轮尝试中学习

[14:57](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=897>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-10)

![机械臂，从任务执行到经验学习](<../媒体/照片/a103.webp>)

*现场实拍　11:44:47　机械臂，从任务执行到经验学习*

[14:57](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=897>)　**孙卓**　这边就是我们的一个针对 TTT 的一个 Demo。就是我们在一个 Franka Panda 七轴机械臂的这样一个仿真环境里，做一个物品抓取的一个测试。

[15:13](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=913>)　大家可以看到我们这里面叠加了两部分的自我进化能力。第一部分就是刚才提到的这个 Harness 层的一个 RSI，第二个就是我们在这个决策模型里面去做了一个实时的权重修改。

[15:28](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=928>)　那么在每一轮这个机械臂抓取物体的过程中，通过 RSI 层面的经验沉淀，包括这个 Jev 模型的权重修改，它在接下来的这个抓取的准确率上，会有一个极大的提升。

## 三层 RSI 分别改变了什么

[16:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=962>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-11)

![这套机制更贴合哪一种 RSI？](<../媒体/照片/a104.webp>)

*现场实拍　11:45:44　这套机制更贴合哪一种 RSI？*

[16:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=962>)　**孙卓**　对，其实总结起来就是，我们现在在自我进化这个，无论是 Harness 层面还是模型层面，我们比较落地的是第一层和第二层。那么第三层这个 TTT 是已经在一个比较小参数的模型上去做了一个验证。

[16:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=975>)　但是前两层的话，其实是在国内的高端显卡越来越受限的情况下，我们如何通过 Harness 去拿到更多的这个场景里面的 Trace 数据，然后通过一个自我迭代的机制，去不断地提升整个系统的能力，去完成同样一个参数更大的大模型〔现场杂音〕才能完成的任务。

![从任务执行，到经验积累，再到能力迭代](<../媒体/照片/a105.webp>)

*现场实拍　11:46:27　从任务执行，到经验积累，再到能力迭代*

[16:45](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1005>)　对，其实总结起来，我们在 Harness 做几件事呢？第一件事情是，我们是做了一个更面向 B 端的、更模块化的、快落地的一个 Harness。然后第二个差异化点，就是我们可以通过这套协议去控制具身设备，通过自然语言做交互，实现一个能力的泛化。

[17:06](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1026>)　第三块的话就是我们在自我迭代的一个机制上做了三层验证，然后其中的两层已经在我们的产品线上去发挥模型的作用。对，就是从解决这个任务，到系统层面地提升能力，我们在这里面做了很多探索。今天分享到这儿，谢谢大家。

## 问答｜低时延交互与具身执行

[17:32](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1052>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-12)

[17:32](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1052>)　**主持人**　接下来呢，我们进入提问环节，大家有没有问题？

[17:41](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1061>)　**观众**　OpenAI 的 Skydive，最近大家也发现，它可以用非常短的时延去进行一些 Computer Use。然后这个产品，其实大家知道它做了一些具身方面的尝试。然后这种新的工程化的解决方案，咱们有没有借鉴它的思路，有一些新的思考？

[17:59](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1079>)　**孙卓**　有的。其实 Skydive，它本质上是通过两个双工模型的。就是它上层的这个语音模型是一个双工模型，就是可以实时地去跟它对话，然后打断它，然后去完成这个新的语义的理解。

[18:19](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1099>)　然后第二个双工模型，是它底层的这个后训练过的 Terra〔拼写待核〕模型。这个后训练过的 Terra 模型，它可能更适配它的这种底层更流式的这种 Computer Use 的业务场景。

[18:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1114>)　那跟之前的 Computer Use 不同的是，之前的可能是在屏幕上做截图，然后再把这个图片给到大语言模型去做一个分析理解，然后再做任务规划。那现在 Skydive 做的是，从代码层、从 Shell 层去直接让这个模型去做一个双工的规划。

[18:52](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1132>)　〔现场杂音〕强在把这个 Computer Use 做了一个范式的转移，然后通过模型直接跟底层代码进行交互，然后来降低延迟，来提升 AI 在操作这个电脑工具的一个灵敏度。所以这里面我们也是有在探索，因为它也刚出来，相关的这种经验也在学习做积累。

## 问答｜不改变权重，只优化上下文还有价值吗

[19:30](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1170>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-13)

[19:30](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1170>)　**观众**　你好，我想问一下，刚才我看到您在做这个 RSI 的时候，下面有一个是基于后训练，〔听不清〕，TTT，就是边用边训练。我想问一下，就是像这种纯 Context，或者说这种经验积累、资料优化的这种，就不改变模型本身的这种 RSI，您觉得它的效果相比于这种去训练，它的效果会是……〔周围说话声重叠〕就是不改变模型本身，去做这种纯 Context 的优化，还有没有价值？

[20:09](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1209>)　**孙卓**　就是你是在这个提示词层面去做优化？

[20:12](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1212>)　**观众**　对对对。就是您觉得相比于去直接做后训练，就这个纯提示词层面的优化还有没有价值？它能提升的上限大概有多少？就是您觉得够不够用？

[20:24](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1224>)　**孙卓**　我觉得，就是我不知道，这个可能是我自己的判断啊，就是半年以内，如果要实时修改权重，在很大参数的文本模型上去做改变，就是 TTT 在我们大参数的模型上，是很难去快速落地实现的。

[20:43](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1243>)　所以当前优化的层面，还是更多的是在 Harness 跟 AI 驱动的模型后训这两个层面。然后 TTT 的话，实际上是一个大家都在探索的方向。我的理解是，就是硅谷那边也没有很快的一个进展，就是在实时修改权重的这个〔句尾听不清〕。

[21:06](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1266>)　**观众**　好，谢谢。

## 问答｜怎样衡量前两层的提升

[21:09](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1269>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t4-14)

[21:09](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1269>)　**主持人**　您好，那边有个问题。

[21:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1275>)　**观众**　刚才讲的这个三层 RSI 的话，现在是在第一层和第二层，〔听不清〕。我想问一下第一层和第二层，从目前效果来看的话，比如说有一些指标，能够分别提升的点是多少？就是第一层、第二层〔提问尾音听不清〕。

[21:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1296>)　**孙卓**　其实第一层跟第二层，它的目的不一样。第一层更是想帮企业去完成一个任务，希望让这个 Harness 越用越好，越用越好用，然后越用成本越低。所以第一层的 Harness 层的 RSI 是解决这个问题。

[21:55](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1315>)　第二层其实是更多地站在我们公司的层面去，如何去提升我们的模型的后训的效率，以及拉升我们自己的对显卡的一个利用率。它本质上解决的是我们自己的问题，然后第一个 RSI 更多是解决客户的问题。

[22:19](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1339>)　那么第一层更站在产品的角度去服务客户，第二层更站在我们自己运营，自己去做一个公司，去做整个的后训，如何去提升它的模型后训的质量，第二个是如何降低我模型后训的成本。

[22:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1356>)　**观众**　第一层这个 Harness〔周围杂音〕，有一些效果的提升？

[22:46](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1366>)　**孙卓**　对，第一层的 RSI 就是在 Harness 里面，比如说企业它每一个部门，它可能的工作是比较同质化的。那通过第一层这个 RSI，就可以让同类型的工作，通过我们的 Harness 去执行的话，越用速度越快，然后成本越低，然后执行的通过率更高一点。

[23:12](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/4.mp3#t=1392>)　**主持人**　OK，大家还有问题吗？〔听不清〕如果没有的话，那我们本次这个 Harness Engineering 的专场就告一段落。好，再次感谢我们的……〔录音结束〕
