---
title: "世界模型学会预测未来，做决定时还得再预测一遍吗？"
summary: "ReWAM 团队把规划耗时从 214 毫秒降至 59 毫秒。在常规测试中，两种方案得分相同，困难场景却显示出差距。"
question: "Q02"
published: "2026-12-16"
source:
  title: "ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling"
  author: "Dongxu Wei、Minqing Huang 等"
  publisher: "arXiv"
  date: "2026-12-14"
  type: "预印本"
  url: "https://arxiv.org/abs/2612.22746"
  locator: "v1 第 2.4 节与表 4，对照 IWE、ETI-cache、EO 三列。附录 A.1 说明延迟的测量范围。"
  openCopy:
    label: "作者论文全文 · v1"
    url: "https://arxiv.org/html/2612.22746v1"
---

预测未来有两种用处。模型可以在做决定时推演接下来会发生什么，也可以在训练时借助预测误差，学会哪些动作会改变后续场景。ReWAM 团队在驾驶规划基准上把这两种用处分开测了。

一种做法称为 IWE，推理时一起生成未来场景的内部表示和行动轨迹。另一种做法 ETI-cache 在训练时让模型根据自己生成的行动预测后续场景，预测误差能传回负责规划的部分。到了推理阶段，它只生成行动轨迹。[论文第 2.4 节](https://arxiv.org/html/2612.22746v1#S2.SS4)

在 NAVSIM v2 的常规测试集 navtest 上，两者的规划得分 EPDMS 都是 **91.7**。到了困难集 navhard，IWE 得到 **39.3**，ETI-cache 得到 **37.8**。再看耗时同为 59 毫秒的两组，基线 EO 只做行动规划，在困难集上得了 30.6 分。训练时加入未来预测的 ETI-cache 高出 7.2 分。[表 4](https://arxiv.org/html/2612.22746v1#S2.T4)

相比之下，IWE 的规划耗时为 214 毫秒。作者在单张 A100 上使用 bfloat16 精度，每次处理一个样本。计时包含视觉编码，规划过程无需把内部表示解码成视频。这组数字衡量的是特定硬件上的规划耗时，实际系统从采集到执行还有其他环节。[附录 A.1](https://arxiv.org/html/2612.22746v1#A1.SS1)

## 阅读批注 · 把省下的时间和丢掉的分数放回同一批场景

如果团队正在选型，可以把同一批样本按遮挡程度、参与者数量分组，逐组记录两种方案的规划得分和超过时限的次数。尤其值得翻看双方结果不同的样本。较慢的方案在哪些场景改进了轨迹？这些改进在规定时间内来得及用上吗？

如果差距集中在一小类场景，下一项实验可以测系统能否提前认出这类场景，以及识别本身又花掉了多少时间。
