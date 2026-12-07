---
title: "Agent 重启两次，第二次还该自动继续吗？"
summary: "DeepSeek Harness 的实验性插件把进程稳定时间写进续跑策略。一次重启和连续崩溃，可以有不同的处理方式。"
question: Q03
published: "2026-12-07"
source:
  title: "DeepSeek Harness v0.2.3-alpha.4"
  author: "DeepSeek-AI 项目维护者"
  publisher: "DeepSeek"
  date: "2026-12-05"
  type: "版本发布"
  url: "https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.4"
  locator: "发布说明「新增功能」第二项。插件中文说明第 37–53 行列出稳定时间、默认策略和会话范围。"
  openCopy:
    label: "同版本插件说明 · 配置与会话范围"
    url: "https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.3-alpha.4/packages/experimental/session-auto-resume/README.zh.md#L37-L53"
---

同一份没写完的报告，在例行维护后可以接着生成。如果每次恢复它，进程都立刻退出，自动重试就可能把一次故障拖成一串故障。DeepSeek Harness 在 0.2.3-alpha.4 加入了一个默认关闭的实验性插件，把这两种情况分开处理。[官方版本说明](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.4)

启用插件后，系统会标记正在执行回合的普通会话。默认配置下，如果上次进程已经稳定，符合条件的中断会话会自动继续。如果上次进程很快就退出，重启后会先显示恢复卡片，等人选择。这里的“稳定”有明确含义：从启动或最近一次开始恢复算起，经过 60 秒。超过这段时间后发生的崩溃，也会被当作稳定运行后的中断。[配置表](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.3-alpha.4/packages/experimental/session-auto-resume/README.zh.md#L37-L53) [同版本的已知限制](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.3-alpha.4/packages/experimental/session-auto-resume/README.zh.md#L116-L125)

同版本有一条值得读的测试：用户已经选择继续，但存储层写不下“恢复已开始”的标记。测试要求系统报告失败、保留会话标记，而且不向 Agent 发送继续消息。这条断言说明了写入和行动的先后顺序。这里引用的是项目测试代码。[状态写入失败用例](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.3-alpha.4/packages/experimental/session-auto-resume/tests/service.host.spec.ts#L262-L299)

## 阅读批注 · 给第二次重启单独做一次验收

假设一批经营日报中有一份会让渲染器退出。可以安排两次重启，第一次让系统恢复一份中断的报告，第二次在恢复开始后数秒再次结束进程。观察值班人员能否看出哪份报告刚才触发了恢复，能否只选另一份继续，以及已完成的报告有无收到新的生成请求。

这个测试还揭示了一个产品取舍。如果通常要两分钟才会触发故障，默认的一分钟稳定窗口就可能把同一个问题连续放行。调整窗口前，可以先量出故障多发生在恢复后的第几秒，再决定哪些任务值得让人等、哪些可以自动继续。
