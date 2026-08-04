# Repository expectations

## Scope

- 修改前先阅读目标目录内更具体的 `AGENTS.md`。
- 只修改任务明确允许的文件。
- 发现需要扩大范围时，先说明原因和影响。

## Verification

- 修改 Python 文件后运行：`python -m unittest -v`。
- 提交前运行：`git diff --check`。
- 汇报实际运行的命令、结果和未验证假设。

## Safety

- 不提交 `.env`、API Key、访问令牌或本地认证文件。
- 不修改生产配置、数据库或部署入口，除非任务明确授权。
- 新增生产依赖前先请求确认。

## Delivery

- 说明修改了哪些文件以及为什么。
- 区分已验证事实、推断和后续建议。
- 不用“已完成”替代测试结果和文件差异。
