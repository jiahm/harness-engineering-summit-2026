# 10　龙虾热后，云端 Agent 的产品探索与团队协作

> **免责声明**　资料由参会者个人整理，不代表主办方、讲者或其所在机构的立场。内容可能有误，相关权利归原权利人。请勿擅自转载或商用。 [更正或下架反馈](https://github.com/jiahm/harness-engineering-summit-2026/issues/new)

**钟宇澄**　腾讯 · 产品总监　｜　AI Native 产品　｜　议程 17:00

[回放与图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10)　·　[本场相册](https://jiahm.github.io/harness-engineering-summit-2026/实拍相册.html#t10)　·　[回到全天索引](../全天内容索引.md)

一场原本只想帮同事装 OpenClaw 的活动，怎么变成了深圳腾讯大厦前的长队？钟宇澄从轻量云团队的装机经历讲起，回看早先错过的 MCP 托管窗口，以及后来分头做云端助手、开发环境和技能社区的原因。

> 录音从钟宇澄回顾年初热点开始，到他邀请观众提问为止，未录到问答。现场投屏共 19 页，照片覆盖 16 个不同页面。后半段有邻近人声和杂音。

*正文依录音和投影按内容整理。引用块为现场原声摘录，整理了断句和部分口头重复。其余段落为转述。*

## 卖云服务器的人开始帮同事装龙虾

[00:00](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=0>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-0)

钟宇澄请听众回想年初的 OpenClaw 热潮。他所在的团队做云服务器，原本与 AI 没多少关系。那段时间，社交平台上有人花几千元买 Mac mini，机器一度断货，还有人开价一两千元上门安装。公司里也有同事来问，能否帮忙免费装一套。

> [01:14](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=74>)　「实际上跟 AI 是没什么关系的。」

![卖云服务器的人开始帮同事装龙虾](<../媒体/照片/p97.webp>)

*现场实拍　16:35:07　卖云服务器的人开始帮同事装龙虾*

## 五天筹备，一次内部活动对外开放

[01:49](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=109>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-1)

团队最初只打算在公司内部帮大家装机。到了 3 月初，市场同事提议把活动向公众开放。投屏列出筹备期只有五天，预算三千元，现场依次开通云主机、接模型、连 QQ 或企业微信。钟宇澄说，活动预告在腾讯云视频号的播放量超过三百万次。

> [02:22](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=142>)　「我们就面向公众开放。」

![五天筹备，一次内部活动对外开放](<../媒体/照片/p98.webp>)

*现场实拍　16:35:56　五天筹备，一次内部活动对外开放*

## 从轻量云到游戏开服

[02:41](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=161>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-2)

这支团队早年做通用云服务器。2020 年疫情期间不便登门拜访客户，他们试着把原本要当面讲的复杂方案做成用户自己就能上手的 Lighthouse。到 2024 年初，《幻兽帕鲁》流行，团队又把开服和配置做进云平台，让玩家很快就能邀请朋友一起玩。

> [03:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=214>)　「主打的就是把这个复杂度留在云上面，让用户能够开箱即用。」

![从轻量云到游戏开服](<../媒体/照片/p99.webp>)

*现场实拍　16:38:07　从轻量云到游戏开服*

## 一月下旬，团队为什么看中云端托管

[04:10](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=250>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-3)

最初团队只看到一个可以部署到服务器上的热门应用。试用后，他们发现，用户能在熟悉的即时通信工具里随时叫 Agent 办事。讲台上的时间线把变化放在 1 月 26 日上午、下午和次日。云端托管正好让助手独立运行，个人电脑关机后也能继续工作。

![一月下旬，团队为什么看中云端托管](<../媒体/照片/p100.webp>)

*现场实拍　16:40:54　一月下旬，团队为什么看中云端托管*

![一月下旬，团队为什么看中云端托管](<../媒体/照片/p101.webp>)

*现场实拍　16:41:19　一月下旬，团队为什么看中云端托管*

## 同一台云电脑，两种需求

[05:25](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=325>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-4)

早期方案把安装、模型配置、接入聊天工具和装技能都尽量简化了，热度退去后，留下来的却多是懂一点技术的人。普通人听到还要先买一台云服务器，就可能打退堂鼓。开发者恰好相反，更愿意拿到一台能改配置、换模型、自己折腾的云电脑。团队在三月开始分开设计两条产品线。

![同一台云电脑，两种需求](<../媒体/照片/p102.webp>)

*现场实拍　16:42:08　同一台云电脑，两种需求*

## 从游戏助手到控制台助手

[08:20](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=500>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-5)

团队在做游戏开服时就试过 AI 助手。到了 2024 年下半年，他们又把类似的交互搬到云控制台，先做知识库检索和问答，后来让 Agent 自主规划、调用工具。钟宇澄回头看，这些功能帮助用户操作了现有产品，但平台的主要生意仍然是托管应用。

> [10:08](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=608>)　「我们就是在云上去托管各种各样的应用。」

![从游戏助手到控制台助手](<../媒体/照片/p103.webp>)

*现场实拍　16:43:50　从游戏助手到控制台助手*

## 为什么花三个月做 MCP 托管会错过时机

[10:11](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=611>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-6)

让用户说一句话生成 MCP Server，部署在云上，再由本地 Agent 调用，听起来正合团队所长。但完整的发布、运维流程走了三个月，别的服务一两天就能上线。他说上线后峰值只有几百个用户。团队由此把产品定位、协作方式和进入市场的时间放到一起衡量。

> [10:54](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=654>)　「结果我们整整花了三个月时间才上线。」

## 把助手和工作环境分开

[11:26](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=686>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-7)

装机活动刚结束，团队便在内部讨论，面向大众的助手应像独立的在线服务一样，注册就能用，这条路线后来叫 LightVela。另一头，技术用户越来越常借助 Agent 操作云资源，团队决定把底层能力重新设计，做成供 Agent 直接使用的 LightSpace。

> [12:46](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=766>)　「那我们的产品是不是要把底层这些能力重新做一轮的这种重构，面向 Agent 去设计？」

![把助手和工作环境分开](<../媒体/照片/p104.webp>)

*现场实拍　16:47:00　把助手和工作环境分开*

## 国内用户下载技能经常失败

[13:02](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=782>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-8)

另一个项目 SkillHub 源于国内用户从海外 ClawHub 下载技能速度慢、经常失败。团队希望分担下载负载，花约三天做出初版。钟宇澄提到，早期与 OpenClaw 创始人的沟通有过不愉快，后来仍持续沟通。随着其他 Agent 出现，社区也开始面向更多工具开放。用户在对话里就可以让 Agent 寻找和安装所需技能。

> [13:41](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=821>)　「是不是能够给中国用户去提供一个 SkillHub？」

![国内用户下载技能经常失败](<../媒体/照片/p105.webp>)

*现场实拍　16:48:48　国内用户下载技能经常失败*

## 几块钱卖一份技能，还是为服务收费

[14:34](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=874>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-9)

有人建议利用社区流量，把 Skill 按份出售。钟宇澄担心，一份能复制的说明书容易产生版权问题，也很难支持持续交易。团队换了一个收费对象。现场图中，用户免费安装技能，调用背后的服务时通过 SkillPay 付费，创作者可以从服务中获得收入。

> [15:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=915>)　「一个 Skill，它基本上就一个，最简单就是一个说明书。」

## 一个助手能不能长期用下去

[16:58](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1018>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-10)

钟宇澄想解决的是，用户试两三天就把助手放在一边。LightVela 在四月下旬以独立站形式上线，团队没有急着推广。服务器配置虽然藏起来了，上下文仍会溢出，助手也会忘事。团队继续内部打磨，到七月免费公测，先靠社区传播，年底才自己开始推广。

> [18:14](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1094>)　「这些问题你可能能解决百分之九十九，但是一旦有百分之一的这个问题，你的产品其实都还不算成熟。」

![一个助手能不能长期用下去](<../媒体/照片/p106.webp>)

*现场实拍　16:52:27　一个助手能不能长期用下去*

## 助手做出的网站也要能上线

[19:03](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1143>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-11)

在同类产品越来越多时，团队把个性化和创作放到一起考虑。使用者可以自己设置助手，让它逐渐记住偏好。要搭网站或做小程序时，助手可以继续调用云端已有的基础设施，把作品部署上线，再给其他人一起使用、协作修改。

> [19:43](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1183>)　「我们还是希望它是一个云端的一个创作平台。」

## 把自己用的底层设施开放出来

[20:15](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1215>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-12)

做 LightVela 时，团队反复处理运行环境、沙箱、记忆管理等问题，发现别的开发者也躲不开这些事。于是他们把底层能力做成 LightSpace。团队曾担心新产品分流原有云服务器客户，最后仍决定做。一个空间提供持续运行的工作区和托管区，代码写完可以直接发布、再交给同事编辑。

> [20:58](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1258>)　「我们其实在立项的时候也犹豫了很久。」

![把自己用的底层设施开放出来](<../媒体/照片/p107.webp>)

*现场实拍　16:56:40　把自己用的底层设施开放出来*

## 传统云团队如何调配人手

[22:25](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1345>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-13)

安全、稳定、可靠一直是云服务器团队的要求，发布和运维也因此高度流程化。MCP 的经历让团队看到，沿用原有节奏很容易错失机会。钟宇澄引用几天前的人力盘点，约五六成的人力已投入 AI Native 项目，约四成仍在维护存量业务。

> [22:46](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1366>)　「云服务器最重要的什么呢？安全、稳定、可靠。」

![传统云团队如何调配人手](<../媒体/照片/p108.webp>)

*现场实拍　16:58:08　传统云团队如何调配人手*

## 需求先跑起来，再把分支交出去

[23:46](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1426>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-14)

过去产品经理先写 PRD、发文档。现在评审时，至少要有一版能在测试环境运行的 Demo。需求和相关材料放进同一个 Git 仓库，交接时给分支或直接提合并请求。小改动由产品用 AI 修改、研发评审。中等需求先搭前端，研发在同一分支接后端。复杂需求仍要试用、评审、排期。

> [23:58](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1438>)　「你先不要给我文档，我没有时间去看你的文档。」

![需求先跑起来，再把分支交出去](<../媒体/照片/p110.webp>)

*现场实拍　16:59:28　需求先跑起来，再把分支交出去*

## 按项目组队，共用云上工具

[25:47](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1547>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-15)

原来按产品、设计、前端、后端等职能分工，现在按项目拆成小队。现场图标出每组通常五到十人，从第一版 Demo 一直负责到测试上线。不同项目共用云端 Agent 和技能，把项目约定、评审记录放在共同仓库里。负责人也要下场参与一线工作，帮团队做取舍、解决难题。

![按项目组队，共用云上工具](<../媒体/照片/p111.webp>)

*现场实拍　17:01:41　按项目组队，共用云上工具*

## 十倍是怎么算出来的

[28:38](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1718>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-16)

钟宇澄坦言产出很难直接衡量。投屏写的迭代效率提升十倍，用的是相近人力在较长时期内交付的需求数。需求有难有易，他认为要把周期拉长、数量放大再比较。过去云上功能常按一两个月迭代，如今团队每天都在更新，适合多人协作的工作也逐步搬到了云上。

> [28:58](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1738>)　「这个问题没法回答，说实话，因为你也很难衡量这个产出。」

![十倍是怎么算出来的](<../媒体/照片/p112.webp>)

*现场实拍　17:04:26　十倍是怎么算出来的*

## 从每日例会到 LoopForge

[30:17](<https://jiahm.github.io/harness-engineering-summit-2026/媒体/录音/10.mp3#t=1817>)　[定位图文](https://jiahm.github.io/harness-engineering-summit-2026/#t10-17)

团队把内部云上协作的经验做成开源项目 LoopForge。钟宇澄举了晨会安排任务、晚上汇总项目进度的例子。先把工作搬上云，保留原来的角色和步骤，反复出现的环节再逐步自动化。现场图展示了研发过程中的另一种用法，由 Agent 推进执行，人在需求、设计、合并三个节点确认。演讲到此结束。

![从每日例会到 LoopForge](<../媒体/照片/p113.webp>)

*现场实拍　17:06:04　从每日例会到 LoopForge*
