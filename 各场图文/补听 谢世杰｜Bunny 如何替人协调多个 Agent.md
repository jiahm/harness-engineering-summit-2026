# 补听　让 Agent 协调 Agent，把注意力还给人

> **免责声明**　资料由参会者个人整理，不代表主办方、讲者或其所在机构的立场。内容可能有误，相关权利归原权利人。请勿擅自转载或商用。 [更正或下架反馈](https://github.com/jiahm/harness-engineering-summit-2026/issues/new)

**谢世杰**　MiniMax · 高级研发工程师　｜　AI Agent　｜　议程 17:00

[回放与图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11)　·　[本场相册](https://jiahm.github.io/harness-engineering-summit-2026/实拍相册.html#t11)　·　[回到全天索引](../全天内容索引.md)　·　[官方 PDF](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf>)

十几个任务窗口一起跑，第二天早上，哪些事值得人看一眼？谢世杰拆开 MiniMax Code 的 Bunny，讲它怎样把工作派给执行者，查回用户的原话，对照交付物验收，最后只把需要人决定的事送到眼前。

> 这是皇冠宴会厅 1 的 AI Agent 专场。录音从现场第 6 页中途开始，结束于主持人邀请提问，未录到问答。照片中的现场版共 16 页，官网版共 19 页，以下页码按官网版对应。

*正文依录音和投影按内容整理。引用块为现场原声摘录，整理了断句和部分口头重复。其余段落为转述。*

## 让同一条对话一直用下去

[00:00](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=0>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-0)　[对照课件第 7 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=7>)

谢世杰希望，哪怕手头有多件事，使用者也不必挨个新建对话。Bunny 的主会话长期保留，随时能接新消息。底下由 MiniMax Code 提供模型、额度、会话和沙箱。再往上是保存进展的持久层，主会话据此决定派给谁、如何验收、什么时候发简报。

> [00:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=15>)　「整个 Bunny 就是一个长期不断去运行的一个 Agent。」

![让同一条对话一直用下去](<../媒体/照片/p115.webp>)

*现场实拍　17:10:13　让同一条对话一直用下去*

## 一条消息如何唤醒执行者

[01:41](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=101>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-1)　[对照课件第 8 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=8>)

主 Agent 和被派出去的 Agent 都由事件唤醒。中间产物和最终结果也会变成事件，回到 Inbox，互相衔接的系统不用直接依赖彼此。调用模型之前，程序先过一遍规则。比如请求过密或额度不足，就可以先拦住，省掉一次昂贵的推理。

> [02:00](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=120>)　「然后它所有的中间产物和它的结果，也全部会变成事件，再回到 Inbox 里面。」

![一条消息如何唤醒执行者](<../媒体/照片/p116.webp>)

*现场实拍　17:11:46　一条消息如何唤醒执行者*

## 什么结果值得打断人

[02:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=173>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-2)　[对照课件第 8 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=8>)

执行者拿到结果，未必立即发给用户。中途产生的结论如果只用来推进下一步，就直接送回收件箱，继续下一轮。Outbox 是唯一面向人的出口，简报可以只留在电脑窗口里，需要人拍板、审批，或者真正拿到重要交付物时才打断人。

> [03:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=214>)　「然后当真正需要你去做决策，或者是去做审批，又或者是一些重要的最终的结果的时候，它才会去给到你。」

![官方课件第 8 页](<../媒体/课件/11-08.jpg>)

*课件对照 · 第 8 页*

## 窗口用到六成就开始压缩

[03:53](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=233>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-3)　[对照课件第 9 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=9>)

长对话的难处是，压缩历史消息时，用户可能还在打字。团队把后台异步压缩提前到上下文窗口占用约 60% 时。用户照常发消息，系统等压缩完成，再把这段时间新收到的对话接到压缩结果后面。现场图还标出了应对突然涌入大段日志的 95% 硬线。

> [04:32](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=272>)　「当然你压缩的时候，我们是不会阻止用户继续对话的。」

![窗口用到六成就开始压缩](<../媒体/照片/p119.webp>)

*现场实拍　17:14:07　窗口用到六成就开始压缩*

## 光有摘要，还不知道哪件事做完了

[04:51](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=291>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-4)　[对照课件第 9 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=9>)

压缩完成后，先组装系统提示词、工具和摘要。谢世杰特别提到中间的“交接头”，里面要有正在推进的事项、已有记忆、进展状态和用户之前的请求。最后再接上最近的消息。用户接着问时，模型才知道哪些已经做完，哪些还得往下走。

> [05:19](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=319>)　「第二部分就是我们的交接头。交接头这部分是比较重要的。」

![官方课件第 9 页](<../媒体/课件/11-09.jpg>)

*课件对照 · 第 9 页*

## 相关任务共用一份事项记录

[05:59](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=359>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-5)　[对照课件第 10 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=10>)

有的任务互不相干，有的实际上在推进同一件事。Bunny 派发时发现关联，就建一个事项空间，把相关或重复的任务绑在一起。新会话有了进展，就更新这件事的描述。用户最初怎么说、后来怎么拍板，另存本地原文，再用 BM25 检索和调取。

> [06:14](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=374>)　「因为有些任务其实是正交的，就它不相关，有些任务它其实是有些关联性的。」

![相关任务共用一份事项记录](<../媒体/照片/p120.webp>)

*现场实拍　17:16:05　相关任务共用一份事项记录*

## 状态账本也要分配篇幅

[07:05](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=425>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-6)　[对照课件第 10 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=10>)

还在推进的任务和已经完成的事项，像日志一样逐条追加到账本。换段后查账本，系统用时间戳挑选仍然有效的记录，并为不同类型的信息预留位置。比如规矩和约束占多一些，待答项少一些，免得一种状态挤掉其余内容。用户偏好另存进长期记忆。

> [07:36](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=456>)　「比如说一些规矩和约束，它的比例会要高一点，然后它其他的一些会低一点。」

![官方课件第 10 页](<../媒体/课件/11-10.jpg>)

*课件对照 · 第 10 页*

## 关掉原文检索后，得分降到了 0.47

[07:54](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=474>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-7)　[对照课件第 11 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=11>)

普通会话默认约到 95% 才压缩。团队又逐一试了 60%、70%、80%、90%。现场图里，95% 才压的得分为 0.62，60% 就压为 0.65。保持早压，关掉原文检索，得分降到 0.47。在另一项 LongMemEval-S 测试中，早压加原文检索的准确率为 78.8%，无检索基线为 51.5%。

> [08:27](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=507>)　「我们对六十、七十、八十、九十全部做了实验。」

![关掉原文检索后，得分降到了 0.47](<../媒体/照片/p122.webp>)

*现场实拍　17:18:01　关掉原文检索后，得分降到了 0.47*

## 更贵的模型放在协调端还是执行端

[09:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=555>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-8)　[对照课件第 12 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=12>)

团队让协调和执行两端都用 MiniMax M4，基准得分 0.700，每题 12.87 元。保留 M4 把关，换 DeepSeek Flash 执行，现场表里的得分为 0.676 到 0.689，花费降到每题 2.97 到 5.73 元。反过来让 Flash 管 M4，得分更低，成本反而高过基准。

> [10:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=610>)　「但是它的成本却大幅下降，降了一半还要多。」

![更贵的模型放在协调端还是执行端](<../媒体/照片/p123.webp>)

*现场实拍　17:19:21　更贵的模型放在协调端还是执行端*

## 五步以内，主会话自己验

[10:46](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=646>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-9)　[对照课件第 13 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=13>)

第一步由代码拦截文件截断、执行者尚未跑完等问题，第二步再让 Agent 查验。一次任务三五次工具调用就能完成，再启一个验收 Agent 未必划算。团队把分界放在五步，五步以内由主会话自行核对，更大的交付才交给独立的验收者，对照用户原话看实物。

> [11:30](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=690>)　「那怎么去衡量小和大呢？」

![五步以内，主会话自己验](<../媒体/照片/p124.webp>)

*现场实拍　17:20:57　五步以内，主会话自己验*

## 急事直接开，多线任务交给 Bunny

[12:04](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=724>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-10)　[对照课件第 6 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=6>)

线上用户自然形成了两种用法。只办一件急事，自己开一个普通会话就行。手头有好几条线，才值得把协调交出去。有人一次开十几个窗口，到第二天早上再集中看汇报。现场举的例子里，独立开发者把规范写进 SKILL.md，留给后台夜里跑回归测试。

> [12:28](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=748>)　「然后你越多的话，整个注意力节省得也越多嘛。」

![急事直接开，多线任务交给 Bunny](<../媒体/照片/p125.webp>)

*现场实拍　17:22:06　急事直接开，多线任务交给 Bunny*

## 从信任口头交卷到强行挑错

[12:47](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=767>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-11)　[对照课件第 16 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=16>)

最初验收很轻，依据执行者的总结做个判断就交付，结果文件只写了一半也能过。后来又硬性要求找出一个问题，复核反而消耗大量 Token。官网课件给的例子是八道本来正确的题被改坏了七道。团队最后才改成先用代码查，再按交付大小决定验到哪一步。

> [13:11](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=791>)　「所以这个时候它可能只写了一半也说完成了。」

![官方课件第 16 页](<../媒体/课件/11-16.jpg>)

*课件对照 · 第 16 页*

## 不让协调者自己下场干活

[13:44](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=824>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-12)　[对照课件第 16 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=16>)

主控有时拿到任务就亲自做，用户问一句话也得等很久。团队先用提示词强调它只负责协调，再收回写入和后台执行等工具，最后给工具运行加时间限制。遇到一跑就要三五分钟的操作，就拦下来，改派给执行 Agent 去做。

> [13:44](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=824>)　「第二个就是我们的这个 Bunny，它有时候会倾向于自己去干活。」

![官方课件第 16 页](<../媒体/课件/11-16.jpg>)

*课件对照 · 第 16 页*

## 跨项目分派，围绕一个人的工作

[14:24](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=864>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-13)　[对照课件第 17 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=17>)

谢世杰把 Bunny 与多终端编排、单个代码仓库里的多层派单作了比较。一个人可能同时改代码、写材料、查问题，最稀缺的是切换和审阅所需的注意力。Bunny 把用户原话和目标直接派给执行者，自己保留跨任务的上下文，跟进结果。

> [14:45](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=885>)　「我们其实面向的是谁？就面向的是这种人的稀缺的注意力，去做的整个的一个产品的架构。」

![跨项目分派，围绕一个人的工作](<../媒体/照片/p126.webp>)

*现场实拍　17:24:31　跨项目分派，围绕一个人的工作*

## 合上电脑后，任务怎样继续

[15:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=910>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t11-14)　[对照课件第 18 页](<../官方课件/补听 谢世杰｜让 Agent 协调 Agent，把注意力还给人.pdf#page=18>)

谢世杰把端云常驻和评测列为下一步。前者希望用户合上电脑仍能派活，任务可回本机跑，也可唤醒云端沙箱。后者要验证长时间协作中的记忆和约束能否保留。当两种设计各有道理，团队会用评测选择，并计划把积累的评测陆续开源。

> [15:45](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/11.mp3#t=945>)　「当你觉得 A 和 B 都有理的时候，那么做一道评测其实是非常直接的一个方式。」

![合上电脑后，任务怎样继续](<../媒体/照片/p127.webp>)

*现场实拍　17:25:17　合上电脑后，任务怎样继续*
