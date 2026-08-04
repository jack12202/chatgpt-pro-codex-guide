# Codex 用 ChatGPT 订阅还是 API Key

一句话答案：**本人在 App、CLI 或 IDE 里交互式开发，可以用 ChatGPT 订阅登录；程序、CI 或后端自动调用，使用 API Key 和 API 账单。**

## 官方边界

OpenAI 当前文档明确列出两种登录方式：

- ChatGPT 登录：使用订阅侧访问；
- API Key 登录：使用按量访问，由 OpenAI Platform 按标准 API 价格计费。

桌面 App、Codex CLI 和 IDE 扩展的本地工作都支持这两种方式；Codex 云端需要 ChatGPT 登录。API Key 模式下，依赖 ChatGPT 工作区或云服务的部分能力会受限或不可用。

## 按任务发起者选择

| 谁发起任务 | 典型场景 | 入口 |
| --- | --- | --- |
| 你本人持续输入目标和上下文 | 本地读仓库、改代码、跑测试 | ChatGPT 登录或 API Key 均可；个人使用通常先看订阅 |
| CI 或脚本自动执行 | 提交后生成报告、批量处理代码 | API Key |
| 后端根据用户请求调用模型 | 产品功能、内部工具 | API Key |
| Codex 云任务或云端集成 | 云端任务、GitHub/Slack 等工作区能力 | ChatGPT 登录 |
| 两类任务都存在 | 本地开发 + 产品调用 | 两套入口和账单分别管理 |

## 三个不能混淆的事实

### 1. ChatGPT 订阅不是 API 余额

购买 Plus 或 Pro 不代表 API Platform 自动获得余额。API Key 产生的费用在 API 组织中单独管理。

### 2. API 余额不是 ChatGPT 套餐

API 账户可用不等于 ChatGPT 账号拥有 Plus / Pro，也不会自动增加订阅侧 Codex 用量。

### 3. API Key 是密钥，不是普通配置

不要把 Key 写进前端、公开仓库、示例截图或工单。Codex 缓存的登录文件也应按密码处理。

## 选择流程

```text
任务由程序自动发起？
├─ 是：API Key + API 预算、日志、限流和密钥管理
└─ 否：本人交互式使用 Codex
   ├─ 需要 Codex 云端能力：ChatGPT 登录
   └─ 只做本地任务：两种登录均可，按权益、成本和组织策略选择
```

## 常见误区

- 为了“更专业”给一个普通本地任务硬塞 API Key；
- 用 API 方式解决 Plus / Pro 用量选择；
- 把个人 Key 放进共享 CI；
- 用 ChatGPT 订阅预算估算产品 API 成本；
- 忽略组织、工作区和数据策略会随登录方式变化。

## 下一步

如果你确认是交互式 Codex，但还不知道 Plus 是否够用，继续看[Plus / Pro 判断](codex-plus-or-pro.md)。需要按使用强度准备套餐，可以查看 [嘉哥 GPT 的 Codex 开通说明](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=gpt_recharge_guide_202608&utm_content=subscription_vs_api_key_end)。

官方来源：[OpenAI Codex documentation](https://developers.openai.com/codex) · [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)。最后核验：2026-08-04。
