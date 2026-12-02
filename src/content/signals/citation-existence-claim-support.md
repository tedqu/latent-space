---
title: "AI 给出了一篇真实论文，这篇论文就能证明它说的话吗？"
summary: "Google DeepMind 把引用核查拆成两步：先查文献能否找到，再查原文是否支持具体说法。用在带引用的知识助手上，还要抽查那些系统没有报警的回答。"
question: "Q05"
published: "2026-12-02"
source:
  title: "Accurate scientific data curation and citation verification with Google Antigravity"
  author: "Anoushka Mazumdar、Lindsay Willmore、Taylan Cemgil、Johannes Welbl"
  publisher: "Google DeepMind"
  date: "2026-12-01"
  type: "技术文章"
  url: "https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/"
  locator: "Citation Checker 小节，特别是 Interactive auditing in the Citation Check Viewer 与 Performance metrics；其中分别报告了文献存在性和论断支持度的评测。"
---

想象一份采购简报写道：「试点证明，客户工单处理成本下降了 20%。」脚注确实能打开，原报告也确实写了 20%，但它量的是首次响应时间。读者如果只核对链接和数字，就会把一项速度改进当成省钱的依据。

Google DeepMind 报告了一种分开核对的做法。Citation Checker 先把书目条目与检索到的记录比对，再从能取得的全文中寻找支持具体说法的段落。审阅者可以并排看稿件里的主张和被引用的原文；依据不足的条目保留为待判断。这让审阅者可以指出，问题究竟出在文献身份，还是出在作者借这篇文献说了什么。[Google DeepMind 原文，见 Citation Checker](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

## 一张安静的审阅页面意味着什么

团队用 17 篇文章的 969 条引用测试**书目核查**。其中 8 篇事先被标出可能有问题，另有 9 篇已发表的 ICLR 2026 论文作对照。969 条引用里，74 条有问题。团队报告 Gemini 4 Argon 的精确率为 **90.2%**，召回率为 **70.1%**。换成审稿人的语言：系统标出来的条目大多值得查，但在这组样本里，已知问题仍有约三成没被标出。样本特意包含问题稿，这组数字不能用来估算平时每百篇稿件有多少错引。

**核查论断**又是另一道题。团队单独测试了从稿件中识别待核实的说法，以及给定说法和原文后的核实表现。这两步使用不同的输入。即使后一步判断得准，前一步漏掉的「成本下降」也不会自动进入审阅清单。[原文 Performance metrics 小节](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

## 阅读批注 · 让验收集里出现「链接完全正确」的错答

给企业知识助手做验收，可以从同一份试点报告造两张卡。两张卡都附正确链接，一张按原文写「首次响应时间下降 20%」，另一张只把指标换成「单张工单处理成本」。要求助手为每句话圈出证据，并写明原文的指标、样本和观察期。第二张卡应该触发复核，第一张则应顺利通过。这样才能测出一个看上去处处有据可查的回答，会不会让人做错采购决定。

实际抽检时，给**已报警**和**未报警**的回答都留一份人工复核样本。分别记录编辑花了多久排除误报，以及漏过多少会改变决策的主张。团队由此才有依据决定，哪些回答可以直接展示，哪些仍需人签字。
