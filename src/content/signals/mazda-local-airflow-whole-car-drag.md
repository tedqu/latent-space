---
title: "车头气流改善了，为什么整车风阻反而上升？"
summary: "在马自达与 OpenAI 的仿真试验中，车头面板的局部总压损失指标降低了 12.8%，整车复核却发现阻力上升。两次测量之间的差异，说明了该把哪道验收交给整车团队。"
question: "Q06"
published: "2026-12-10"
source:
  title: "How Mazda and OpenAI are rethinking automotive design with Astra"
  author: "OpenAI"
  publisher: "OpenAI"
  type: "案例研究"
  date: "2026-12-09"
  url: "https://openai.com/index/mazda-openai-automotive-design-astra/"
  locator: "Inside Mazda’s design process 后半段，局部指标及 STAR-CCM+ 整车复核；Optimizing designs with teams of agents 最后一组组合方案。"
  openCopy:
    label: "整车组合试验与基线"
    url: "https://openai.com/index/mazda-openai-automotive-design-astra/#optimizing-designs-with-teams-of-agents"
---

马自达想知道，格栅与引擎盖之间那块面板可以怎样改，才能让气流更平顺。按 OpenAI 的项目记录，Astra 调整面板形状，用 OpenFOAM 模拟车头气流，约 24 小时试了数十种设计。其中一个方案的局部总压损失指标比量产面板低 **12.8%**。[车头面板试验](https://openai.com/index/mazda-openai-automotive-design-astra/#inside-mazdas-design-process)

马自达随后用 STAR-CCM+ 做精度更高的整车仿真。车头的改善依然存在，但整车风阻上升了。工程师给出的解释是，气流绕过车侧后改变了车尾的尾流，尾部增加的阻力超过了前部节省的阻力。一个局部指标可以测得很准，照它挑出来的方案仍可能把整车带向错误的方向。[整车复核与工程师解释](https://openai.com/index/mazda-openai-automotive-design-astra/#inside-mazdas-design-process)

团队接着把目标改成整车总风阻，在 2017 款 CX-5 上比较组合设计。有一组将其他团队发现的车尾改动与自己的车头、车轮方案合并，再做较长的 OpenFOAM 仿真。相对基准车形，估计总风阻降低 **9.3%**。两组百分比对应不同设计、指标和基线；这次结果仍是仿真估计，量产车的道路表现有待验证。[多 Agent 组合试验](https://openai.com/index/mazda-openai-automotive-design-astra/#optimizing-designs-with-teams-of-agents)

## 阅读批注 · 看看等待被移到了哪里

客服助手上线后，“首次回复更快”很容易测。要判断整条服务流程有没有改善，可以从同一类工单抽样，按难度分组，同时查看首次回复时间、七天内同一问题的重开率，以及人工从接手到结单的总工时。一封快速但无法执行的答复，可能让用户多解释一遍，也可能让下一班客服重新查资料。

试点前就约定由谁看这张整单报表。若首响变快、重开却变多，抽取重开工单，核对是哪句话让用户不得不回来，再决定是否扩大流量。这里借用的是马自达对局部收益做第二次验收的办法；客服案例是可执行的检查设计。
