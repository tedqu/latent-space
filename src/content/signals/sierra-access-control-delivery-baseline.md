---
title: "Sierra 两天改完权限系统，怎样读懂这笔效率账？"
summary: "Sierra 的工程师交代了 80 项权限改造的实际范围，也说明了“至少一个季度”这个比较基准的来历。"
question: Q06
published: "2026-12-07"
source:
  title: "Sierra completes 3 months of work in 2 days with Codex"
  author: "OpenAI，采访 Sierra 工程师 Allen Chen"
  publisher: "OpenAI"
  date: "2026-12-04"
  type: "案例研究"
  url: "https://openai.com/business/customer-stories/sierra-internal-ai-codex/"
  locator: "「Shipping a major platform upgrade in two days」一节，从 Allen Chen 对原工期的估算读到 80 项权限及上线范围。"
---

OpenAI 的客户案例里有两个性质不同的时间。两天，是 Sierra 工程师 Allen Chen 报告的内部平台 Pinecone 权限改造用时。至少一个季度，是他对没有 Codex 时所需工期的估算。案例没有提供另一支团队做同一项目的计时，因此不能据此算出一个可复用的提速倍数。[原文权限改造一节](https://openai.com/business/customer-stories/sierra-internal-ai-codex/)

更值得看的是两天里交付了什么。按 Chen 的叙述，改造涉及 80 项权限，覆盖员工申请入口、管理员工具、代码修改、测试和公司内上线。他先审定计划，再由多个 Agent 并行提出代码变更，随后要求编排工具在开发环境中使用浏览器逐项验证，汇总成测试矩阵。读者能从案例知道谁定计划、在哪里验收，也能区分开发环境的测试记录和上线后的使用结果。[Sierra 工程师访谈](https://openai.com/business/customer-stories/sierra-internal-ai-codex/)

## 阅读批注 · 让验收表跟着权限一起上线

如果要在自己的团队评估类似改造，可以先选一个角色，沿着真实流程追一遍：员工申请、主管批准、资源可见，最后调岗或撤权。每一步都记录预期结果、实际结果和人工检查耗时。特别留意“已撤权的人刷新旧页面”这样的跨步骤场景，它能检验几处单独通过的修改拼在一起是否仍然正确。

核算工期时，可以把上线前的工程师投入、等待审批的时间，以及上线后一周的权限纠错工单放在同一张表里。下次做同类改造，就有了真实的比较基线，也能看出并行写代码省下的时间是否转移到了审核和支持。
