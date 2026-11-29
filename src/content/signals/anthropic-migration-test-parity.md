---
title: "测试过了 98%，为什么还不能切到新接口？"
summary: "Anthropic 把 Messages API 从 Python 迁到 Rust 时，移植后的测试和真实请求给出了很不一样的结果。团队让两套实现共用一次模型输出，逐段核查调用方真正会遇到的差异。"
question: "Q09"
published: "2026-11-29"
source:
  title: "Migrating our Messages API to Rust"
  author: "Anthropic Engineering"
  publisher: "Anthropic"
  date: "2026-11-25"
  type: "技术文章"
  url: "https://www.anthropic.com/research/migrating-api-to-rust"
  locator: "Tests、Detecting parity with production 两节，尤其是图 6 对线上输入一致率的说明。"
---

2026 年 4 月，Anthropic 的 Rust 实现通过了约 98% 的测试，但在当时用于对照的线上流量中，只有约四分之一的输入与旧实现一致。两个比例的分母不同。一条常见请求触发的差异，在测试集中可能只占一个用例。到了线上，每个受影响的请求都会算一次。[原文与图 6](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production)

原有的约 700 个集成测试依赖 Python 进程里的模拟服务，迁移时也得跟着改。团队事后审查发现，移植过程中有超过 100 处断言放宽了条件。为了比较两套 API 的实际行为，他们只运行一次模型，把同一份模型输出回放给 Rust，再核对模型调用前后的处理。这样既控制了模型回答的随机性，也能避免同一请求重复计费。[测试审查](https://www.anthropic.com/research/migrating-api-to-rust#tests) · [线上对照方法](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production)

## 阅读批注 · 换实现前，留一把独立的尺

假设要替换流式客服接口。选一段包含中文、一次工具调用和中途取消的脱敏会话，先从调用方写下它应该按什么顺序收到事件、何时认定会话结束，以及账单上应出现几条记录。把同一串模型输出回放给新旧实现，逐项核对。这个用例可以在重写服务之前锁定，避免新实现和测试同时迁移时，一起放宽了对取消行为的要求。

上线试点还有第二个问题。大量正常对话可能掩盖一种很少出现、却会造成重复结算的差异。切换前可以既按真实流量统计受影响请求数，也把未解决的差异按后果轻重列出来。案例中的两个百分比来自迁移中途，适合说明检查方法，不能用于推算其他系统的迁移风险。
