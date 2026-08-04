# Codex 实战 01：给 Python 函数补输入校验和单元测试

一句话答案：**把目标、允许文件、异常边界和测试命令写在同一个任务里，让“完成”留下可运行证据。**

## 起始函数

```python
def final_price(price, rate):
    return price * (1 - rate)
```

它能计算正常输入，但也接受负数价格和超出 `0` 到 `1` 的折扣。

## 任务合同

```text
目标：为 final_price 增加输入校验，并补标准库 unittest 测试。

范围：保留函数名和参数；不用第三方依赖；只修改 discount.py，
并新增 test_discount.py。

行为：price 小于 0 时抛出 ValueError；
rate 不在 0 到 1 之间时抛出 ValueError。

验收：覆盖正常值、rate=0、rate=1、负价格和非法折扣；
运行 python -m unittest -v，并汇报修改文件和结果。
```

## 实现不是越长越好

```python
def final_price(price, rate):
    if price < 0:
        raise ValueError("price must be non-negative")
    if not 0 <= rate <= 1:
        raise ValueError("rate must be between 0 and 1")
    return price * (1 - rate)
```

检查函数签名、异常条件和依赖是否符合合同。不要因为代码更多就默认更完整。

## 测试必须覆盖边界

```bash
python -m unittest -v
git diff --check
git diff --stat
```

只测试“结果等于 80”无法证明非法输入被拦住。还要反过来问：如果实现故意写错，这组测试会失败吗？

一次可靠的小任务应留下三份证据：任务合同、可审阅 diff、真实测试结果。

## 下一步

继续看[实战 02：测试全绿为什么仍不能合并](verifiable-change-02-change-review.md)。

如果这种可验收任务已经进入你的日常项目，可进一步判断 Codex 用量：

[查看 GPT4.pro 的 Codex / Pro 专题](https://www.gpt4.pro/codex/?utm_source=github&utm_medium=repository&utm_campaign=codex_guide_202608&utm_content=verifiable_change_01_end)

> GPT4.pro 是第三方信息与服务网站。测试通过是工程证据，不代表必须购买更高计划。
