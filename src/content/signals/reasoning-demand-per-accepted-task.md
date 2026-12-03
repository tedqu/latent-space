---
title: "推理模型用量涨到 3.5 倍，团队该给哪类任务加预算？"
summary: "OpenAI 观察到，活跃企业用户发给大型推理模型的请求增长较快。对采购方，更值得记录的是同一项工作发起了多少次请求，以及最终有多少交付通过了验收。"
question: "Q06"
published: "2026-12-03"
source:
  title: "The demand for frontier intelligence"
  author: "Elliott Mokski、Suproteem Sarkar"
  publisher: "OpenAI Economic Research"
  date: "2026-12-02"
  type: "研究报告"
  url: "https://openai.com/index/the-demand-for-frontier-intelligence/"
  locator: "报告的 Business users are making more requests 一节、GDPval 与部门用量的比较，以及脚注 1、2 对模型类别和用户范围的定义。"
---

OpenAI Economic Research 跟踪了 ChatGPT Business 和 Enterprise 用户。4 月 20 日至 11 月 22 日，**每名周活跃企业用户**发给大型推理模型的周请求量达到起点的 **3.5 倍**，同一口径下，发给所有模型的周请求量达到起点的 **1.4 倍**。研究中的「前沿模型」按大型推理模型归类。这给企业提供了一个采用趋势的参照，但从请求日志里看不出一份合同究竟审了几遍才过关。[OpenAI 原报告，用量变化与脚注 1、2](https://openai.com/index/the-demand-for-frontier-intelligence/)

## 哪些部门用得更多，和哪些任务做得更好有关吗？

研究者把 GDPval 的工作任务按部门归类，比较 GPT-5.6 相对 GPT-5.5 的成绩变化，再看各部门发给大型推理模型的请求占比增长了多少。19 个部门之间，这两种变化的相关系数为 **0.34**。这里的观察单位是部门，不能从这个数推算某个员工多用一次推理模型能省多少时间。[原报告，GDPval 与部门使用量分析](https://openai.com/index/the-demand-for-frontier-intelligence/)

## 阅读批注 · 给每份交付留一个编号

以合同审核为例。一个团队新增了逐条比对补充协议的任务，请求量因此增加。另一个团队仍然审核原来那些合同，却常常因为漏查附件而重问。两个团队的用量曲线都往上走，前者值得检查新增审查是否抓住了重要差异，后者值得先算返工花了多少。

可以拿一批已经人工验收的合同，按是否含补充协议分组，让两种候选模型处理相同材料。预先写清必须找出的条款差异，由不了解模型分组的审阅人按同一标准验收。把同一份合同的所有请求归到一个任务编号下，记录首次通过率、漏掉的关键条款，以及补问和人工复核耗时。

预算评审最后看**每份合格交付的成本**：这一组任务用掉的模型费用，加上按同一工时单价折算的复核与返工成本，再除以通过验收的交付数。若复杂合同有明显收益，标准合同却几乎没有差别，就有理由只给前一类任务增加预算。
