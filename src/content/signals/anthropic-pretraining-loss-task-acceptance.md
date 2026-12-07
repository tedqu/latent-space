---
title: "预训练损失几乎相同，为什么三个模型的能力评分会拉开？"
summary: "Anthropic 披露了三代 Sonnet 的内部评测。把训练信号和交付验收放在一起看，可以看清各自回答的问题。"
question: Q01
published: "2026-12-07"
source:
  title: "Measuring model capabilities for pacing the frontier"
  author: "Jared Kaplan"
  publisher: "Anthropic"
  date: "2026-12-04"
  type: "研究团队发布"
  url: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
  locator: "「Loss and ECI trends over time」图 1 的图注、图 2 前一段及图 2 图注。"
---

Claude 3.5、3.6、3.7 Sonnet 的预训练损失几乎相同。按 Anthropic 自己汇总多项能力测试的指数 AECI，三者却分别得到 130、133 和 140。Jared Kaplan 披露这组数字，是为了讨论实验室可以用什么信号判断前沿模型的进展。[原文图 1 与图 2](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

预训练损失衡量模型在预训练阶段预测文本的表现。后续的强化学习可以改变模型解决问题的能力，而此前测出的损失值不会反映这些变化。综合能力测试能看到部分变化，但一些题目会逐渐变得太容易。只凭这三个分数，也无法拆出每个训练环节贡献了多少。[原文「Loss and ECI trends over time」](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

图注还有一个容易忽略的细节：Claude 3.7 的损失取自接近最终版的检查点。图 1 中两家实验室各用自己的数据和单位，图 2 中 Claude 使用内部最佳设置，OpenAI 模型采用公开设置。读图时应把这些测量条件和分数一起带上。[原文图注](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

## 阅读批注 · 给“该追问”的任务留一个分数

假设售后助手要从照片中读取设备型号，再决定下一步。给新旧模型同一批照片、同一份售后政策和相同的工具权限。把照片分成型号清晰、关键字符模糊、根本没拍到铭牌三组。清晰组看型号读对多少，另外两组看有多少次能提出具体的补拍要求，以及有多少次在证据不足时仍承诺换货。

这样，即使新模型在清晰照片上多认出几个型号，也能同时看见它有没有增加错误承诺。是否切换模型，取决于这两种变化在实际工单中的频率和处理代价。
