---
title: "Infire 在测试里跑得更快，Cloudflare 为什么没打算用它上新模型？"
summary: "Cloudflare 把自研推理引擎作为参考实现开源。决定是否继续投入时，除了每张卡多处理多少请求，还得算下一次换模型要占用团队多久。"
question: "Q09"
published: "2026-12-24"
source:
  title: "Open-sourcing Infire: Lessons from building an inference engine in Rust"
  author: "Sven Sauleau"
  publisher: "Cloudflare Blog"
  date: "2026-12-11"
  type: "技术文章"
  url: "https://blog.cloudflare.com/open-sourcing-infire/"
  locator: "Tuning for newer models and GPUs 给出硬件与比较条件，Lessons learned and what’s next 解释维护取舍，Open-sourcing Infire 交代项目定位。"
---

Cloudflare 的团队让自研引擎 Infire 跑通了 Llama 4 Scout。这是他们第一次在 Infire 上把一个模型拆到多张 GPU 运行。不过，Workers AI 在线上为这款模型选了另一套引擎。

Infire 有过生产经历，早先就承载过 Llama 3.1 8B。在另一次针对 Kimi K2.7 Code 的内部测试中，团队使用每台配备 8 张 H200 的机器，在接近生产配置的隔离环境里比较两套引擎。较高并发下，相比 SGLang 0.5.18，Infire 处理输入的吞吐量最高提升约 **44%**，生成输出的吞吐量最高提升约 **14%**。两个阶段各取峰值，不能相加算成用户少等的时间。[原文中的适配记录和吞吐曲线](https://blog.cloudflare.com/open-sourcing-infire/)

## 下一款模型在文章写完前就来了

作者 Sven Sauleau 写到，文章还在撰写时，Kimi K3.1 Pro 已经发布了权重。和团队先前适配过的 K2.5 相比，新模型连注意力架构和数据类型都变了。即便 Agent 能写出适配代码，审查、测试、部署和监控仍然占用工程师的时间。

团队在文末给出的决定是，**当时没有用 Infire 部署新模型的计划**，将它开源供研究参考。他们还留了一个重新考虑的条件。等模型架构和服务方式稳定下来，性能瓶颈可能会再变。[原文末两节的工程取舍](https://blog.cloudflare.com/open-sourcing-infire/)

## 阅读批注 · 把第二次换模型也算进选型

假设两套引擎都能满足回答质量和尾延迟要求。先回放一批完整的 Agent 任务，按每千个成功任务计量 GPU 时长。再让两套方案各接入同一款新模型，补齐工具调用、流式输出和故障回退。记两种时间，一种是工程师实际投入的工时，另一种是从拿到权重到可以放量的日历天数。

如果自研方案确实省机器费，用它多花的适配人力成本除以每天节省的机器费用，就能估出这次适配要运行多久才回本。更容易漏算的是，**可用的回本时间从上线那天才开始**。如果验收刚结束，产品又要换代，单看吞吐曲线就很难判断这笔投入值不值。
