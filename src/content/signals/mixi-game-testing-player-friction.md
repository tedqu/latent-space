---
title: "AI 玩游戏时卡住了，能帮团队找到新手也过不去的地方吗？"
summary: "MIXI 让 Codex 在真机上测试手游。一次失败，可能是模型点不准，也可能是游戏没让玩家看懂下一步。怎样判断哪一种值得改产品？"
question: "Q01"
published: "2026-12-15"
source:
  title: "How teams across MIXI build software with Codex"
  author: "OpenAI，采访 MIXI 的 Tatsuma Murase"
  publisher: "OpenAI"
  date: "2026-12-14"
  type: "案例研究"
  url: "https://openai.com/business/customer-stories/mixi-codex/"
  locator: "Watching Codex play to see where players get stuck 一节，真机接入方式及 Murase 对玩家卡点的观察。"
---

一个新手卡在教程里，有时是没看懂要做什么，有时是知道该点哪儿却点不中。MIXI 的游戏测试团队让 Codex 通过 MCP 操作真实的 Android 和 iOS 设备。它根据屏幕内容玩游戏，起初连点击位置都不够准。团队后来让它能够执行预定操作，开始探索在多台设备上并行测试。[OpenAI 对 MIXI 的采访，见游戏测试一节](https://openai.com/business/customer-stories/mixi-codex/)

MIXI 的 Tatsuma Murase 观察到，AI 有时会停在不常玩游戏的人也容易卡住的地方。按固定步骤做回归测试时，这些位置容易被忽略。采访里没有给出逐关对照，也没有报告 AI 发现的卡点里究竟有多少会让真人受阻。这个案例提供了一种寻找可用性问题的办法，它的命中率还有待测量。

## 阅读批注 · 哪些卡点值得交给设计师

可以选一个新手关卡，让 AI 和首次接触游戏的人各自尝试，保留任务目标和录屏。先请观察员单独标出真人犹豫、误触或退出的位置，再与 AI 的记录对照。两组都停在同一屏时，再看他们是不是因为同一条提示而误解了操作。只有 AI 反复点偏时，可以先查屏幕坐标与点击动作。

设计评审可以同时看误报和遗漏。AI 报出的卡点有多少得到真人复现？真人遇到的卡点又有多少被 AI 漏掉？前者决定设计师要花多少时间排查误报，后者决定哪些环节还值得保留真人试玩。
