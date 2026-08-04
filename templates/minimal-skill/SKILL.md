---
name: precommit-python-scan
description: 扫描当前 Python 改动中的调试遗留并生成只读清单。
---

# 输入

- 必须读取：当前 Git 工作树的 Python 改动文件列表。
- 允许读取：这些改动文件的当前内容。
- 禁止读取：`.env`、归档目录、未发生改动的历史文件。
- 没有 Python 改动时：停止并输出“没有需要扫描的 Python 改动”。

# 执行

1. 运行 `git diff --name-only`，只保留 `.py` 文件。
2. 对文件列表运行 `rg -n "TODO|print\\(|breakpoint\\("`。
3. 不修改任何文件。

# 输出

按下面格式返回：

```text
已读取路径：
- path/to/file.py

发现：
- path/to/file.py:12: TODO

无法判断：
- 无
```

没有命中时，在“发现”中明确写“未发现调试遗留”。
