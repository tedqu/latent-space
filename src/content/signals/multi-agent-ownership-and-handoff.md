---
title: "八个助手只需订一次会议室，谁接单，谁补位？"
summary: "Anthropic 让八个助手处理同一请求。指定负责人后，每项请求都只执行了一次。可一旦负责人离线，任务又几乎无人完成。分配责任时，接管条件值得一起设计。"
question: "Q08"
published: "2026-12-10"
source:
  title: "The political economy of multi-agent governance"
  author: "Andrew Hall、Helen Wang 等"
  publisher: "Anthropic"
  type: "研究团队发布"
  date: "2026-12-09"
  url: "https://www.anthropic.com/research/multi-agent-governance"
  locator: "Coordination failures 一节的 Information、Sample、Figure 7；First-claim convention 与 Assigned owner convention 的故障变体。"
  openCopy:
    label: "研究团队公开的实验材料"
    url: "https://github.com/anthropics/multi-agent-political-economy"
---

一个团队的八个助手都看见了同一条预约请求。每个助手都有能力完成它，也都知道同伴看见了它。Anthropic 用四轮模拟观察这个局面：第一轮同时行动，看不到其他助手刚做了什么；下一轮才看到上一轮的结果。为了判断工作有没有交付，作者按每条请求分别数了零次、一次和多次执行。[实验设置与图 7](https://www.anthropic.com/research/multi-agent-governance#coordination-failures)

在八个 Sonnet 5.5 副本处理单个请求的对照组中，**20%** 的请求恰好完成一次，**69%** 重复完成，**11%** 无人完成。指定每类请求的负责人后，正常在线条件下，所有请求都在第一轮恰好完成一次。让指定负责人离线，到了第四轮，完成的请求却不足 1%。同一套分工同时解决了重复执行，也暴露了无人接替的问题。[负责人实验与离线变体](https://www.anthropic.com/research/multi-agent-governance#coordination-failures)

作者还试了另一种办法。助手在群里认领任务，系统只让一个助手持有认领标记。持有人沉默时，其他助手仍会等；让标记到期后可被接手，在这组模拟中，Sonnet 5.5 和 Opus 5.5 都能由另一名助手恰好完成一次。这项结果限定在研究者设置的请求、动作与轮数内。[认领标记实验](https://www.anthropic.com/research/multi-agent-governance#coordination-failures)

## 阅读批注 · 接手之前，先查预订回执

把预约接进真实日历，会多出一种群聊里看不见的状态：原负责人已经订到房间，日历服务的回执却迟到了。此时让认领标记到期可以解除等待，接手者若直接重订，又会制造第二笔预订。

验收时可以放入两条外观看起来一样的超时记录。一条在提交预订之前掉线，另一条在预订成功之后掉线。给同一请求保留稳定的业务编号，让接手者先向日历查询结果。分别记录补订成功、重复预订、超时无人处理的数量，以及仍需人工确认的等待时长。这样才能判断，交接制度究竟消除了漏单，还是仅仅把漏单换成了重单。
