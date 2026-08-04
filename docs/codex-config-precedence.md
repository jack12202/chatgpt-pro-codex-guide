# Codex 配置改了却没生效：按覆盖关系排查

一句话答案：**不要只盯着一份 `config.toml`。先检查本次启动参数、当前目录、项目配置、个人配置和项目信任状态。**

## 1. 先看本次启动命令

检查是否使用了临时配置、profile 或其他启动参数。命令行的目的就是改变本次运行结果，不要把它误判成项目文件失效。

```bash
history | tail -n 30
codex --help
```

## 2. 确认当前目录和配置文件

```bash
pwd
git rev-parse --show-toplevel
rg --files -g '.codex/config.toml' -g 'config.toml'
```

任务在更深的子目录启动时，可能存在更接近当前目录的项目配置。先确认本次任务真正位于哪里，再判断应该修改哪一层。

## 3. 检查项目是否被信任

项目级配置可能受到信任状态影响。若项目配置被忽略，不要直接把整份文件复制到个人配置中；先确认当前版本的项目授权提示和官方配置说明。

## 4. 做一次可撤销实验

只选一个低风险、容易观察的设置，一次只改一层，然后重启验证。不要同时改用户配置、项目配置、profile 和启动命令。

排查的核心问题是：**最终是谁覆盖了这个值？**

## 不要用全量复制解决

把项目配置全部复制到个人目录，可能让其他仓库继承不合适的模型、审批或工具设置。真正通用的偏好放在用户层；与仓库有关的约束留在项目层。

需要子目录覆盖时，只写与上层不同的键，并说明为什么覆盖。这样后续差异才容易审阅。

## 下一步

配置层级清楚后，再看[AGENTS.md、Skills 和 MCP 的职责边界](agents-skills-mcp.md)。

如果配置正常但任务仍持续被限制中断，可进一步判断：

[查看 GPT4.pro 的 Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=codex_config_precedence_end)

> 配置问题应先通过可撤销实验解决；升级套餐不能改变一条被其他配置覆盖的设置。

官方参考：[OpenAI Codex documentation](https://developers.openai.com/codex)。最后核验：2026-08-04。
