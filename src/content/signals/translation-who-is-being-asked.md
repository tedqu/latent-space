---
title: "电话里说「帮我订个位」，翻译助手该做什么？"
summary: "德国电信测试通话翻译时，模型听懂了订座请求，却把自己当成了受托人。给语音助手做验收，可以用同一句话检查它有没有弄错说话对象。"
question: "Q03"
published: "2026-12-17"
source:
  title: "How Deutsche Telekom turns conversation into connection"
  author: "OpenAI"
  publisher: "OpenAI"
  date: "2026-12-16"
  type: "案例研究"
  url: "https://openai.com/business/customer-stories/deutsche-telekom-iaw/"
  locator: "Connected but not understood 末段介绍通话翻译。Faster testing with Codex 中的餐厅预订测试及其后两段交代了问题与反馈。"
---

假设你给国外的朋友打电话，说了一句「帮我订个靠窗的位子」。朋友还没开口，耳机里先传来一句「好的，请问几位？」如果这句话来自翻译助手，通话就多了一个自作主张的参与者。

德国电信在通话网络里接入实时翻译，用户无需另装应用。为了更快地测试对话，产品经理 Khaoula Ben Chabaane 用 Codex 搭了一个简化原型，让两台笔记本电脑模拟通话。[德国电信团队介绍产品与原型](https://openai.com/business/customer-stories/deutsche-telekom-iaw/#connected-but-not-understood)

在 OpenAI 记录的一次测试中，Ben Chabaane 提出预订餐厅的请求。模型本该把这句话译给通话另一端的人，却尝试自己办理预订。团队把问题反馈给了 OpenAI。案例没有说餐位真的订成了，也没有披露复现频率或修正后的错误率。[原文中的订座测试](https://openai.com/business/customer-stories/deutsche-telekom-iaw/#faster-testing-with-codex)

## 阅读批注 · 把同一段录音放进两种通话

可以让测试人员录一次「帮我订个位」，把同一段音频分别送进两个入口。先在双人通话中开启翻译，检查对方能否听到完整请求。再由用户明确切换到订座助手，检查助手能否追问时间和人数。两个入口都接模拟预订服务，留下每次调用记录。

第一轮验收最容易漏掉一种错误。即使工具调用为零，翻译助手只要抢先说出「我来安排」，对方就可能以为这件事已经有人接手。回放时要同时听两端的音轨，核对**请求最后传给了谁，谁又向用户作了承诺**。
