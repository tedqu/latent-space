---
title: "改了 Agent 的第三条消息，第十轮还能回放原对话吗？"
summary: "LangGraph 的会话存储用一个指针标记每个检查点读到哪里。追加消息和改写旧消息由此有了不同的恢复规则，也给存储迁移留下了一道验收题。"
question: "Q09"
published: "2026-12-15"
source:
  title: "langgraph-checkpoint 4.4.0"
  author: "LangGraph 维护团队"
  publisher: "LangGraph"
  date: "2026-12-14"
  type: "版本发布"
  url: "https://github.com/langchain-ai/langgraph/releases/tag/checkpoint%3D%3D4.4.0"
  locator: "checkpoint 4.4.0 变更清单中的 transcript storage 与 TranscriptChannel，以及该标签对应提交的 transcript.py 第 29–87 行。"
  openCopy:
    label: "版本对应的 TranscriptChannel 源码"
    url: "https://github.com/langchain-ai/langgraph/blob/c129de8fb64a6020ee5b52fd30d308a433089e1e/libs/langgraph/langgraph/channels/transcript.py#L29-L87"
---

假设客服助手已经聊了十轮，运营人员发现第三条消息里的商品信息错了，想用正确内容重跑后续对话。如果这次更正同时改写了原来的十轮记录，事后就很难查清助手当时依据什么作答。

LangGraph 的 checkpoint 4.4.0 发布记录列出了会话记录存储接口。对应版本的 `TranscriptChannel` 在检查点里保存记录编号和可读到的最后一条消息的位置。往末尾追加时，原来的检查点仍只看得到当时的消息。修改已保存的旧消息时，新记录复用变更前的前缀，之后的内容写入分支。这样，旧检查点和修改后的检查点各有自己的回放路径。[版本说明](https://github.com/langchain-ai/langgraph/releases/tag/checkpoint%3D%3D4.4.0) · [该版本的分支规则](https://github.com/langchain-ai/langgraph/blob/c129de8fb64a6020ee5b52fd30d308a433089e1e/libs/langgraph/langgraph/channels/transcript.py#L29-L70)

这套通道在该版本仍标为 Beta，需要存储后端实现 `get_transcript`。按普通消息列表保存的旧会话会沿用原来的方式。评估迁移成本时，最好把新建会话和已在服务中的长会话分别估算。[后端要求与旧会话行为](https://github.com/langchain-ai/langgraph/blob/c129de8fb64a6020ee5b52fd30d308a433089e1e/libs/langgraph/langgraph/channels/transcript.py#L29-L79)

## 阅读批注 · 用两次回放验收一次更正

可以用十条虚构消息做验收，每条都带一个容易辨认的值。先保存第十条之后的检查点，再从第三条改起。分别从原检查点和新分支读回第三条，检查两个值，以及后续消息的顺序。随后用上线前保留的旧格式样本再做一次恢复，记录后端读取耗时和实际写入量。

处理同一宗投诉时，客服需要回看当时的原话，重新运行的助手则需要读到更正后的信息。验收结果也能帮助团队决定，是先让新会话采用这种存储，还是为存量会话单独安排迁移。
