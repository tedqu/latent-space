---
title: "聊天记录搬进 DeepSeek Harness 后，哪些工作能接着做？"
summary: "DeepSeek Harness 的候选版支持导入官网对话。当前分支、附件内容和会话模式，决定了用户能否在新工作区继续原来的任务。"
question: "Q09"
published: "2026-12-14"
source:
  title: "DeepSeek Harness v0.3.0-rc.1"
  author: "DeepSeek Harness 项目组"
  publisher: "DeepSeek"
  date: "2026-12-12"
  type: "版本发布"
  url: "https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1"
  locator: "v0.3.0-rc.1 的「新增功能」及同一标签下导入指南的「继续导入的对话」「聊天模式」「导入范围」。"
  openCopy:
    label: "该版本的会话导入指南"
    url: "https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/user/guide/deepseek-chat-import.zh.md"
---

把一段分析报价的聊天搬到新工具，标题、提问和答案都在。下一句问“把运费改成 30 元再算一遍”，新工具手上还有原来的报价表吗？

DeepSeek Harness 在 0.3.0 首个候选版的说明中列出了官网会话导入。按该版本指南，用户可从已登录账号或导出的 ZIP 导入。编辑过提问或重新生成过回答的会话，只带走当前可见的分支。导出包里的图片可以带走，其他上传文件只留下名称和大小。导入是一次性操作，官网后续的新对话不会自动同步。再导入同一批记录会产生重复会话。[候选版说明](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1) · [同版本指南「导入范围」](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/user/guide/deepseek-chat-import.zh.md#导入范围)

还有一个选择要在续聊前做。聊天模式可以接着问答，工作区的文件操作和命令执行则需要标准模式。同一会话发出第一条新消息后，模式就固定了。[指南「继续导入的对话」](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/user/guide/deepseek-chat-import.zh.md#继续导入的对话)

## 阅读批注 · 用一个追问验收迁移

可以准备一张虚构报价表，在同一会话里分别按两种运费方案算总价，保留两个分支。迁移后让新助手改一个只在表里出现过的单元格，再解释它沿用的是哪套方案。记录助手能否辨认当前方案、发现原表缺失时会不会索取，以及用户补齐材料花了多久。这样能估出换工具真正增加的返工量，也能发现助手凭旧答案猜出新总价的情况。
