# Codex 实战 03：把边界 Bug 变成回归测试

一句话答案：**先让新测试在旧实现上失败，再做最小修复；否则测试可能没有锁住这次问题。**

原函数把空白标题当作合法值：

```python
def normalize_title(value: str) -> str:
    return value.strip()
```

## 先写会失败的测试

```python
import unittest
from title import normalize_title

class TitleTest(unittest.TestCase):
    def test_blank_title_is_rejected(self):
        with self.assertRaises(ValueError):
            normalize_title("   ")
```

运行：

```bash
python -m unittest -v
```

旧实现应该失败。若测试已经通过，它没有捕获本次 Bug。

## 再让 Codex 做最小修复

```text
只修改 title.py，使空白字符串抛出 ValueError。
不要放宽测试；完成后运行 python -m unittest -v，并展示 git diff。
```

```python
def normalize_title(value: str) -> str:
    title = value.strip()
    if not title:
        raise ValueError("title cannot be blank")
    return title
```

## 补一条正常路径

只测空白还不够。实现可能对所有输入都抛错，同样让反例测试通过。

```python
def test_title_is_trimmed(self):
    self.assertEqual(normalize_title("  hello  "), "hello")
```

两条测试共同说明：空白要拒绝，正常标题仍要去除两侧空格。

项目已有 `pytest`、类型检查或 CI 时，沿用现有测试入口，不必为了示例换框架。原则始终是：先红、最小修复、再绿、最后审阅 diff。

## 下一步

换模型或推理设置后，可以用[模型升级回归清单](codex-model-upgrade-regression-checklist.md)重复验证。

如果真实项目中的测试闭环已经稳定，但用量持续阻塞交付：

[查看 GPT4.pro 的 Codex / Pro 判断入口](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=verifiable_change_03_end)

> 回归测试证明行为被锁住；套餐只解决容量，不解决测试设计。
