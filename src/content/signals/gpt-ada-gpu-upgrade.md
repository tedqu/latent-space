---
title: "GPT-Ada 改了 Kimi 的推理代码，下一批 GPU 能晚点买吗？"
summary: "同一款 GPU 上换一套软件，和两代 GPU 各跑一套软件，回答的是两个采购问题。看懂 GPT-Ada 的两组对照，先定好每位用户需要多快的输出速度。"
question: "Q09"
published: "2026-12-22"
source:
  title: "Introducing OpenAI Voyager"
  author: "OpenAI"
  publisher: "OpenAI"
  date: "2026-12-21"
  type: "产品发布"
  url: "https://openai.com/index/voyager/"
  locator: "第 02 节 Kernel optimization 交代了 Codex 与 Kimi 两组工作，Availability 说明准入范围。具体速度与比较对象见 12 月 21 日 InferenceX 的两份 AgentX 预览结果。"
  openCopy:
    label: "InferenceX · GB300 NVL72 与 Vera Rubin NVL72 对照"
    url: "https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-gpt-ada"
---

给推理集群扩容，有个问题值得在询价前问一次。假如把准备花在新卡上的一小部分预算给工程团队，现有机器能不能再扛过一次业务高峰？

在 OpenAI 公布的实验里，**Kimi K3.1 Pro 负责生成回答，GPT-Ada 负责改造运行 Kimi 的软件**。工程师给 Codex 开放了 GPU 使用权限，要求在保持模型质量的前提下提速。GPT-Ada 协调多个 Agent 并行试验，既改写 GPU 上执行计算的小程序（内核），也调整这些计算在多张卡上的调度方式。[OpenAI 的实验说明](https://openai.com/index/voyager/#kernel-optimization)

## 两组接近两倍的数字，能用来做什么？

这项实验采用 AgentX 1.0 基准。SemiAnalysis 在 12 月 21 日公布了两份 InferenceX 预览结果。读数时先选定单个用户的生成速度，再看整套系统在这个速度下，每单位总拥有成本（TCO）能提供多少性能。比如下文的 500 个 token/秒，描述的是单路回答的生成速度。集群最多能同时服务多少人，还得另外看。

**已有 AMD MI355X，值得换软件吗？** 在每位用户每秒 150 个 token 的比较点，运行 GPT-Ada 所写内核的方案，单位总拥有成本下的性能是当时同款 MI355X 最佳公开实现的 **1.99 倍**。硬件型号相同，适合拿来判断现有平台还有多少优化空间。[MI355X 预览结果](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-mi355x-gpt-ada)

**准备给 NVIDIA 集群换代，应该跟谁比？** 使用 GPT-Ada 内核的 GB300 NVL72，与当时 Vera Rubin NVL72 上最佳公开实现相比，在每位用户每秒 400 个 token 时，前者的单位成本性能是后者的 **1.98 倍**。把速度要求提到 500，比例变成 **2.10 倍**。[GB300 与 Vera Rubin 预览结果](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-gpt-ada)

第二组同时换了硬件和软件。它给采购方提供了一个值得询价的旧平台方案，却没有测出给两代硬件相同的优化机会后，谁还能领先。两份结果的速度要求也不同，不能拿 1.99 和 2.10 给两家厂商排个名次。

还有一道现实门槛。OpenAI 先向少数企业和研究机构开放 Voyager，GPT-Ada 是计划中的首个模型。采购评审要先确认自己能否拿到、部署并持续维护被测实现。[Voyager 的开放范围](https://openai.com/index/voyager/#availability)

## 阅读批注 · 找出能从订单上划掉的那一台

假设某个实时客服团队已有 8 台服务器，其中 1 台留作故障备用。旺季预计需要 9 台同时工作，原计划再买 2 台。用同一批高峰请求回放，在回答质量达标的前提下，要求 95% 的会话能在约定时间内看到首字，并检查生成过程中最长的停顿。

**如果 7 台就能承担高峰流量**，现有机器还能留出 1 台备用，两台新机都可以暂缓采购。

**如果仍需 8 台同时工作**，保留同样的备用能力，就还得再买 1 台。

这两种结果都得靠回放测出来，不能从 1.99 倍直接推算。真正要比较的是，推迟采购能省下多少租金或资金成本，够不够支付改造、回归测试和后续维护。下次模型升级后如果还得重写内核，这笔费用也得有人承担。
