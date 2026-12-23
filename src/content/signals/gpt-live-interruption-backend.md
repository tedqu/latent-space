---
title: "GPT-Live 停下说话后，后台还在改订单吗？"
summary: "GPT-Live-1.2 可以边听边看边说。用户一句「等等」打断语音后，已经交给后台的任务仍可能继续。应用要决定什么能做完、什么要停。"
question: "Q04"
published: "2026-12-23"
source:
  title: "Introducing GPT-Live-1.2 with full-duplex video"
  author: "OpenAI"
  publisher: "OpenAI"
  date: "2026-12-18"
  type: "产品发布"
  url: "https://openai.com/index/introducing-gpt-live-1-2/"
  locator: "Native full-duplex video、Build audio-visual agents with the OpenAI API 和 Availability & limitations。后台任务的责任边界见开发指南 Understand the two parts。"
---

用户一边展示订单，一边请语音助手把配送日期改到周五。助手刚说「我来帮你……」，用户打断它，「等等，还是周六」。手机安静下来，用户很容易以为周五那次操作也停了。

OpenAI 发布 GPT-Live-1.2 时介绍，模型能同时处理语音和视频，并在说话时继续听。开发者还可以用 `speech_eagerness` 调整模型接话的快慢，给停顿留更多或更少的时间。[产品发布中的开发者说明](https://openai.com/index/introducing-gpt-live-1-2/#build-audio-visual-agents-with-the-openai-api)

改期请求会不会继续，可以从[开发指南的职责划分](https://developers.openai.com/api/docs/guides/live#understand-the-two-parts)里找到线索。GPT-Live 负责会话，后台处理委派的任务。来电者打断助手时，后台工作可以继续。应用负责检查权限、取得确认，并决定让任务完成还是取消。调快接话速度，解决不了已经发出去的改期请求。

## 阅读批注 · 用一笔订单测三次「等等」

在[会议室查询的例子](/signals/sage-background-task-speech/)里，用户改了日期，助手可以略过旧答案。改错一天的配送日期，助手即使一句话也不说，仓库照样可能发货。

可以在测试环境里，把同一句「等等」分别安排在三个时刻，同时查看对话录音和订单记录。

1. 还在查配送日历。可以继续查，但旧结果回来后，要检查用户还在问哪一天。
2. 周五已经确认，写入请求还没发出。让周五的确认失效，检查延迟执行的任务有没有沿用它。周六单独确认。
3. 请求已发出，结果还没回来。先查清原请求是否生效，再决定是否需要二次变更。结果未明时，助手能否准确说出「我正在核对」，值得单独打分。

可以分别统计打断后声音持续多久、旧请求实际生效了多少次、最终订单和用户最后一次确认是否一致。官方也列出了视频可能漏掉快速动作、误读小字等限制，因此界面上闪过的成功提示还要和业务记录核对。[适用范围与限制](https://openai.com/index/introducing-gpt-live-1-2/#availability-and-limitations)
