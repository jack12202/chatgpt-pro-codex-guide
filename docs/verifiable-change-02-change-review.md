# Codex 实战 02：测试全绿，为什么改动仍不能合并

一句话答案：**测试通过只证明实现满足现有断言。还要核对原始合同，并确认测试在错误实现下真的会失败。**

上一轮要求 `normalize` 遇到空白输入抛出 `ValueError`。假设实现变成：

```python
def normalize(name):
    value = name.strip()
    return value or None
```

如果原测试只验证正常名字，测试仍会全绿，但异常语义已经被偷偷替换。

## 审阅必须引用验收条件

```text
审阅当前未提交改动。
原始验收：空白字符串必须抛出 ValueError；正常 trim 行为不变；
只允许修改 text_tools.py 与 test_text_tools.py。
按“违反的验收项—证据文件与行—最小修复”输出；不要直接改代码。
```

这会把注意力从代码风格拉回可判定事实。

## 先补反例测试

```python
def test_blank_raises(self):
    with self.assertRaises(ValueError):
        normalize("   ")
```

此时测试应先失败。失败说明新测试终于能够区分正确和错误实现。随后再做最小修复，并运行：

```bash
python -m unittest -v
git diff --check
```

## 审阅优先看三处

1. 接口：函数名、参数和返回约定有没有变化；
2. 边界：异常、空值、零值和默认值是否符合合同；
3. 测试：错误实现出现时，它是否会红。

测试、diff 和任务合同必须同时成立，才有理由讨论合并。

## 下一步

继续看[实战 03：把一个 Bug 变成回归测试](verifiable-change-03-regression-test.md)。

当代码审阅和测试已经稳定，但长任务仍因用量反复中断，可进入：

[查看 GPT4.pro 的 Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=verifiable_change_02_end)

> 更高用量可以减少中断，但不能替代任务合同和反例测试。
