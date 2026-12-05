---
name: project-bootstrap
description: Use when initializing or retrofitting a repository with project scaffolding, docs templates, Git hooks, GitHub Actions CI, GitHub issue/PR templates, ADR/PRD/BDD/API/CHANGELOG files, or engineering bootstrap conventions.
---

# Project Bootstrap

## 定位

本 skill 是**编排器**，同时持有项目初始化所需的中英文空白模板和文档维护指南资产。它执行时读取当前宿主的用户全局规范目录（Claude: `~/.claude/rules/`；Codex: `~/.codex/rules/`）作为质量约束，再把 `assets/templates/<language>/` 中的模板**物化**为目标项目里的骨架文件。

`<rules>` 表示当前宿主的 rules 根目录：Claude 为 `~/.claude/rules/`，Codex 为 `~/.codex/rules/`。

核心约束：

- 文档模板（架构 / 模块设计 / 提案 / ADR / PRD / BDD / API / CHANGELOG）一律来自 `assets/templates/<language>/`，避免长模板常驻 rules 上下文。
- **文档维护交付**：将维护指南按实际路径适配到目标项目，优先复用等价入口；指南与模板独立于可选 `AGENTS.md` 交付。根项目指令只承载按需读取和同步要求，维护细则留在项目内指南，不依赖本 skill 的安装路径。
- **文档职责边界**：文档模板物化仅创建空白骨架，不调查或核实项目架构。文档类型、现状与提案分离、核实信息及维护规则见 [文档模板使用说明](references/documentation.md)；在 Step 2 读取。
- **语言方案必须确认**：使用本 skill 前先确认中文、英文或双语；双语须一并确认主语言（内容源语言）和需要双语的文档类型。不默认英文为主，不因选择双语就将全部文档生成两份。
- **项目指令可选**：用户确认后，项目级 `AGENTS.md` 的创建或调整明确委托 `project-agents-md`，先检查可用性，再按其流程展示具体方案并取得写入确认；本 skill 不另建通用指令模板。缺少依赖只阻断该可选项，不自动安装，也不冒充已完成。
- rules 只提供质量约束和验收标准；模板变更必须同步检查对应 rule 是否仍满足字段要求。
- GitHub issue / PR 模板来自本仓库 `templates/github/`，只在目标项目会开源到 GitHub 时物化。
- rules 未覆盖的通用编排知识才写进 `references/<stack>.md`；技术栈专属工具链细节由对应 skill 持有。
- **React 职责边界**：本 skill 只负责检测、编排、hooks 注册和最终验证；Vite + React + TypeScript 的 `src/` 项目结构、路由布局、feature 模块边界、TypeScript-first ESLint 配置、ESLint 架构边界和 Lefthook 命令必须交给 `$react-ts-project-template`，其结构依据是 `react-ts-project-structure.md`。新建 React + TypeScript 项目默认物化 ESLint 配置；已有项目仅在用户要求时添加，且不覆盖既有配置。
- **Vue 职责边界**：Vite + Vue + TypeScript 的 feature-based `src/` 结构、Vue Router、ESLint、hooks 命令和 CI 细节交给 `$vue-ts-project-template`；本 skill 负责检测、编排、hooks 注册和最终验证。新建项目使用 `create-vue` 的工具链，已有项目不覆盖配置。
- **Rust 职责边界**：本 skill 只物化通用文档模板与 GitHub 开源模板；检测到独立 Rust 项目后，Cargo 工具链、hooks、CI、`rust-toolchain.toml`、`rustfmt.toml`、Clippy、`Cargo.lock` 策略和 Rust 目录结构必须交给 `$rust-workflow`。
- **Tauri 职责边界**：检测到 Tauri v2 且前端为 React + TypeScript 时，按 `references/tauri.md` 编排，前端委托 `$react-ts-project-template`，`src-tauri/` 委托 `$rust-workflow`。根目录 hook 框架须按 Step 6 的冲突流程确认。Vue + Tauri 尚无组合栈流程；识别到时先说明范围，不套用 React 模板。
- **GitHub Actions 边界**：本 skill 可按技术栈生成最小 `.github/workflows/ci.yml`；不生成 CD、release、发布、coverage upload、Docker build/push 或定时任务。检测到 Rust 或 Tauri 时委托对应 workflow skill。
- 锚点统一用「文件路径 + 章节标题」，不用行号——rules 迭代频繁，行号必然腐化。
- 修改本 skill 后，用 `references/evals.md` 做人工回归检查。

## 工作流

按顺序执行，每步给出验证点。

### Step 1 · 确认模板语言、目标项目与技术栈

1. 先询问用户选择文档语言方案：
   - `zh-CN`：单语中文。
   - `en`：单语英文。
   - 双语：`zh-CN` + `en`。在同一轮询问主语言（内容源语言），以及哪些文档需要双语：架构、ADR、PRD、模块设计、提案、BDD、API、CHANGELOG；未选类型只使用主语言。API 仍受接口需求条件约束。
   若用户已明确给出上述选择，直接复用，不重复询问；选择不完整时只补问缺项。未确认语言方案前，不执行后续步骤。
2. 确认目标项目根目录。若不含 `.git/`，先提示 `git init`。检查根 `AGENTS.md`：
   - 用户已明确需要或不需要时记录选择，不重复询问。
   - 文件不存在且用户未指定时，合并到初始化选项中询问：`是否生成项目级 AGENTS.md，用于记录必要的项目约束、验证命令及文档读取、同步要求？` 不把未回答视为同意；该选择不阻断独立的初始化工作。
   - 已有文件默认保留；如发现缺少文档同步约定，只提出补充建议。用户明确同意调整后才进入 Step 9，不按新文件覆盖。
3. 检测技术栈信号。记录同一 Git 仓库内命中的所有前后端技术栈；下列顺序只用于区分 Tauri 与独立 Rust，不得因先命中 Java 就忽略 Vue/React：
   - `pom.xml` / `build.gradle*` / `**/*.java` → **Java/Spring**
   - `src-tauri/tauri.conf.json` + `src-tauri/Cargo.toml` 的 Tauri v2 依赖，或 `package.json` 含 Tauri v2 `@tauri-apps/cli` / `tauri dev` / `tauri build` 且存在 `src-tauri/` → **Tauri v2**；检查前端框架，React+TS 才进入 `references/tauri.md`，Vue 前端先报告未覆盖的组合栈。
   - `package.json` 含 `vue` 与 `vite`，或同时存在 `package.json` 与 `**/*.vue` → **Vue**；有 `typescript` 依赖或 `.vue` 中有 `lang="ts"` 才进入 **Vue+TS**，否则询问。
   - `package.json` 含 `react` 与 `vite`，或同时存在 `package.json` 与 React `**/*.tsx` → **React**；有 `typescript` 依赖才进入 **React+TS**，否则询问。
   - `Cargo.toml` / `**/*.rs` → **Rust**
   - `pyproject.toml` / `requirements*.txt` / `setup.py` / `setup.cfg` / `**/*.py` → **Python**
   - 以上皆无 → 主动询问用户；若用户也不指定，则退化为「仅文档模板」，并在收尾说明跳过技术栈 hooks 与目录骨架。
4. 判断是否存在 API/接口契约需求，满足任一条件即视为需要：
   - 用户明确提出「接口」「API」「前后端分离」「后端调用」「OpenAPI」「Swagger」等接口需求；仅在语言范围选择中勾选 API 双语不算接口需求。
   - Java/Spring 项目含 `Controller` / `RestController` / `RouterFunction` / `application*.yml` 等 Web 信号。
   - React/Vue + TypeScript 项目含 `src/app/api/`、`pages/api/`、`server/`、`api/`、`openapi*.yaml`、`swagger*.yaml` 等信号。
   - Python 项目含 `fastapi`、`flask`、`django`、`litestar`、`starlette`、`openapi*.yaml`、`swagger*.yaml`、`src/**/api/` 等 Web/API 信号。
   - Rust 项目含 `axum`、`actix-web`、`rocket`、`poem`、`warp`、`utoipa` 等 Web/API 依赖或路由目录。
5. 技术栈检测不到时**主动询问**，不要默认假设技术栈；API/接口契约需求不明时只在收尾说明中标记跳过，不为此单独打断。

→ 验证：已确定语言模式、主语言及双语范围（如适用）、`<project-root>`、同一 Git 仓库中的全部技术栈，以及是否需要 API 文档模板；已记录 `AGENTS.md` 的创建／调整、保留、拒绝或待确认状态。`<language>` 始终表示单个模板资产的语言 `zh-CN` 或 `en`，不是“双语”目录名。

### Step 2 · 读取 rules 质量约束与本 skill 模板

按下表 Read 对应 rules 文件，作为生成后的验收依据：

| 产物 | rules 源 | 取哪个章节 |
|---|---|---|
| ADR | `<rules>/adr-writing.md` | 核心字段 + 硬性约束 |
| PRD | `<rules>/prd-writing.md` | 核心字段 + 硬性约束 |
| BDD feature | `<rules>/bdd-writing.md` | Story / Scenario + 硬性约束 |
| API 文档（按需） | `<rules>/api-documentation.md` | 接口名称至文档更新记录 |
| CHANGELOG | `<rules>/changelog-standards.md` | 核心原则 + 分类规则 + 语言选择 |
| commit-msg 校验依据 | `<rules>/common/conventional-commit.md` | 项目特定约定 |

读取 [文档模板使用说明](references/documentation.md)，作为各类文档元数据及架构、模块设计与提案模板的质量约束；这些模板不要求新增专用 rule。检查目标项目的文档约定和现有架构入口，按其中的「语言方案与路径映射」建立文档计划，记录每项的语言、源模板、目标路径及创建／跳过原因。优先沿用既有布局；无约定的成套双语文档默认使用语言目录，用户明确选择的少量双语文件可用后缀。下表是单语默认路径，不得绕过文档计划硬编码双语产物路径：

| 目标文件 | 模板资产 |
|---|---|
| `ARCHITECTURE.md`（已有架构入口时沿用并跳过创建） | `assets/templates/<language>/architecture-template.md` |
| `docs/design/design-template.md` | `assets/templates/<language>/design-template.md` |
| `docs/proposals/proposal-template.md` | `assets/templates/<language>/proposal-template.md` |
| `docs/adr/adr-template.md` | `assets/templates/<language>/adr-template.md` |
| `docs/prd/prd-template.md` | `assets/templates/<language>/prd-template.md` |
| `docs/features/feature-template.feature` | `assets/templates/<language>/feature-template.feature` |
| `docs/api/api-template.md`（按需） | `assets/templates/<language>/api-template.md` |
| `CHANGELOG.md` | `assets/templates/<language>/changelog-template.md` |
| `docs/documentation-guide.md`（已有等价入口时沿用） | `assets/templates/<language>/documentation-guide-template.md` |

按文档计划读取实际需要的语言模板；源资产保留语言目录和原文件名，不添加语言后缀。

→ 验证：已读到相关 rules、文档模板使用说明与所需语言模板；文档计划已明确实际产物路径、双语配对和既有架构入口，无路径冲突或隐式迁移。

### Step 3 · 物化文档模板（语言无关）

在 `<project-root>/` 下按 Step 2 的文档计划物化架构骨架、模块设计与提案空白模板、ADR / PRD / BDD 模板和 CHANGELOG；单语默认对应如下，双语按使用说明映射路径。空白文档模板保留占位符；维护指南按实际文件适配，不填充未经核实的项目内容。已有同名文件跳过并提示，不覆盖。若目标项目存在 API/接口契约需求，同时生成 API 文档模板：

1. `docs/adr/adr-template.md` ← `assets/templates/<language>/adr-template.md`（占位符 `<...>` 保留）。
2. `docs/prd/prd-template.md` ← `assets/templates/<language>/prd-template.md`。
3. `docs/features/feature-template.feature` ← `assets/templates/<language>/feature-template.feature`。默认放 `docs/features/`；若项目偏好可执行规约紧邻测试代码，改 `tests/features/`（rules 两者皆允许）。
4. `CHANGELOG.md` ← `assets/templates/<language>/changelog-template.md`。
5. `docs/api/api-template.md` ← `assets/templates/<language>/api-template.md`。仅在项目存在 API/接口契约需求时生成；纯前端静态站点、CLI、库项目默认跳过，并在收尾说明中标记为跳过。若项目已有 `openapi.yaml` / `swagger.yaml`，仍生成 Markdown 模板作为“如何调用”的人工说明入口，但不得覆盖既有规范文件。
6. `ARCHITECTURE.md` ← `assets/templates/<language>/architecture-template.md`。默认创建待填写骨架；若已有其他位置的当前架构文档，沿用其位置并跳过创建，不增加重复入口。
7. `docs/design/design-template.md` ← `assets/templates/<language>/design-template.md`。只创建可复用模板，不凭空创建具体模块文档。
8. `docs/proposals/proposal-template.md` ← `assets/templates/<language>/proposal-template.md`。只创建可复用模板，不凭空创建具体提案。
9. `docs/documentation-guide.md` ← `assets/templates/<language>/documentation-guide-template.md`。按使用说明中的「维护指南交付」适配实际入口、职责、语言和状态；默认仅使用主语言。已有等价指南时沿用，不覆盖或另建重复入口，缺项在收尾报告。

双语文档只为已选类型创建两种语言的骨架；未选类型使用主语言。按使用说明添加实际路径的语言互链；语言目录布局下，新建根架构入口仅作导航，不复制正文。CHANGELOG 遵循其专用双语规则，不机械复制到语言目录。已有正式文档缺少译文时只报告缺口，不自动翻译，也不创建空白文档冒充译文。

架构和模块设计骨架保持“尚未核实”状态，不自动填写核实日期或 commit SHA。具体文档的编写和核实不属于本步骤；未实施内容仅放在明确标记为 `Proposed` 的提案中。其他路径约定与维护要求见 [文档模板使用说明](references/documentation.md)。

→ 验证：按文档计划逐项核对实际文件或跳过原因；单语默认七项骨架／模板及一份维护指南，需要 API 时额外增加 API 模板。双语仅扩展已选范围，语言互链目标存在，既有文件未改动，架构入口与正文不重复；生成文件满足相关 rules 和按文档类型的元数据约定，不统一添加文档版本表；现状骨架未被标记为已核实，API 跳过原因明确；维护指南的入口清单已适配且不依赖 skill 安装路径，已区分指南可达与根指令路由接入状态。

### Step 4 · 判断是否物化 GitHub 开源模板

仅当目标项目会作为开源项目发布到 GitHub 时，才生成 GitHub issue / PR 模板。判断顺序：

1. 用户明确说「开源」「GitHub」「public repo」「open source」→ 生成。
2. 目标项目已存在 `.github/`、GitHub remote，或 README / package metadata 明确指向公开 GitHub 仓库 → 生成前向用户确认一次。
3. 公司内部、私有、未确定托管平台、或只使用 GitHub Enterprise 做内部协作 → 不生成，并在收尾说明中标记为跳过。

生成时从本配置仓库复制：

- `templates/github/pull_request_template.md` → `<project-root>/.github/pull_request_template.md`
- `templates/github/ISSUE_TEMPLATE/bug_report.md` → `<project-root>/.github/ISSUE_TEMPLATE/bug_report.md`
- `templates/github/ISSUE_TEMPLATE/feature_request.md` → `<project-root>/.github/ISSUE_TEMPLATE/feature_request.md`
- `templates/github/ISSUE_TEMPLATE/config.yml` → `<project-root>/.github/ISSUE_TEMPLATE/config.yml`

若目标文件已存在，跳过并提示，不覆盖。

→ 验证：开源 GitHub 项目存在 `.github/` 模板；非开源或未确认项目明确跳过。

### Step 5 · 判断是否物化 GitHub Actions CI

只生成技术栈最小 CI，不生成 CD/release。判断顺序：

1. 用户明确说「CI」「GitHub Actions」「ci.yml」「配置流水线」→ 按当前技术栈生成最小 `.github/workflows/ci.yml`。
2. 目标项目已存在 `.github/workflows/` → 按当前技术栈生成或补齐 `ci.yml`；若同名文件已存在，跳过并提示，不覆盖。
3. 目标项目已存在 `.github/`、GitHub remote，或 README / package metadata 明确指向 GitHub 仓库，但用户没明确 CI → 向用户确认一次：`检测到 GitHub 仓库信号。是否生成最小 .github/workflows/ci.yml？`
4. 无 GitHub 信号 → 不生成 CI，并在收尾说明中标记为跳过。

生成内容来自对应技术栈 reference 的「GitHub Actions CI」章节：

- Java/Spring：`references/java.md`。
- Tauri v2（React+TS 前端）：`references/tauri.md`，由 `$react-ts-project-template` 与 `$rust-workflow` 提供联合 CI 细节。
- React+TS：`$react-ts-project-template/references/tooling.md`。
- Vue+TS：`$vue-ts-project-template/references/tooling.md`。
- Python：`references/python.md`。
- Rust：不在本步骤生成，委托 `$rust-workflow`。

**可选本地预演**：本次生成或发现 GitHub Actions workflow 时，收尾推荐一次 [nektos/act](https://github.com/nektos/act)，用于本地辅助调试；不存在 workflow 时不推荐。仅推荐时不安装工具、不运行 workflow、不生成配置，也不增加确认问题。用户要求使用时，读取 [act 本地预演](references/act.md)。本地预演不能替代 GitHub Actions 的实际验证。

→ 验证：需要 CI 时 `.github/workflows/ci.yml` 存在且未覆盖既有同名文件；不需要 CI 时收尾说明跳过原因；任何情况都不生成 CD/release workflow。

### Step 6 · 生成 Git hooks 配置

1. 按 Git 仓库根目录盘点现有 `lefthook.yml`、`prek.toml`、`.pre-commit-config.yaml`、`.husky/`、`core.hooksPath` 和已注册的 `.git/hooks/`，并读取每个命中技术栈的 hook reference。一个 Git 仓库只编排一份根目录 hook 配置；独立 Git 仓库分别判断。
2. 单栈且无既有管理器时，使用该栈的推荐候选：Java/React/Vue/Python 为 Lefthook，Rust 为 prek。Tauri 的 React 与 Rust、以及其他前后端组合属于多栈；若候选不同、已有管理器与候选不同、或发现多个管理器，向用户列出候选、现有配置和各自要执行的检查，**要求用户显式指定该 Git 仓库使用哪个 hook 管理器**。回答前继续处理独立的文档和结构工作，但不生成、改写或注册 hooks；不得用“已有工具”代替用户选择。
3. 用户选定后，按各栈 reference 的命令与阶段把检查合并到**所选管理器的一份根目录配置**。Java 见 `references/java.md`，React 见 `references/react.md`，Vue 见 `references/vue.md`，Python 见 `references/python.md`，Rust 见 `references/rust.md`，Tauri 见 `references/tauri.md`。把选择传给对应子 skill；没有适配命令或必需工具时报告缺口，不编造命令、不生成不可执行的 hook。
4. 已有同名配置或已注册的另一管理器不得覆盖或卸载；需要迁移时先向用户说明涉及的文件与注册状态，由用户明确决定。YAML 注释一律中文、独占行；禁行尾注释。

→ 验证：每个 Git 仓库至多注册一个已选管理器；配置中的前后端检查都能追溯到对应 reference 且命令可执行；任何未解决的冲突都保持 hooks 未改动。

### Step 7 · 创建技术栈目录结构

按 `references/<stack>.md` 的「目录结构」章节创建空目录骨架（用 `.gitkeep` 占位）。仅创建 rules 明确要求的目录，不臆造。

- Java/Spring：由本步骤按 `references/java.md` 处理。
- Tauri v2（React+TS 前端）：跳过本步骤，按 `references/tauri.md` 分别由 `$react-ts-project-template` 和 `$rust-workflow` 处理。
- React+TS：跳过本步骤，加载并执行 `$react-ts-project-template`，由它按 Vite SPA 状态、路由布局选择和 `react-ts-project-structure.md` 处理。
- Vue+TS：跳过本步骤，加载并执行 `$vue-ts-project-template`，由它按 Vite SPA 状态和 feature-based 结构处理。
- Python：由本步骤按 `references/python.md` 处理；默认只建 `src/` 与 `tests/`，包名明确时才建 `src/<package>/`。
- Rust：跳过本步骤，由 `$rust-workflow` 根据 Cargo 项目类型处理。

→ 验证：Java/Spring/Python 骨架目录存在；React+TS 与 Vue+TS 已进入各自模板 skill 的结构验证流程；Rust 已进入 `$rust-workflow` 的项目结构验证流程；通用/不确定分支明确跳过目录骨架。

### Step 8 · 注册 hooks 框架并验证

只注册 Step 6 已确定的管理器（**不替用户执行包管理器安装**）。未选择或仍有既有配置冲突时跳过注册并报告：

| 已选框架 | 安装提示 | 注册 |
|---|---|---|
| Lefthook | `brew` / `scoop` / `go install` 三选一 | `lefthook install` |
| prek | `cargo install prek` | `prek install` |

执行规则：

1. 检测已选管理器是否可用，并复核 `core.hooksPath` 与现有 hook 脚本，避免注册覆盖其他管理器。
2. 若可用且无冲突，在 Git 仓库根目录执行对应 `install`，验证有效 hooks 目录下出现配置声明的钩子。
3. 若不可用，保留配置，在收尾说明安装选项与待执行命令；若冲突未解决，保留原状并说明所需用户选择。

→ 验证：已选管理器可用时注册成功且钩子位于 Git 实际使用的 hooks 目录；否则收尾明确标记注册未完成及原因。

**收尾提醒用户**：本地 hook 可被 `git commit --no-verify` 绕过，安全强制必须走 CI（参见 `rules/java/java-workflow-standards.md` §4，该原则跨栈通用）。

### Step 9 · 可选委托项目级 AGENTS.md

仅当用户在 Step 1 或后续明确同意创建／调整项目级 `AGENTS.md` 时，读取 [项目指令委托](references/agents-md.md)，先解析并完整读取 `project-agents-md` 的实际 `SKILL.md`，再按其流程处理。传入目标根目录、本次实际生成／跳过的文件、验证命令的依据及执行结果、实际文档路径和用户需求；不把通用初始化授权当作具体指令内容的写入批准。

由受托 skill 展示精简的项目指令方案，包括适用的开发前读取路由、维护指南入口及交付前同步约定，取得用户对具体内容的确认后再写入。使用用户确认的单一指令语言，不因文档双语选项自动生成两个 `AGENTS.md`；已有文件仅做获准的局部调整。未安装／未发现、路径失效或读取失败时，按委托说明显式提示原因，本项标记未完成，其他独立产物保留；不得自动安装或自行生成替代指令文件。

→ 验证：按实际状态汇报用户选择跳过、等待确认、依赖不可用，或已按获准方案创建／调整；仅完成该项实际验证后才标记完成。检查项目命令和引用可追溯、原有有效指令及无关内容保留、无自动生成的双语副本或兼容入口文件。

## 产物清单（执行前内部核对，收尾汇报）

除语言方案、可选 `AGENTS.md` 及其具体内容、技术栈不明、GitHub 开源状态不明外，不单独要求用户确认本清单；执行前用它核对范围，收尾按文档计划汇报实际语言、生成／跳过路径与待翻译项。以下文档路径为单语默认值，双语或已有约定时以文档计划为准。

文档骨架与模板 + 工程基础设施：

- `ARCHITECTURE.md` — 待填写、尚未核实的项目架构骨架（已有其他位置的架构入口时沿用并跳过创建）
- `docs/design/design-template.md` — 可复用模块设计空白模板，不创建具体模块文档
- `docs/proposals/proposal-template.md` — 可复用未实施提案空白模板，不创建具体提案
- `docs/adr/adr-template.md` — ADR 空白模板
- `docs/prd/prd-template.md` — PRD 空白模板
- `docs/features/feature-template.feature` — BDD Gherkin 空白模板
- `docs/api/api-template.md` — API / 接口文档空白模板（存在 API/接口契约需求时）
- `CHANGELOG.md` — Keep a Changelog 初始文件
- `docs/documentation-guide.md` — 项目内文档职责、读取与修改流程、版本及状态管理指南；优先复用等价入口，默认仅主语言
- `AGENTS.md` — 可选项目指令，由 `project-agents-md` 在可用且具体方案获准后创建／局部调整，不属于空白文档模板
- `.github/pull_request_template.md` — GitHub PR 模板（仅开源到 GitHub 时）
- `.github/ISSUE_TEMPLATE/*.md` — GitHub issue 模板（仅开源到 GitHub 时）
- `.github/workflows/ci.yml` — GitHub Actions 最小 CI（按 GitHub/CI 信号生成；Rust/Tauri 委托对应 workflow skill）
- `lefthook.yml` 或 `prek.toml` — 按 Step 6 为每个 Git 仓库选定一份根目录 Git hooks 配置
- React TS template 文件（React+TS/Tauri 前端）— 由 `$react-ts-project-template` 按目标项目状态决定
- Vue TS template 文件（Vue+TS）— 由 `$vue-ts-project-template` 按目标项目状态决定
- Rust workflow 文件（Rust/Tauri `src-tauri`）— 由 `$rust-workflow` 按目标项目状态决定
- `<stack>/` 目录骨架（React+TS / Vue+TS / Tauri / Rust 除外，分别交给对应 workflow skill）
- `.git/hooks/` — hooks 框架注册的钩子

收尾分别报告模板生成、维护指南及其可达入口、根 `AGENTS.md` 文档路由接入状态，以及仍待填写的骨架。未接入根指令时明确说明“指南已交付，agent 自动读取路由未接入”；仅有静态链接不代表已验证后续 agent 行为。

可选扩展（用户提及再加，不主动生成）：`.editorconfig`、`README.md`。

## 委托 / 跳过项

- 项目级 `AGENTS.md` — 仅在用户同意时委托 `project-agents-md`；可用性检查、缺失提示、文档同步需求及写入确认见 Step 9 与 [项目指令委托](references/agents-md.md)。未选择时不加载该可选依赖。
- 正式架构／模块设计文档的代码调查、编写与核实 — 不在初始化中执行；用户需要时单独处理。C4 图示、具体模块文档与具体提案不默认生成。
- CD/release workflow — 本 skill 不生成发布流水线；需要发布、Docker、PyPI、npm、Maven Central、coverage upload 或定时任务时，由用户明确提出后再处理。
- Rust CI — 委托 `$rust-workflow`。
- Tauri v2 的 capabilities、IPC、窗口、打包、签名和发布 — 用户明确提出后再处理；基础组合编排见 `references/tauri.md`。

## 执行约束

- **Windows 编码**：调用 Python/Node 工具链时设 `PYTHONUTF8=1`，避免 GBK 编码撞 emoji 报错。
- **幂等**：目标文件已存在则跳过并提示，绝不覆盖用户既有改动；`AGENTS.md` 仅允许 Step 9 中用户批准的局部调整，不按模板覆盖。新建 Vue 项目中，本次 `create-vue` 刚生成且确认未修改的演示文件可按 `$vue-ts-project-template` 替换；再次执行时不得重复覆盖。
- **不臆造命令**：hooks 命令必须来自 rules 或 references，禁止编造工具名或参数。
- **语言方案必须确认**：确认单语或双语；双语同时确认主语言和文档范围。完整选择已在当前请求中给出时直接复用，不凭项目语境推断，也不默认生成全部译本。
- **少打断**：将语言模式、主语言和双语范围合并询问。除语言方案缺项、可选 `AGENTS.md` 的范围／指令语言及具体方案确认、技术栈检测不到、GitHub 开源状态不明但出现 GitHub 信号，以及 Step 6 的 hook 管理器冲突外，不逐项追问；API/接口契约需求不明时默认跳过并说明原因。

## 技术栈分支速查

| 栈 | 检测信号 | references | hooks 默认候选（多栈冲突时须用户选择） |
|---|---|---|---|
| Java/Spring | `pom.xml` / `build.gradle*` | `references/java.md` | Lefthook |
| Tauri v2 | `src-tauri/` + Tauri 配置/依赖 + 前端 `package.json` | `references/tauri.md` + `$react-ts-project-template` + `$rust-workflow` | React: Lefthook；Rust: prek |
| React+TS | `package.json` + `react` + `vite` + TypeScript | `references/react.md` + `$react-ts-project-template/references/tooling.md` | Lefthook |
| Vue+TS | `package.json` + `vue` + `vite` + TypeScript | `references/vue.md` + `$vue-ts-project-template/references/tooling.md` | Lefthook |
| Rust | `Cargo.toml` / `*.rs` | `references/rust.md` | 委托 `$rust-workflow` |
| Python | `pyproject.toml` / `requirements*.txt` / `setup.py` / `setup.cfg` / `*.py` | `references/python.md` | Lefthook |
| 通用/不确定 | 无上述信号 | — | 跳过；收尾说明未生成 hooks |
