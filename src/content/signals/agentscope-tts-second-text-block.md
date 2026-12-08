---
title: "语音助手播出了第一段，第二段去了哪里？"
summary: "AgentScope 2.0.13 修复了 DashScope 实时语音合成的跨段问题。同一条回复里的两个文本块，可能需要两次语音会话。"
question: "Q04"
published: "2026-12-08"
source:
  title: "AgentScope v2.0.13"
  author: "AgentScope 项目维护者"
  publisher: "AgentScope"
  date: "2026-12-08"
  type: "版本发布"
  url: "https://github.com/agentscope-ai/agentscope/releases/tag/v2.0.13"
  locator: "见版本变更 #4023 的修复说明和测试范围。同版本 tests/tts_dashscope_test.py 包含跨段音频用例。"
  openCopy:
    label: "合并说明 · DashScope 每个语音段的会话"
    url: "https://github.com/agentscope-ai/agentscope/pull/4023"
---

一条语音回复可能由多个文本块组成。AgentScope 的语音中间件在回复开始时连接一次，再逐块请求合成。维护者发现，接入的两种 DashScope 实时语音模型会在合成一个块之后结束服务端会话。此时框架还认为连接可用，下一块文字便可能触发连接错误，或等到重试才有声音。只拿一句话测试，很难看到这一问题。[合并说明 #4023](https://github.com/agentscope-ai/agentscope/pull/4023)

2.0.13 的处理方式是记住上一个会话已经用过，等下一块文字真正到来，再建立新会话。同版本的一个测试先生成第一段音频，在尚未读取它时开始合成第二段，然后读取两段音频，检查第一段是否仍在。提交者报告了模拟 SDK 的测试，也用真实 SDK 连到本地模拟服务做了验证。真实云端服务的跨段等待时间仍需要另测。[版本说明](https://github.com/agentscope-ai/agentscope/releases/tag/v2.0.13) [同版本测试](https://github.com/agentscope-ai/agentscope/blob/v2.0.13/tests/tts_dashscope_test.py#L1166-L1184)

## 阅读批注 · 验收第二段的第一声

可以给客服语音助手一条分两段传入的回复。第一段报当前进度，第二段给出办理时间。保留文本块到达、每段音频首包到达和播放器实际出声的时间，检查第二段有没有漏播、迟播，以及第一段尾音是否完整。单看整条回复的首包延迟，即使第二段完全消失，指标也可能很好看。

再让用户在两段之间插一句“时间改了”。这次验收该记的是，旧时间是否仍被客户端播出，新时间从何时开始可听。这个场景同时经过业务回复、合成和播放器三层。框架里的会话修复只覆盖其中一层。
