# ai-config 仓库维护

仅在维护 ai-config 时适用。本仓库是配置分发仓库，不是应用运行时；以下命令在 ai-config 仓库根目录运行，不用于其他项目。

## 编辑约定

- 文件名使用 lowercase-with-hyphens；工具要求的固定名称（如 `CLAUDE.md`、`AGENTS.md`）除外。
- 项目自有脚本和示例新增代码注释时使用中文；注释放在独立行。
- 共享指令只在根 `AGENTS.md` 维护；`CLAUDE.md` 仅保留 `@AGENTS.md`。
- 尽量对齐 Claude Code、Codex 和 Pi 的共享约定，同时保留工具专用文件名和行为。
- 增删或移动规则、技能、agent、command 和按需指令文档时，先检查现有安装覆盖范围；仅在覆盖不足时修改安装与检查逻辑。

## 按改动选择验证

运行环境要求 Node.js >=20。安装和漂移检查只使用 Node.js 标准库，无需 `npm install`；资源校验使用依赖时先运行 `npm ci`。

| 改动或任务 | 验证命令 |
| --- | --- |
| 安装、检查逻辑或入口脚本 | `node --test scripts/tests/install.test.mjs` |
| Bash 入口兼容性 | `TEST_RUNNERS=node,bash node --test scripts/tests/install.test.mjs` |
| PowerShell 入口兼容性 | PowerShell 中设置 `$env:TEST_RUNNERS='node,pwsh,powershell'` 后运行上述安装测试；仅列出本机已安装的 runner |
| skills 或外部来源索引 | `npm run validate`；修改校验器时再运行 `node --test scripts/tests/skills.test.mjs` |
| 需要完整回归 | `npm test` |
| Markdown 或文档链接 | `git diff --check`，并核对改动涉及的本地链接目标存在 |
| 用户要求检查已安装配置的漂移 | `./scripts/check.sh` 或 `.\scripts\check.ps1` |

根据改动选择最小相关验证；没有对应自动检查时说明人工检查范围，不编造构建或测试命令。

## 安装与全局路径

安装会写入用户配置，不作为默认验证动作。需要安装时先预览：

| 平台 | 预览 | 实际安装 |
| --- | --- | --- |
| macOS / Linux | `./scripts/install.sh --dry-run` | `./scripts/install.sh` |
| Windows | `.\scripts\install.ps1 --dry-run` | `.\scripts\install.ps1` |

- 共享资源：`~/.agents`，可通过 `AGENTS_HOME` 覆盖。
- Claude Code 投影：`~/.claude`，可通过 `CLAUDE_HOME` 覆盖。
- Codex 投影：`~/.codex`，可通过 `CODEX_HOME` 覆盖。
- 安装状态主文件：`~/.agents/install-state.json`，随 `AGENTS_HOME` 改变；仓库根目录另有状态副本。
- 根 `AGENTS.md` 的内容直接复制到 Claude Code 的 `CLAUDE.md` 和 Codex 的 `AGENTS.md`；`docs/agent-instructions/` 同步安装并投影，保持相对链接可访问，其他 `docs/` 文档不分发。
- Pi 的项目指令使用仓库内的 `AGENTS.md`；安装器不写入 Pi 专用 home。

需要处理安装冲突、所有权或回滚时，读取 ai-config 仓库根目录的 `README.md`；README 不随全局指令分发。

## 旧 Codex 全局入口中的项目材料（迁移准备）

以下四个章节原样承接自已安装的 `~/.codex/AGENTS.md`，仅供后续迁移与合并核对，不是新增执行指令。现行维护与安装约定以上文为准；旧文未完整描述共享目录和 Pi 等现行配置，本步保留原文，不顺手纠错。全局源内容尚未删除，重复内容的合并与精简另行审批。

````markdown
## Project Overview

This repository is a personal AI coding configuration bundle for Claude Code and Codex. It stores shared rules, skills, agents, commands, and install/check scripts so the same development conventions can be versioned and reused across machines.

## Repository Layout

| Path | Purpose |
| --- | --- |
| `rules/` | Shared and language-specific engineering rules |
| `skills/` | Reusable workflow and domain skills |
| `agents/` | Specialized agent definitions |
| `commands/` | Slash command templates |
| `scripts/` | Install and drift-check scripts |
| `install-state.json` | Local install state |

## Common Commands

Windows:

```powershell
.\scripts\install.ps1 --dry-run
.\scripts\install.ps1
.\scripts\check.ps1
```

macOS / Linux:

```bash
./scripts/install.sh --dry-run
./scripts/install.sh
./scripts/check.sh
```

The install scripts copy this repository's configuration into:

- Claude Code: `~/.claude`
- Codex: `~/.codex`

Use `CLAUDE_HOME` or `CODEX_HOME` to override install targets.

## Development Notes

- This is a configuration repository, not an application runtime. Prefer install/check validation over invented test commands.
- Keep Claude Code and Codex conventions aligned where practical, but preserve tool-specific filenames and behavior.
- When adding or moving rules, skills, agents, or commands, update install/check behavior only if the existing scripts do not already cover the path.
````
