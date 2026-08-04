# Codex 第一次怎么用：从一个可验收的小改动开始

一句话答案：**第一次任务不要写“帮我优化项目”，而要同时写清目标、范围和验收命令。**

## 准备一个最小项目

```python
# text_tools.py
def normalize(name):
    return name.strip()
```

```python
# test_text_tools.py
import unittest
from text_tools import normalize

class TestNormalize(unittest.TestCase):
    def test_trim(self):
        self.assertEqual(normalize("  Ada  "), "Ada")
```

目标是让空白字符串被拒绝，同时保留原来的去空格行为。

## 把任务写成可验收合同

```text
目标：让 normalize 拒绝空白字符串。
范围：只修改 text_tools.py 和 test_text_tools.py。
约束：不用第三方库，保留函数名和参数。
验收：空白字符串抛出 ValueError；原有 trim 行为保持；
运行 python -m unittest -v；最后列出实际修改文件。
停止：如果需要修改第三个文件，先说明原因，不要继续。
```

目标回答“要完成什么”，范围回答“可以碰哪里”，验收回答“怎样证明完成”。停止条件则防止一个小问题扩成无关重构。

## 先看差异，再信测试

完成后运行：

```bash
git diff -- text_tools.py test_text_tools.py
python -m unittest -v
git diff --check
```

只看“测试全绿”不够。还要确认：

- 修改只发生在允许文件；
- 空白输入真的触发约定异常；
- 正常输入仍保持原行为；
- 测试在错误实现下能够失败。

## 遇到审批请求时

不要因为急着完成就允许所有操作。先读清命令、工作目录和副作用。标准库测试通常容易判断；下载未知脚本、修改项目外目录或安装未说明依赖，则应先要求解释。

如果 Codex 修改了第三个文件，反馈可观察的约束：“撤销无关修改，只保留两个文件，然后重新运行测试。”这比“再仔细一点”更容易修正。

## 完成标准

第一次成功只需要三份证据：

1. 清楚的任务合同；
2. 可审阅的文件差异；
3. 真实运行的验收结果。

## 下一步

下一步可继续看[实战 01：输入校验和测试](verifiable-change-01-python-validation.md)。

如果你已经把这种小任务稳定放进日常工作，再判断 Plus、Pro 和用量是否匹配：

[查看 GPT4.pro 的 Codex / Pro 判断入口](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=codex_first_verifiable_task_end)

> GPT4.pro 是第三方信息与服务网站，并非 OpenAI 官方或官方授权渠道。
