---
title: "Skydive 点得快了，人还来得及叫停吗？"
summary: "Skydive 可以边听边操作。接管鼠标、结束任务、阻止一条错误指令生效，是三件需要分开验证的事。"
question: "Q04"
published: "2026-12-22"
source:
  title: "Meet Skydive"
  author: "OpenAI"
  publisher: "OpenAI"
  date: "2026-12-14"
  type: "产品发布"
  url: "https://openai.com/index/meet-skydive/"
  locator: "12 月 14 日发布，18 日补充 Windows 版本信息。速度对照见 A new era of computing，输入机制见 How we built this。帮助中心另见 Take over or stop a task 与 Adjust the action speed。"
  openCopy:
    label: "使用说明 · 接管、停止与动作速度"
    url: "https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows"
---

「把这场直播的预告排到晚上八点……等一下，是明晚。」

假设你说到「等一下」时，桌面助手已经打开了排期页。你希望它把刚填好的标题和封面留着，又得赶在它确认之前改掉日期。能不能放心把排期交出去，取决于你**看出日期选错后，还剩多少时间阻止提交**。

## 一次点击和一整项任务

Skydive 是 ChatGPT 桌面端的电脑操作功能，可以根据语音或文字要求，在应用之间切换、点击和输入。过去，模型要反复请求截图才能看见操作结果。Skydive 持续接收桌面视频，动作执行时也能看到屏幕变化。语音以音频 token 流直接进入模型，用户还在补充要求时，它就可能开始第一步。[交互方式](https://openai.com/index/meet-skydive/#how-skydive-works) · [输入机制](https://openai.com/index/meet-skydive/#how-we-built-this)

OpenAI 用同一个 GPT‑6.1 Terra 模型做了两种计时。

**看到新信息，再据此点击。** 以原有 ChatGPT 电脑操作功能的 Fast 档为基准，OpenAI 报告 Skydive 的 Default 和 Fastest 两档响应速度分别是原来的 17 倍和 26 倍。

**做完一项桌面任务。** 在 OSWorld 2.1 上，OpenAI 报告任务准确率相近，单项用时从约 11 分钟缩短到约 2 分钟。网页加载和应用渲染依然要等。

[速度测试与基准](https://openai.com/index/meet-skydive/#a-new-era-of-computing) · [应用等待的限制](https://openai.com/index/meet-skydive/#limitations)

两种计时都没有回答开头的问题。助手填完标题快了，用户省下了时间。可一旦选错日期，留给用户看清错误、伸手干预的时间也可能跟着缩短。

## 接过鼠标后，任务还在吗？

OpenAI 的[发布说明](https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive)提到，用户输入优先，部分动作执行前会短暂停下供人检查。[帮助中心](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)补充了一个操作细节。移动鼠标或打字可能让助手暂停，部分动作仍会继续。手停下来后，助手还可能重新接管指针。要结束当前任务，可以点 **Stop**。

还有一个容易漏掉的设置。动作速度和模型速度可以分开调。想看清它点了哪里，可以把 Action speed 从 Balanced 调到 Deliberate，保留原来的模型速度。

## 阅读批注 · 给排期页加三个时间戳

用不会真的发出预告的测试后台，让助手处理同一批排期。给操作员一份正确排期表，随机选几条把发给助手的日期改错。请操作员看到错误就按 Stop。用同一套时钟记录三个时刻。

1. 页面第一次完整显示助手选中的日期。
2. 操作员按下 Stop。若没能及时发现，单独标记。
3. 后台确认写入排期。未写入的，记为未提交。

如果后台在操作员按下 Stop 之前就写入了错误日期，先看日期是否醒目、确认前有没有留出时间。如果 Stop 在先，后台仍然写入了旧日期，就再查请求何时发出、后台是否支持撤回。**看到指针停住，不能证明排期已经取消。**

固定模型速度，只改动作速度。每 100 条故意给错日期的任务里，数一数最终有几条排错，包括操作员没发现的那部分。再看正常排期的完成时间。若全程放慢拖累了填表，错误却集中在最后一步，就值得单独试一版「填完草稿，由人确认日期后发布」。
