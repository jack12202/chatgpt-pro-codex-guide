# 给 Codex 写第一个 Skill：从只读检查开始

一句话答案：**第一个 Skill 不必复杂。选一个重复、低风险、输入和输出都能验证的检查任务。**

假设团队每次提交 Python 代码前，都要检查 `TODO`、`print(` 和 `breakpoint(`。这个任务不需要修改文件，适合作为最小 Skill。

## 写清输入、动作和输出

```markdown
---
name: precommit-python-scan
description: 扫描 Python 改动中的调试遗留并生成清单。
---

1. 运行 `git diff --name-only`，只保留 `.py` 文件。
2. 对这些文件运行 `rg -n "TODO|print\\(|breakpoint\\("`。
3. 按“文件、行号、命中内容”输出。
4. 不修改文件；没有命中时明确写“未发现”。
```

输入是当前工作树中的 Python 改动，动作是只读扫描，输出是带位置的清单。第四条把副作用边界写清，避免“顺手清理”改变未授权文件。

## 用两个样本验证

在测试文件中临时加入：

```python
print("debug")
# TODO: remove before merge
```

第一次执行应得到两个带行号的命中。删除后再执行，应明确返回“未发现”。

这验证的是流程能否区分有问题与没问题，而不是模型能否复述步骤。

## 出现问题先修接口

- 扫描到历史文件：输入没有限定到当前 diff；
- 只报告关键词，不带行号：输出契约不完整；
- 没有命中却什么都不说：空结果分支缺失；
- 自动修改文件：副作用边界没有执行。

先修正这些可观察缺陷，再增加更多规则。

## 下一步

Skill 开始读取规则和示例后，继续看[怎样给输入范围写契约](skill-input-contract.md)。可复用版本见[最小 Skill 模板](../templates/minimal-skill/SKILL.md)。

如果 Codex 已经进入稳定的重复工作流，再判断使用计划是否匹配：

[查看 GPT4.pro 的 Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=codex_first_skill_end)

> 技术流程应先证明可复现；更高套餐不能修复定义含糊的输入和输出。
