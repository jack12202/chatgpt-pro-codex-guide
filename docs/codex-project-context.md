# Codex 没遵守项目规则：先确认工作目录和上下文

一句话答案：**看起来像提示词失效时，先确认当前目录、适用规则和允许修改范围。很多问题发生在任务开始之前。**

## 第一步：确认当前目录

```bash
pwd
git rev-parse --show-toplevel
```

把输出与预期仓库比对。路径不对时先进入仓库，不要在未知目录里让工具修改文件。

## 第二步：扫描项目规则

```bash
rg --files -g 'AGENTS.md' -g '.codex/config.toml' -g 'config.toml'
```

没有结果时，先回到仓库根目录再检查。发现多份规则时，不要全部复制进提示词；先确认本次目标文件位于哪个子目录，以及哪些规则对该目录生效。

## 第三步：先做只读确认

```text
不要修改文件。
请列出当前任务可见的 AGENTS.md 和 .codex/config.toml，
说明它们怎样约束本次任务，并列出拟修改文件与拟运行命令。
```

它列不出文件，问题通常在目录、文件名或访问范围；文件列得出来但行为不一致，再检查规则内容和任务描述。

## 把起点写进任务

任务开始时留下三项事实：

```text
当前目录：repo/api
适用规则：repo/AGENTS.md、repo/api/AGENTS.md
允许修改：src/token.py、tests/test_token.py
```

任务结束后用同样三项回看：改动是否仍在预期目录、是否遵守同一套规则、验收命令是否真的执行。

## 下一步

目录正确但设置仍没有生效，继续看[`config.toml` 配置优先级](codex-config-precedence.md)。

如果项目上下文已经稳定，而你的问题变成了任务容量和连续性，再进入：

[查看 GPT4.pro 的 Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=codex_project_context_end)

> 先排除目录和配置问题，再判断套餐；更高计划不能修复错误的工作目录。
