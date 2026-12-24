---
title: "换了主模型，谁在给 DeepSeek Harness 的对话起标题？"
summary: "一条对话可能触发多次模型调用。DeepSeek Harness 的新预览版允许单独指定标题、翻译和审查用的模型。迁移验收时，有两笔容易漏看的账。"
question: "Q09"
published: "2026-12-24"
source:
  title: "DeepSeek Harness v0.4.0-alpha.1"
  author: "DeepSeek Harness 项目组"
  publisher: "DeepSeek"
  date: "2026-12-23"
  type: "版本发布"
  url: "https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.1"
  locator: "预览版「新增功能」第一项。同一版本的辅助模型升级指南第 12–16 行说明默认选择，第 20、35 行说明覆盖规则和译文复用条件。"
  openCopy:
    label: "同版本中文升级指南"
    url: "https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.0-alpha.1/docs/upgrade-guide/v0.4.0-alpha.1/auxiliary-models/guide.zh.md"
---

假设团队把主对话切到了自建模型。测试时，网关收到了问题，回复也正常。关掉窗口之前，左侧栏多出一个贴切的会话标题。**刚才是谁读了对话、写出了这十几个字？**

DeepSeek Harness 在 [v0.4.0-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.1) 里把辅助任务的模型选择单独列了出来。这个预览版有两处默认行为，值得在升级前对照。

**第一笔账是请求发给了谁。** 按[升级指南](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.0-alpha.1/docs/upgrade-guide/v0.4.0-alpha.1/auxiliary-models/guide.zh.md#L10-L20)，默认情况下，会话标题、时间线报告和使用模型的翻译，优先选登录账号的 DeepSeek Flash，其次是通过 API 密钥调用的 Flash，最后才是主模型。自动审查默认跟随主模型。团队可以给某项任务固定提供方和模型，也可以明确让它跟随主模型。

**第二笔账是同一段文字会不会再付一次钱。** 指南专门提到[旧译文的复用条件](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.0-alpha.1/docs/upgrade-guide/v0.4.0-alpha.1/auxiliary-models/guide.zh.md#L35)。要复用原先付费生成的译文，提供方、模型和输出上限都得匹配，还要显式把推理等级设成 `off`。留空可能触发新的付费请求。导出的配置会省略默认值，光比较前后两份文件容易漏掉这个差别。

项目的[界面测试用例](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.0-alpha.1/apps/web/tests/auxiliary-models.e2e.ts#L73-L93)单独检查了修改自动审查后，标题设置和共享默认值是否保持不变。这能看出团队想守住的配置边界。实际请求去了哪里，还要查运行记录。

## 阅读批注 · 用一条虚构工单验收迁移

在测试环境里准备一条带独特编号的虚构工单，升级前先生成一份付费译文。保留测试账号和缓存，升级后重开工单，依次触发标题、翻译和审查。记录每一步实际使用的提供方、模型、计费账号，以及有没有发起新请求。再换一段从没翻译过的文字，确认请求日志确实能捕捉到翻译调用。

这两次回放能帮团队分开处理两个问题。若标题仍由原提供方生成，先检查任务覆盖设置。若提供方符合预期，旧译文却再次计费，先对照缓存复用条件。两种问题在主对话里都可能看不出任何异常。
