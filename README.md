# ChatGPT Pro / Codex 中文决策与实战指南

> 先判断问题来自入口、任务边界、配置、额度、支付还是账号安全，再决定该改工作流，还是比较 Plus / Pro。

这个仓库面向使用 Codex 的中文开发者。内容分成两层：

- **决策与排障**：Plus / Pro、用量、Credits、支付失败、账号与渠道安全；
- **可验证实践**：入口选择、项目规则、审批、Skill、测试、审阅和任务恢复。

内容由 **嘉哥AI** 整理维护。**嘉哥GPT（GPT4.pro）** 是嘉哥AI主理的 Plus / Pro 开通与说明站。

## 30 秒找到入口

| 你现在的问题 | 先看哪篇 | 判断完成后的站点入口 |
| --- | --- | --- |
| 第一次使用，不知道选 CLI、IDE、App 还是 Cloud | [Codex 四种入口](docs/codex-entry-points.md) | [Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_entry_points) |
| 想跑通第一个可以验收的小修改 | [第一次可验收任务](docs/codex-first-verifiable-task.md) | [Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_first_task) |
| Codex 没有遵守项目规则或配置没生效 | [项目上下文](docs/codex-project-context.md) · [配置优先级](docs/codex-config-precedence.md) | [Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_project_context) |
| 总在请求批准，不确定该不该放行 | [审批与沙箱](docs/codex-approval-and-sandbox.md) | [Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_approval) |
| 偶尔写代码，不确定 Plus 是否够用 | [Codex 选 Plus 还是 Pro](docs/codex-plus-or-pro.md) | [Codex / Pro 判断](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_plan_choice) |
| 看到用量、Credits 或限制提示 | [Codex 用量排查](docs/codex-usage-limits.md) | [Codex / Pro 排查](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_usage) |
| 长任务中断后总要从头解释 | [让任务可以恢复](docs/codex-task-recovery.md) | [Codex / Pro 判断](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_task_recovery) |
| Pro 回答突然变浅或表现像 mini | [输出质量分层排查](docs/pro-response-quality-troubleshooting.md) | [Pro 判断](https://www.gpt4.pro/pro/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_quality) |
| Pro 开通几天后掉订阅 | [订阅连续性检查](docs/pro-subscription-continuity.md) | [稳定性说明](https://www.gpt4.pro/stable/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_continuity) |
| 付款被拒、扣款未生效或续费失败 | [支付失败分流](docs/payment-failed.md) | [支付排查](https://www.gpt4.pro/pay/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_payment) |
| 正在比较共享号、低价渠道或第三方服务 | [账号与渠道安全](docs/account-safety.md) | [账号安全说明](https://www.gpt4.pro/safe/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=readme_safety) |

## 五条阅读路径

### 1. 第一次使用 Codex

[四种入口](docs/codex-entry-points.md) → [第一次可验收任务](docs/codex-first-verifiable-task.md) → [项目上下文](docs/codex-project-context.md)

### 2. 配置、权限与项目边界

[审批与沙箱](docs/codex-approval-and-sandbox.md) → [配置优先级](docs/codex-config-precedence.md) → [AGENTS.md、Skills、MCP](docs/agents-skills-mcp.md)

### 3. Skill 与重复工作流

[第一个 Skill](docs/codex-first-skill.md) → [Skill 输入契约](docs/skill-input-contract.md)

### 4. 测试、审阅与回归

[实战 01：输入校验与测试](docs/verifiable-change-01-python-validation.md) → [实战 02：测试全绿仍不能合并](docs/verifiable-change-02-change-review.md) → [实战 03：把 Bug 变成回归测试](docs/verifiable-change-03-regression-test.md)

### 5. 用量、Pro、支付与安全

[Plus / Pro 判断](docs/codex-plus-or-pro.md) → [用量排查](docs/codex-usage-limits.md) → [任务恢复](docs/codex-task-recovery.md) → [Pro 方案判断](docs/gpt-pro-5x-20x.md) → [支付失败](docs/payment-failed.md) → [账号安全](docs/account-safety.md)

完整目录见 [docs/README.md](docs/README.md)。

## 可直接复用的模板

- [AGENTS.md 最小模板](templates/AGENTS.example.md)
- [长任务交接模板](templates/handoff.example.md)
- [最近三次任务用量审计](templates/usage-audit.example.md)
- [审批请求记录模板](templates/approval-review.example.md)
- [最小只读 Skill](templates/minimal-skill/SKILL.md)

## 当前信息边界

Codex 的计划、用量、Credits、模型和入口会变化。仓库只保留长期有效的判断方法；涉及当前权益时，以 OpenAI 官方页面和账号内显示为准。

嘉哥GPT（GPT4.pro）提供的是第三方信息与开通服务，不是 OpenAI 官方或官方授权渠道。仓库中的站点链接只在读者已经完成对应判断后出现，不把技术教程写成购买页。

官方参考：[Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) · [Codex documentation](https://developers.openai.com/codex)

最后核验：2026-08-04。
