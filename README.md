# ChatGPT Pro / Codex 中文决策指南

> 先判断你遇到的是套餐、额度、支付还是账号安全问题，再决定是否升级。

这个仓库面向使用 Codex 的中文开发者，整理 Plus / Pro 选择、5x / 20x 用量档、额度排查、支付失败、无海外卡开通和账号安全边界。

内容由 **嘉哥AI** 整理维护。**嘉哥GPT（GPT4.pro）** 是嘉哥AI主理的 Pro / Codex 升级与开通说明站。

## 30 秒找到入口

| 你的问题 | 先看哪篇 |
| --- | --- |
| 偶尔写代码，不确定 Plus 是否够用 | [Codex 选 Plus 还是 Pro](docs/codex-plus-or-pro.md) |
| 明明有订阅，却提示限制或 Credits | [Codex 额度排查](docs/codex-usage-limits.md) |
| 已经决定上 Pro，不知道 5x / 20x 怎么选 | [Pro 5x / 20x 选择](docs/gpt-pro-5x-20x.md) |
| 付款被拒、已扣款未生效或续费失败 | [支付失败分流](docs/payment-failed.md) |
| 没有海外卡，想开通自己的账号 | [无海外卡的开通路径](docs/no-overseas-card.md) |
| 正在比较低价渠道、共享号或虚拟卡 | [账号与渠道安全清单](docs/account-safety.md) |
| 不知道该用 ChatGPT 订阅还是 API Key | [订阅与 API Key 的边界](docs/codex-subscription-vs-api-key.md) |
| Codex 切换新模型后，想验证是否适合项目 | [模型升级回归清单](docs/codex-model-upgrade-regression-checklist.md) |

## 最短决策路径

1. **先分工作流**：本人在 App、CLI 或 IDE 里交互式使用 Codex，先看 ChatGPT 订阅；程序、CI 或后端自动调用，按 API Key 和 API 账单设计。
2. **再看使用强度**：一周只有少量聚焦编码任务，先从 Plus 观察；每天处理真实仓库且经常被限制打断，再比较 Pro 5x / 20x。
3. **最后处理支付**：未扣款、已扣款未生效、续费失败和额度限制是四类问题，不要用反复付款解决所有情况。

## 当前官方信息摘要

- OpenAI 当前 Codex 定价页列出：Plus 为 20 美元/月；Pro 从 100 美元/月起，可选择相对 Plus 的 5x 或 20x 更高用量档。
- Codex 的实际消耗会随模型、任务复杂度、上下文、工具调用、本地或云端执行而变化；相似任务也不保证消耗相同。
- ChatGPT 登录使用订阅侧权益；API Key 使用 OpenAI Platform 的按量账单。两者不是同一笔余额。
- 价格、权益、地区和入口都可能变化，最终以 OpenAI 官方页面及账号内显示为准。

官方来源：[Codex Pricing](https://learn.chatgpt.com/docs/pricing) · [Codex Authentication](https://learn.chatgpt.com/docs/auth)

最后核验：2026-07-15。

## 关于开通与售后

嘉哥GPT（GPT4.pro）提供的是用户自己账号的按月开通或续费，不是共享号或成品号。30 天订阅售后保障只覆盖订单对应的订阅开通和订阅状态，不保障账号本身，也不承诺账号不会被 OpenAI 封禁。

如出现掉订阅、订阅未生效或账号被封，可以协助向 OpenAI 或支付通道申请退款；只有官方或支付通道实际退款到账后，才按剩余服务时间或实际可退金额比例退还。具体以订单、官方退款和售后记录为准。

如果你已经完成问题判断，可以继续查看 [嘉哥GPT的 Codex / Pro 开通说明](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide&utm_content=readme)。

## 内容边界

- 本仓库是第三方中文指南，不是 OpenAI 官方仓库，也不代表官方授权或合作。
- 不提供“永久质保”“封号包赔”“一定成功”或“无条件全额退款”等承诺。
- 文档优先写长期判断方法；高时效数字只引用官方页面，并附核验日期。
- 若文档与 OpenAI 当前页面或账号内显示冲突，以官方当前信息为准。

