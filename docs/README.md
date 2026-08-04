# 文档目录

这个目录按读者任务组织，而不是按发布时间或发布平台组织。同一主题的公众号、知乎、CSDN、mdnice 等版本只保留一篇 GitHub 文档。

## 开始使用

- [CLI、IDE、App 和 Cloud 四种入口怎么选](codex-entry-points.md)
- [用一个可验收的小改动跑通 Codex](codex-first-verifiable-task.md)
- [确认工作目录、项目规则与修改边界](codex-project-context.md)

## 配置、权限与扩展

- [审批策略和沙箱边界](codex-approval-and-sandbox.md)
- [`config.toml` 配置优先级排查](codex-config-precedence.md)
- [AGENTS.md、Skills、MCP 分别做什么](agents-skills-mcp.md)
- [写第一个只读 Skill](codex-first-skill.md)
- [用输入契约稳定 Skill](skill-input-contract.md)

## 可验证的代码修改

- [实战 01：给 Python 函数补输入校验和测试](verifiable-change-01-python-validation.md)
- [实战 02：测试全绿，为什么仍不能合并](verifiable-change-02-change-review.md)
- [实战 03：把边界 Bug 变成回归测试](verifiable-change-03-regression-test.md)
- [怎样评测补全、问答与代理工具](ai-coding-tool-evaluation.md)
- [模型升级后的回归清单](codex-model-upgrade-regression-checklist.md)

## 用量、套餐与连续性

- [Codex 选 Plus 还是 Pro](codex-plus-or-pro.md)
- [Codex 用量不够的分层排查](codex-usage-limits.md)
- [让中断后的 Codex 任务可以恢复](codex-task-recovery.md)
- [ChatGPT Pro 5x / 20x 怎么选](gpt-pro-5x-20x.md)
- [ChatGPT 订阅与 API Key 的边界](codex-subscription-vs-api-key.md)
- [Pro 回答变浅或表现像 mini 怎么排查](pro-response-quality-troubleshooting.md)
- [Pro 开通几天后掉订阅怎么判断](pro-subscription-continuity.md)

## 支付与账号安全

- [支付失败、扣款未生效和续费失败分流](payment-failed.md)
- [没有海外卡怎么选择开通路径](no-overseas-card.md)
- [账号与渠道安全清单](account-safety.md)

## 站点分流规则

每篇文章只设置一个主要站外入口：

| 问题 | GPT4.pro 入口 |
| --- | --- |
| Codex 使用、用量与套餐判断 | `https://www.gpt4.pro/codex/` |
| 已经确认要比较 Pro 方案 | `https://www.gpt4.pro/pro/` |
| 支付、扣款与续费异常 | `https://www.gpt4.pro/pay/` |
| 低价渠道与订阅连续性 | `https://www.gpt4.pro/stable/` |
| 密码、共享号和账号归属 | `https://www.gpt4.pro/safe/` |

站点入口应出现在正文结论之后。技术问题尚未排除时，先链接仓库内的下一篇，不提前要求读者购买。
