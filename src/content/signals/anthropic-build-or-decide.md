---
title: "Agent 接手了开发，谁决定下一步做什么？"
summary: "Anthropic 按任务类型拆开内部研发工作。构建和决策交给 AI 的程度差得很远。要不要再开一组并行实验，先看候选方案在哪一步排队。"
question: "Q08"
published: "2026-12-23"
source:
  title: "How AI is changing AI research"
  author: "Anthropic"
  publisher: "Anthropic"
  date: "2026-12-21"
  type: "研究报告"
  url: "https://www.anthropic.com/research/ai-changing-ai-research"
  locator: "Measuring automation from work traces 交代工作流与任务口径，Automation by R&D task type 列出 10 月的分项数据和训练环境案例。"
---

Anthropic 描述了一次内部实验。研究员搭好系统后，Claude 用三周时间生成了大量候选训练环境。经人工评审，团队最终选了约 2% 用于一次正式训练。剩下的方案为什么没被选中，文章没有给出逐项原因。用这 2% 推断生成质量或浪费比例，都缺了一步。[案例原文](https://www.anthropic.com/research/ai-changing-ai-research#automation-by-rd-task-type)

更有解释力的是团队怎样分工。按作者对 2026 年 10 月内部 AI 研发任务的估算，达到 AL4 或更高自动化程度的比例，分析类为 **78%**，构建类为 **74%**，决策类为 **14%**。在 AL4 这一级，人仍然给出方向并监督，AI 推动大部分工作完成。

这些数值按任务类型分别计算。作者通过内部沟通记录和文档重建工作过程，扩展分析中 AI 研发覆盖约 2,200 条工作流。部分私下讨论无法观测，分类结果还未经校准。把构建类的 74% 当成团队节省的工时，会把评审与决策成本一起漏掉。[研究方法与限制](https://www.anthropic.com/research/ai-changing-ai-research#measuring-automation-from-work-traces)

## 阅读批注 · 要不要再开一组并行实验？

假设团队准备让 Agent 每晚多试几套检索方案。先约定哪些离线结果足以淘汰一个方案、哪些退步需要业务负责人判断、谁能批准试流量。

可以固定评审人手与测试集，逐步增加每批候选数量。记录从第一份可用结果出现，到团队确认采用或放弃的时间，再把等待评审、补跑实验和处理例外分别列出来。

如果候选翻倍后，更多时间花在讨论同一种退步是否可以接受，下一轮最值得试的改动可能是提前写清验收条件。若等待主要来自补跑罕见场景，就先补测试集。两种情况都能让评审排队，解决办法却不同。
