---
layout: default
title: Google Cloud Tech：生产级 Agent Loop 的四层结构（Learn / Guard / Review / Score）
date: 2026-12-08
category: notes
---

**来源：** Google Cloud Tech（[@GoogleCloudTech](https://x.com/GoogleCloudTech)）X 长文《[How Google engineers build production AI agent loops](https://x.com/GoogleCloudTech/status/2129999268446400616)》，2026-12-08 发布（北京时间约 01:59）。署名作者是 Google Cloud 的两位 Senior Developer Relations Engineer：[@ljhenne007](https://x.com/ljhenne007) 和 [@smithakolan](https://x.com/smithakolan)。

**性质说明：** 这是一篇设计思路文章，没有实验数据，也没有给出效果对比。文中提到的 Gemini、Google Cloud Developer Plugin 是 Google 自家产品，带有产品推广成分；Terminal-Bench、DeepSWE 只是作为基准测试的例子被点名。

## 一段话总结

作者的核心说法是：**“一个普通的模型加一套好的 harness，稳定地胜过一个很强的模型加一套差的 harness。”** 两三年前，人是循环本身：复制代码、粘贴报错、反复到代码能跑为止，相当于在模型和终端之间当“人肉中间件”。从 prompt engineering 转到 loop engineering，就是把人从这个角色里换掉。agent loop 的核心很简单：给模型配上工具（命令行、文件系统、MCP server），外面套一个 while 循环。裸循环很脆，要在外面补四层，每层对付一种失败方式：**Learn** 解决无状态和上下文腐烂，**Guard** 解决作者偏见和假绿灯，**Review** 解决隐蔽的技术债和界面问题，**Score** 解决改了 harness 之后的悄悄退化。

## 先说清楚几个概念

- **LLM 本身是无状态的预测引擎：** 输入 prompt，输出 token，然后状态清零。
- **harness：** 夹在底层模型（如 Gemini、Gemma）和最终应用之间的软件层。它把模型当成一个固定的黑盒，在周围搭系统让它变可靠。
- **agent loop 住在 harness 里：** 中心的引擎就是“模型 + 工具 + while 循环”。

## 第 1 层 Learn：管理上下文窗口

对付的失败方式是**无状态和 context rot**（上下文腐烂）。每一轮循环都从组装上下文窗口开始：给少了，模型会瞎编不存在的命令行参数或过时的 SDK；一股脑塞进一本上千页的手册，上下文窗口会爆，模型也会忘了任务。Layer 1 在 agent 行动之前管理上下文，分三块：

- **简明的上下文地图：** 不放一本会过时的大手册，只给循环一张轻量的地图，比如 `AGENTS.md`，告诉 agent 仓库怎么组织、下一步该去哪里看。
- **持久记忆：** 模型在两次运行之间什么都不记得。长任务里，循环把 markdown 计划和任务清单写在磁盘上，记录哪些做完了、哪些失败了、下一步是什么。
- **模块化的 agent skills 和插件：** agent 不用每一轮都带着 Cloud Run 或 IAM 的说明，而是把专门的工作流打包成磁盘上的 skill，harness 在循环真正需要时才把 skill 和文档拉进来。Google 把这些打包成了 **Google Cloud Developer Plugin**，可以装进 Claude Code、Antigravity、Codex 这类编码 agent，里面有官方的 Google Cloud CLI 护栏、认证方式，以及对 Developer Knowledge MCP server 的实时访问（以上为文章所述）。

按作者的说法，这样 agent 能随时学新的领域知识，又不会撑爆上下文窗口。

## 第 2 层 Guard：确定性护栏和测试驱动开发

场景：agent 写完代码，跑了构建，零语法错误，于是停了。但**没有语法错误不等于代码做了你要的事**。如果生成代码的模型同时决定什么叫“够好”，它会在第一个绿灯就宣布胜利，这就是作者所说的 **author bias**。Layer 2 用快速、确定性的护栏包住循环：

- 沙箱执行环境，失控的命令碰不到生产环境。
- 静态分析工具（linter、类型检查、SAST、SCA、结构测试），用来强制你的架构约束。
- 自动化测试套件，验证代码真的能工作。

这些护栏汇合到规格驱动和测试驱动开发（SDD / TDD）上。循环对着真实的测试套件跑，测试失败不是终点，错误直接喂回循环，让 agent 自己修。**当 agent 撞到盲点时，不要只改 prompt，而要更新它的 skills，并加一个回归测试把这个错锁住，让同样的错误不再发生。**

## 第 3 层 Review：语义和多模态审查

场景：代码能编译、没有越过模块边界、单元测试全过，可以合并了吗？作者说还不行。代码可以 100% 通过单测却仍然是错的：可能引入了 linter 查不出的细微技术债；或者是前端改动，DOM 元素都在所以测试通过，按钮却渲染到了屏幕外 50 像素的地方。确定性测试只能抓你想到要写断言的东西。Layer 3 把**生成和批评拆开**：

- **独立的 reviewer agent：** 不让写代码的 agent 给自己批作业，harness 另起一个独立的 reviewer agent，对照你的工程标准审 diff。例如在一个全新的、没有偏见的上下文窗口里让 Gemini 来审。
- **多模态 UI 检查：** Gemini 原生多模态，循环可以用 headless browser 把应用跑起来，截图或录屏，在人类工程师最后签字之前，先看这个功能实际长什么样、行为是否正确。

审查如果发现问题，诊断信息再喂回循环做下一轮。

## 第 4 层 Score：给 harness 本身打分

作者把它比作车库里的诊断测试台。前三层给了你执行单个任务的完整运行时引擎，但假如你改了 `AGENTS.md`、加了一个 MCP 工具，或者升级了模型，在某个任务上看到明显改善，**怎么知道 agent 没有在另外十个任务上悄悄退化？** Layer 4 在两个层面评估和打分：

- **宏观端到端基准：** 像 Terminal-Bench 或 DeepSWE 这样的套件，给 agent 几十个真实的容器化代码仓库，统计它端到端解出多少任务。
- **快速行为评估：** 宏观分数说不出“为什么退化”。所以还要对 session trace（agent 调用工具的精确序列）做 `pytest` 风格的快速检查：遇到含糊的 prompt 时它有没有问澄清问题？结束之前它有没有真的调用测试运行器？

没有 Layer 4，迭代 harness 就是猜；有了它，才能系统地给每次改动打分，证明循环在变好。

## 结尾

作者把这篇的结论再说了一遍：把 agent 怎么通过上下文和 skills 学习、怎么用确定性测试设护栏、怎么审查它的工作、怎么随时间给 harness 打分合在一起，就不再追求“完美的单个 prompt”，而是开始做 loop engineering。文末向读者提问：你的团队现在在生产中用 agent 吗？这四层里哪一层最难做好？

## 我的判断 / 适用条件

- **可以直接带走的：** 四层其实对应四个很具体的问题，可以拿来自查自己的 agent 流程缺哪一层。尤其是两条：**写代码的和审代码的不是同一个上下文**，**agent 犯的错要落成 skill 加回归测试，不只改 prompt**。这两条和站上 [Addy 关于批判性思维的笔记](https://elricym.github.io/notes/notes/2026-11-03-addy-critical-thinking.html)讲的验证习惯是同一个方向。
- **没有覆盖的：** 文章没有说这套四层结构在真实团队里的成本、速度或成功率，没有对比数据。哪一层该投入多少，要自己判断。
- **产品色彩：** Layer 1 和 Layer 3 的具体例子都落在 Google 的 Gemini 和自家插件上。思路换成别的模型和 skill 体系同样成立，但文中的具体工具链是 Google 的。

## 链接

- 原文：<https://x.com/GoogleCloudTech/status/2129999268446400616>
