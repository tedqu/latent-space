---
title: "从 10 个 Agent 扩到 100 个，什么时候值得？"
summary: "Anthropic 的 14 项测试里，团队扩容能省多少时间、额外消耗多少输出 token，都随验收目标而变。一份初稿和一份接近交付的成果，算出来是两笔账。"
question: "Q06"
published: "2026-12-16"
source:
  title: "Evidence from scaling agents at Anthropic"
  author: "The Anthropic Institute"
  publisher: "Anthropic"
  date: "2026-12-15"
  type: "研究团队发布"
  url: "https://www.anthropic.com/institute/scaling-agents"
  locator: "第 4 节图 11 及图前两段，分别看达到同一分数所需的时间与输出 token。图 10 使用另一参照分数。"
---

团队想在午饭前看到几个可行方向，或者必须在下班前拿到接近验收标准的结果。这两种任务，值得投入的并行资源可能相差很大。

Anthropic 在 14 项内部测试中使用 Claude Fable 5.2，分别让 10、30、100 个 Agent 运行 180、60、18 小时。按数量乘以运行时长，每组都用了 1,800 个 Agent 小时。研究者以 **100 个 Agent 跑满 18 小时的最终得分** 为参照，回看各组多久能走到同一分数。[研究设置与图 11](https://www.anthropic.com/institute/scaling-agents#how-agent-teams-scale-in-controlled-settings-of-ai-rd-and-science)

在这组测试的平均结果中，达到参照分数的 **50%** 时，100 个 Agent 用了 10 个 Agent 约四分之一的时间，输出 token 却用了约 2.5 倍。把目标提高到 **95%** 后，大组只用约十分之一的时间，输出 token 约为小组的 1.14 倍。这里的 95% 是相对于参照组的得分比例。真实项目的交付标准还需要团队自己定。[图 11 的时间与输出量对照](https://www.anthropic.com/institute/scaling-agents#how-agent-teams-scale-in-controlled-settings-of-ai-rd-and-science)

作者推测，刚接手任务时，读需求、分工、搭好基础都要花时间。铺垫完成后，更多工作才有机会并行。

## 阅读批注 · 先约定什么时候可以停

输出 token 只覆盖部分开销。评估一次检索改版，还要把工具调用、跑实验和人工评审算进去。第一道验收可以是稳定复现一次漏召回，第二道是让修复方案通过目标用例和既有回归测试，并由负责人签收。把相同的问题交给规模不同的团队，分别记下两个时刻、累计费用和评审人实际花的时间。

如果大组上午就交出五套改法，负责人到傍晚才比较完，排期里真正省下的是从任务开始到签收之间的差额。下一轮可以让各组只提交一套附回归结果的方案，再看扩容节省的时间有多少能留到交付。
