# 任务路由

本文件中的相对路径以本文件所在目录为基准，在仓库和安装后的配置目录中均可使用。先遵循目标项目的专用约定，仅按当前任务读取下列资源；不要把 ai-config 的仓库维护要求套用到其他项目。

## 规则入口

| 任务 | 读取 |
| --- | --- |
| 创建、调整或审查 AI Coding 配置资源的分层 | [资源管理](../../rules/ai-coding-resource-management.md) |
| DDD 架构设计或边界调整 | [架构规则](../../rules/ddd-architecture.md) |
| 设计、修改或重构公共函数、类或模块接口 | 读取并遵循 [公共接口设计规范](../../rules/public-api-design.md) |
| 编写 API 文档 | [API 文档规则](../../rules/api-documentation.md) |
| 编写或审计 ADR | [ADR 规则](../../rules/adr-writing.md) |
| 编写 PRD | [PRD 规则](../../rules/prd-writing.md) |
| 编写 BDD 场景 | [BDD 规则](../../rules/bdd-writing.md) |
| 编写或调整测试 | [测试标准](../../rules/testing-standards.md) |
| 按 TDD 实现 | [TDD 流程](../../rules/tdd-development-flow.md) |
| 编写 commit message | [Conventional Commit](../../rules/common/conventional-commit.md) |

## 专项工作流

- GitHub issue、PR、CI、release 或开源维护中的平台实时状态：读取 [github-ops](../../skills/github-ops/SKILL.md)。代码审查与发布就绪检查：读取 [check](../../skills/check/SKILL.md)。
- React 审查、构建修复、测试：分别读取 [react-review](../../commands/react-review.md)、[react-build](../../commands/react-build.md)、[react-test](../../commands/react-test.md)。
- Go 审查、构建修复、测试：分别读取 [go-review](../../commands/go-review.md)、[go-build](../../commands/go-build.md)、[go-test](../../commands/go-test.md)。

仅在当前工具支持对应 slash command 时使用 `/react-*`、`/go-*` 入口；否则读取模板并使用当前环境可用的 skill 和工具执行。模板提及的 agent 或工具不可用时说明限制，不声称已调用。

## 委派

委派 subagent 时，传入任务目标、验收标准、相关项目规则和本次需要的 skill 指令；仅传递与任务相关的内容，不复制整套规则库。
