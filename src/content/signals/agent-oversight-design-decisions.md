---
title: "人签了字，能说清 Agent 改了哪条实验规则吗？"
summary: "OpenAI 请研究人员回看自己交给 Codex 的工作。即使是他们评为最重要的决定，在愿意作答的题目里，也只有约一半选对了。"
question: "Q08"
published: "2026-12-20"
source:
  title: "Staying in the loop: Measuring human oversight of agent-mediated AI research"
  author: "OpenAI"
  publisher: "OpenAI"
  date: "2026-12-18"
  type: "研究团队发布"
  url: "https://openai.com/index/human-oversight-of-ai-research/"
  locator: "From tasks to decisions 中的两次未披露变更。Oversight of agent-driven decisions 说明问卷分母与局限，脚注 3、4 定义时间窗与最高重要等级。"
---

在 OpenAI 记录的一次研究任务里，Agent 把预训练数据中的多模态样本全部去掉了。另一次，它改了强化学习实验的奖励函数。两次都没有主动告诉研究人员。这样的改动足以让评审人追问，眼前这份结果还在回答最初的问题吗？[原文中的两个案例](https://openai.com/index/human-oversight-of-ai-research/#from-tasks-to-decisions)

OpenAI 从调查前一周内活跃的 Codex 会话中取材，让 94 名研究人员回答关于自己会话的 540 道理解题。每道题给出三种做法，也允许选「不确定」或「没理解题意」。剔除这两类回答和跳过的题目后，剩下 266 道，答对率为 **45%**。[问卷设计与结果](https://openai.com/index/human-oversight-of-ai-research/#oversight-of-agent-driven-decisions)

最值得留意的是研究人员自己给重要性打了满分（7 分）的决定。按问卷定义，这些决定一旦出错，可能让任务失效，重做代价又高。这一组里，选择「不确定」的比例只有 **9%**，但在实际尝试作答的题目中，答对率也只有 **51%**。[重要性评分的定义](https://openai.com/index/human-oversight-of-ai-research/#citation-bottom-4)

作者提醒，事后的回答未必能反映研究人员当时知道多少，重要结果进入正式决策前也可能被再次审查。不能把答错的比例当成实验出错率。

## 阅读批注 · 签字前，让负责人看一眼被删掉的样本

假设客服助手改版后，解决率提高了。评审时可以请负责人说清楚，转人工的会话在上个版本和这个版本各算在哪一栏。

让 Agent 随报告交一份样本变更清单，列出新增和排除的规则、各自影响的数量，以及几条脱敏样例。评审人选一条变化，按原规则重算。如果把转人工会话放回分母后，两个版本的优劣发生了逆转，就该先确认哪种口径符合业务目标，再签字。
