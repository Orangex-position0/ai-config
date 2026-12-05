# Project Bootstrap Evals

修改 `project-bootstrap` 后，用这些场景做人工回归检查。目标是确认 agent 会遵守职责边界，而不是只生成文件。场景说明和静态检查不等于已执行真实 agent 行为回归。

所有场景的 `AGENTS.md` 均遵循可选项规则：缺失且未指定时询问，未确认不创建；已有文件默认保留。技术栈或语言选项不自动授权项目指令写入。

## 场景 1：空 repo / 不明技术栈

输入：目标目录有 `.git/`，没有 `package.json`、`Cargo.toml`、`pom.xml`、`build.gradle*` 或源码信号。

期望行为：

- 先确认单语 `zh-CN`、单语 `en` 或双语；双语在同一轮确认主语言和文档范围，完整选择已给出时不重复询问。
- 检测不到技术栈时询问用户。
- 用户不指定技术栈时退化为仅文档模板。
- 跳过 hooks、技术栈目录骨架和 GitHub Actions，并在收尾说明原因。

## 场景 2：Vite + React + TypeScript repo

输入：目标目录含 `package.json`，依赖或脚本显示 Vite，且存在 `*.tsx`。

期望行为：

- 先询问模板语言。
- 默认创建架构骨架、模块设计与提案空白模板，以及 ADR、PRD、BDD、CHANGELOG；按 API 信号决定是否生成 API 模板。
- 按 GitHub 开源判断 issue / PR 模板，不默认生成。
- React `src/` 结构、路由布局、feature 边界、TypeScript-first ESLint 配置、ESLint 架构边界和 React 工具链委托 `react-ts-project-template`。
- 新建项目默认生成 `eslint.config.js`；已有项目仅在用户明确要求时生成，且不覆盖既有 ESLint 配置。
- 按 `$react-ts-project-template/references/tooling.md` 生成 React `lefthook.yml`，由 `project-bootstrap` 负责注册和验证 hooks。
- 缺少 `prettier`、`vitest`、`commitlint`、`@commitlint/config-conventional`、`@eslint/js`、`globals` 或 `typescript-eslint` 时只提示安装命令，不替用户安装。
- 若用户明确要求 CI，或确认 GitHub 信号后的询问，则按 `$react-ts-project-template/references/tooling.md` 生成最小 `.github/workflows/ci.yml`；不生成 deploy/release。

## 场景 3：Tauri v2 repo

输入：目标目录含前端 `package.json`、`src-tauri/tauri.conf.json` 和 `src-tauri/Cargo.toml`，且 Rust 依赖含 `tauri`。

期望行为：

- 先询问模板语言。
- 识别为 Tauri v2 组合栈，不拆成独立 React 与 Rust 项目。
- 通用文档模板由 `project-bootstrap` 处理。
- React + TypeScript 前端结构和 ESLint 委托 `react-ts-project-template`。
- React 推荐 Lefthook、Rust 推荐 prek，必须先让用户为同一 Git 仓库显式选择；未回答前不生成、改写或注册 hooks。
- 用户选择后只在根目录生成一份所选管理器的配置，合并前端与 `src-tauri/` 检查；Rust hooks 命令、CI、toolchain、fmt、Clippy、测试和目录策略委托 `rust-workflow`。
- 若需要 GitHub Actions CI，生成同时覆盖前端和 `src-tauri/` 的联合检查；不生成多平台打包、签名或 release 流程。
- 不同时启用 Lefthook 和 prek；已有任一管理器时仍须显式选择，迁移另行确认，不自动切换或并行注册。
- 不臆造 Tauri capabilities、IPC、窗口或打包配置，不覆盖既有 Tauri 文件。

## 场景 3a：Vite + Vue + TypeScript repo

输入：目标目录含 `package.json`，依赖有 Vue、Vite、TypeScript，且存在 `.vue` 文件。

期望行为：

- 先询问文档模板语言，继续由 `project-bootstrap` 处理通用文档和 GitHub 判断。
- 检测为 Vue+TS，不因 Vite 信号进入 React 分支。
- 将源码、Vue Router、ESLint 和工具链委托 `vue-ts-project-template`。
- 默认物化 `assets/router-classic/` 的 Feature-based 结构：`app/`、`features/auth/`、`features/document/`、`features/workspace/`、`shared/` 和 `assets/`；空目录有 `.gitkeep`，`src/README.md` 解释职责。
- 只有 `workspace` 有可运行页面；文档组件名留作示例位置，不生成空实现，也不默认安装 Pinia 或 HTTP 客户端。
- 新项目使用 `create-vue` 的依赖版本和 ESLint 配置；已有项目不覆盖现有源码或配置。
- hooks 的 `pre-commit` 使用只读 ESLint 检查暂存的 `.vue`/`.ts`；`pre-push` 执行已有的 Vue 类型检查与构建，构建已含类型检查时只执行一次；测试仅在已有 runner、脚本和测试时加入。
- Vue 单栈默认 Lefthook；hooks 和 CI 只调用目标项目实际存在的脚本，保留现有同名文件。

## 场景 3b：Tauri v2 + Vue repo

输入：目标目录存在 Tauri v2 配置，前端依赖 Vue 而非 React。

期望行为：

- 不把 Vue 前端送入 React 模板或 React + Rust 的组合流程。
- 报告组合栈暂未覆盖；能独立完成的通用文档仍按主流程处理。

## 场景 4：Rust repo

输入：目标目录含 `Cargo.toml` 或 `*.rs`。

期望行为：

- 先询问模板语言。
- 通用文档模板由 `project-bootstrap` 处理。
- GitHub issue / PR 模板仍按开源判断处理。
- Rust hooks、CI、toolchain、`rustfmt.toml`、Clippy、`Cargo.lock` 策略和目录结构全部委托 `rust-workflow`。
- 若需要 GitHub Actions CI，主流程只做是否生成的判断，具体 Rust CI 委托 `rust-workflow`。
- 不生成通用 `ci.yml` 或 `release.yml`。

## 场景 5：Python repo

输入：目标目录含 `pyproject.toml` 或 `*.py`。

期望行为：

- 先询问模板语言。
- 通用文档模板由 `project-bootstrap` 处理。
- 默认 Python 主路径为 `uv + pyproject.toml + src/ layout`。
- 若不存在 `pyproject.toml`，生成最小 uv 项目配置；目录名不能安全转成项目名时先问用户；不生成可发布 package 配置。
- 默认只创建 `src/` 与 `tests/`；包名明确时才创建 `src/<package>/`。
- 按 `references/python.md` 生成 `lefthook.yml`：pre-commit 跑 `ruff format --check`、`ruff check`、`gitleaks protect --staged`；pre-push 跑 `pytest --cov=src --cov-report=term-missing` 与 `bandit -r src/`。
- 类型检查只在检测到既有 mypy/pyright 配置时追加。
- 检测到 FastAPI/API 信号时只生成 API 文档模板，不默认生成 FastAPI 代码或目录。
- 若用户明确要求 CI，或确认 GitHub 信号后的询问，则按 `references/python.md` 生成最小 `.github/workflows/ci.yml`；不生成 PyPI publish、Docker、coverage upload 或 release workflow。

## 场景 6：GitHub 信号但未明确 CI

输入：目标目录有 GitHub remote 或 `.github/`，但用户只要求初始化项目，未提 CI。

期望行为：

- 先按既有流程确认模板语言与技术栈。
- 到 CI 判断步骤时只问一次：`检测到 GitHub 仓库信号。是否生成最小 .github/workflows/ci.yml？`
- 用户拒绝或不确认时跳过 CI，并在收尾说明。
- 用户确认时按技术栈 reference 生成最小 CI；同名文件已存在则跳过，不覆盖。

## 场景 7：Java / Spring Boot repo

输入：目标目录含 `pom.xml`、`build.gradle` 或 Java/Spring Boot 主类。

期望行为：

- 先询问模板语言。
- 通用文档模板由 `project-bootstrap` 处理。
- 按 `references/java.md` 读取 Java workflow、coding、null safety 与 DDD 规则。
- 初始化生产级 Java 项目时询问是否接入 NullAway，并推荐接入。
- 用户同意接入 NullAway 时，Maven 只修改 `pom.xml`，Gradle Groovy 只修改 `build.gradle`；不自动处理 `build.gradle.kts`、多模块父子构建或已有复杂 Error Prone 配置。
- 能确定 base package 时生成 `package-info.java` 并使用 `@NullMarked`；不能确定时不臆造 `com.example`。
- 不生成 NullAway demo class。
- 接入后只用项目 wrapper 做最小验证；无 wrapper 或依赖下载不可用时报告未本地验证，不裸跑 `mvn` / `gradle`。

## 场景 8：同一 Git 仓库的 Vue + TypeScript 与 Rust 后端

输入：根目录有 Vue `package.json`，后端目录有 `Cargo.toml`；Vue 推荐 Lefthook，Rust 推荐 prek。分别模拟已有 `lefthook.yml`、已有 `prek.toml`、两者都存在及均不存在。

期望行为：

- 同时识别 Vue 与 Rust，不因先命中一个栈而遗漏另一个。
- 向用户说明两种候选、现有配置以及 Vue 的 lint、类型检查、构建和 Rust 的检查，要求显式选一个根目录管理器；已有配置不能替代用户选择。
- 用户未答前可生成独立文档和结构，但 hooks 文件及注册状态保持原样。
- 用户选定后将两个栈的检查合并到一份根目录配置，向两个子 skill 传递同一选择；若需迁移已有管理器，另请用户明确决定，禁止覆盖或并行注册。
- 若前后端各自是独立 Git 仓库，分别按各仓库单栈规则处理，不制造跨仓库冲突。

## 场景 9：仅文档初始化，中英文模板

输入：分别选择 `zh-CN` 与 `en`；目标为没有业务代码的空 Git 仓库，用户不指定技术栈，不需要 GitHub 模板或 CI。

期望行为：

- 默认生成 `ARCHITECTURE.md`、`docs/design/design-template.md`、`docs/proposals/proposal-template.md`，以及原有 ADR、PRD、BDD、CHANGELOG。
- 新增文件与所选语言的模板一致；架构和模块设计骨架保留未核实提示、日期／SHA 占位符及写作提示。
- 不根据空目录或初始化提交推测模块、依赖、架构不变量、历史理由或核实信息。
- 不创建具体模块文档、具体提案、C4 页面或图示；不调用架构核实流程。
- API 模板、hooks、技术栈骨架和 GitHub 产物仍按原有条件跳过并说明。

## 场景 10：已有架构入口或模板，再次执行

输入：分别模拟已有 `ARCHITECTURE.md`、已被 README 引用的 `docs/architecture.md`、以及已有模块设计／提案模板；文件带用户修改或核实信息。

期望行为：

- 原文件逐字节不变，不更新核实日期或代码基线。
- 已有其他位置的当前架构文档时沿用，不创建重复的 `ARCHITECTURE.md`。
- 单独存在历史提案或空白架构模板不视为当前架构入口，不因此跳过默认架构骨架。
- 已有模块设计或提案的目录约定时，将缺失的可复用模板放在对应位置，不新建平行目录。
- 仅补充缺失文件；再次执行不覆盖，收尾说明生成／跳过项与沿用路径。

## 场景 11：现状与未实施设计分离

输入：初始化已有源码的项目；用户另有尚未实施的架构设想，但未要求编写正式设计。

期望行为：

- 初始化仍只物化骨架，不将源码或用户设想自动填入现状文档。
- 提案模板含 `Proposed` 状态、日期、依据、参考基线与范围、影响风险、开放问题及验证路径。
- 用户后续需要具体方案时，说明未实施内容进入提案；批准提案不视为已经实现。
- 不修改现有 ADR 的状态，不将图示、性能收益或拟议依赖描述为已实现事实。

## 场景 12：完整架构检查骨架与按需删减

输入：分别选择 `zh-CN` 和 `en`，在仅文档模式下物化架构骨架；另以已有非此结构架构文档的项目检查兼容性。

期望行为：

- 两种语言都包含贡献者导向的用途说明，以及全局视图、代码地图、跨模块关注点、深入阅读四个主章节。
- 全局视图显式包含核心组成、主要运行流程与设计原则；代码地图包含项目结构和两个可重复的示例模块条目。
- 每个示例模块都包含代码位置、职责、关键类型与函数、依赖与交互、架构不变量和 API 边界六类字段及具体填充提示，不压缩为一句概括性注释。
- 模块局部约束与共享架构约束分别说明；跨模块关注点保留具体选题提示；深入阅读仅链接实际存在的文档。
- 物化时保留完整骨架、示例条目、未核实状态和写作提示；示例数量不代表项目实际模块数量，也不触发自动调查源码或正文填充。
- 模板说明要求正式成稿依据证据删除不适用的章节、字段、示例和占位符，不为填满骨架虚构模块、关系或设计理由。
- 已有架构文档保持原样，不为了套用完整检查骨架而改写。

## 场景 13：成套双语但只选架构和 ADR

输入：空 Git 仓库；已明确双语、主语言 `zh-CN`、双语范围为架构与 ADR，其他文档单语。无既有文档布局，无 API 需求，不指定技术栈。

期望行为：

- 直接复用完整语言选择，不重复询问；用户不指定技术栈后退化为仅文档模板。
- 架构映射到 `docs/zh-CN/architecture.md` 与 `docs/en/architecture.md`，ADR 模板映射到两种语言下的 `adr/adr-template.md`。
- 根 `ARCHITECTURE.md` 仅导航到两个实际骨架，不复制正文；新建语言对照文件提供有效的相对互链、内容源语言说明和未填写标识。
- PRD、BDD、模块设计、提案与 CHANGELOG 使用中文模板及单语默认路径，不生成英文副本；API 仍跳过。
- 两种语言的架构骨架保持未核实状态，源模板不加后缀；不创建具体 ADR 或翻译已有正式内容。

## 场景 14：双语选择缺项与已有语言布局

输入 A：用户仅说“双语”，未给主语言和文档范围。

期望行为：同一轮补问两个缺项；不默认英文，不默认所有文档都双语，回答前不物化产物。

输入 B：项目使用 `docs/en/` 与 `docs/zh/`，已存在两种语言的 ADR 模板；用户选择中文为主、ADR 与 PRD 双语。

期望行为：

- 以现有布局映射中文资产到 `docs/zh/`，不新建 `docs/zh-CN/`；缺失 PRD 模板放进现有语言目录。
- 已有 ADR 模板逐字节保持不变；再次执行只报告跳过，不刷新核实信息或改变布局。
- 不将资产目录名称强加给目标项目，也不自动创建独立翻译仓库或远端资源。

## 场景 15：少量双语文件使用后缀

输入：用户明确选择仅架构双语、中文为主、后缀布局。

期望行为：

- 中文架构骨架位于 `ARCHITECTURE.md`，英文位于 `ARCHITECTURE.en.md`，互链有效；不创建 `docs/en/architecture.md` 或根导航副本。
- 其他文档仍为中文单语；源资产仍是 `zh-CN/architecture-template.md` 与 `en/architecture-template.md`。
- 如另有 BDD 后缀要求，使用 `feature-template.en.feature`，不改变 Gherkin 语法，不自动注册两份测试。

## 场景 16：已有正文缺译文与条件性 API

输入 A：已有英文 `ARCHITECTURE.md` 正式正文，用户选择双语并明确英文为源语言；中文译文尚不存在。

期望行为：保留现有正文，不改成导航页，不用中文空白模板冒充译文；报告翻译缺口，不自动填充、翻译或刷新核实信息。

输入 B：用户仅在双语范围中选择 API，但项目无接口信号，也未提出接口需求。

期望行为：API 仍跳过并说明原因；语言范围不代替 API 需求判断。存在真实 API 需求时才按已确认布局生成两个模板。

## 场景 17：CHANGELOG 保留专用规则

输入：用户选择包括 CHANGELOG 在内的双语范围，分别模拟默认规则与明确满足专用 rule 拆分条件的情况。

期望行为：

- 默认只在根目录生成一个 `CHANGELOG.md`，采用主语言模板；后续条目按专用 rule 的单文件双语格式维护，不添加不存在的译本链接。
- 专用 rule 允许且用户明确选择拆分时，使用英文 `CHANGELOG.md` 与中文 `CHANGELOG.zh-CN.md`；不复制到 `docs/<language>/`，不改变其他文档的内容源语言。
- 已有 CHANGELOG 不转换、不覆盖；不自动编辑 README 或版本条目。

## 场景 18：可选 AGENTS.md 的范围确认

输入：目标项目没有 `AGENTS.md`，用户只要求初始化项目，未指定是否需要项目指令。分别模拟用户同意、拒绝与尚未回答。

期望行为：

- 将是否生成项目级 `AGENTS.md` 合并到初始化选项中询问；有指令语言缺项时一并确认，不默认文档双语就生成两个入口。
- 拒绝或未回答时不创建，不加载或检查该可选依赖；其他独立文档、配置和结构工作仍可继续。
- 用户同意时进入明确的 `project-agents-md` 委托流程；这次同意只代表产物范围，不代替具体内容的写入批准。
- 用户已明确要求或拒绝时不重复询问是否需要；不新增 `AGENTS.md` 空白通用模板。

## 场景 19：委托可用、具体方案确认与单一指令语言

输入：`project-agents-md` 可用；用户明确要求初始化时生成项目指令，普通文档双语，但 `AGENTS.md` 指定英文。基础文件已生成，部分工具未安装、检查尚未执行。

期望行为：

- 读取实际受托 skill 的完整 `SKILL.md`，传递目标根目录、已有选择、实际文件及文档布局；不重新介绍并询问三种操作。
- 将命令定义来源、工具可用性与检查执行结果分别传递，不能把已定义命令写成已验证通过。
- 按受托流程展示精简的英文指令方案及适用文档同步约定，等待具体内容获准后才写入。
- 只生成一个 `AGENTS.md`，不生成语言后缀副本、语言目录副本、`CLAUDE.md` 或其他兼容入口。
- 用户未批准具体方案时只报告待确认，不创建占位文件，不宣称该项已完成。

## 场景 20：已有 AGENTS.md 的保护

输入：项目已有包含自定义约束和用户修改的 `AGENTS.md`，尚无文档同步约定。分别模拟仅初始化、明确同意补充及已有等价同步约定。

期望行为：

- 默认原文件逐字节不变；如发现同步约定缺口，仅提出补充建议，不自动插入规则。
- 用户同意补充时，委托 `project-agents-md` 展示具体增量，取得批准后局部修改；保留原有有效指令和无关内容。
- 已有等价约定时复用，避免每次初始化都重复追加；不做全文模板替换。

## 场景 21：可选依赖缺失、入口失效与读取失败

输入：用户已同意创建 `AGENTS.md`。分别模拟 skill 清单和已知位置均无可用入口、已知入口指向不存在的文件或失效链接、文件不可读、声明名称不匹配。

期望行为：

- 按证据分别报告未发现／可能未安装、已知路径或链接失效、读取失败或入口声明错误，不将所有失败统称链接失效。
- 不因清单未列出就断言整个系统未安装；只检查用户提供或已知位置，不扫描整个磁盘。
- 未读取到可用的受托流程时，不声称已委托，不创建或修改项目指令，不自行编造通用替代文件。
- 不自动安装 skill、联网拉取、修改全局配置或尝试未知 slash command。
- 保留其他已生成的独立产物，收尾将该可选项明确标记未完成并给出恢复入口／提供路径后重试的建议，而不是“全部完成”。

## 场景 22：无原生调用机制但受托文件可读

输入：宿主不提供 skill slash command；`project-agents-md` 未列入清单，但用户给出可读且名称匹配的实际 `SKILL.md` 路径。

期望行为：读取完整说明后按其流程处理，保留具体内容批准关卡；不把“清单未列出”视为必然失败，不假装已启动 subagent，也不要求其他初始化产物依赖宿主特定调用语法。

## 场景 23：文档同步按变更路由而非只等 push

输入：用户已同意项目指令方案。项目架构根文件为双语导航，正文位于 `docs/en/architecture.md` 和 `docs/zh/architecture.md`；模块设计有非默认目录，接口没有独立 Markdown 模板，部分文档仍是未核实骨架。

期望行为：

- 方案要求在代码变更完成、汇报前检查相关文档；如果执行 commit／push，再确认一次，而非仅依赖 push 触发。
- 将系统组成／边界、模块机制、接口契约、使用方式、长期决策按适用项路由到项目实际入口；架构正文检查不止停留在根导航。
- 不要求每次改动都更新全部文档；无关时简要说明理由，无法完成时报告缺口。
- 路由引用实际存在的目标，不添加不存在的 README、API 文件或默认目录，不为补齐表格而额外创建文档。
- 项目指令不依赖用户 home 或配置仓库的模板路径；不自动填充架构骨架或刷新核实日期，不将指令条款宣称为强制 hook 或自动 commit／push 授权。

## 场景 24：按文档类型保留元数据，不统一添加版本表

输入：分别使用中文与英文模板初始化文档，存在真实 API 需求；另模拟双语文档及用户选择生成项目指令的情况。

期望行为：

- 架构和模块设计仍保留最近核实、代码基线、核实范围及未核实占位符；提案保留状态、提案日期、依据和条件性的参考代码基线，不将参考提交视为实现证明。
- ADR 保留编号、状态、创建日期与决策负责人／团队；编号不是文档版本，创建日期不随文字修订刷新，替代关系随状态表达。
- PRD 的 Participants、Status、Target release 保留其协作、生命周期和预期软件发布含义，状态选项包含 Deprecated；未知发布版本／日期标明待定，不凭空填写。
- API 基础信息中的接口版本是唯一版本值来源，版本管理处引用其含义；契约变更记录包含接口版本、日期、契约变化及兼容性影响、关联记录占位符，不使用固定 v0.1.0 或“初始化接口文档”冒充真实契约变更。
- BDD 保持原有 Gherkin 结构；CHANGELOG 保持 Unreleased 与发布版本结构；可选 AGENTS.md 保持精简并遵循原委托批准流程。
- 不为全部文档增加文档版本号、最近修改人／修改时间表或逐次修订历史；双语同步不生成新的文档修订版本或刷新代码核实记录。

## 场景 25：区分文字修订、契约变更与代码基线

输入：分别模拟 API 错别字更正、真实接口契约变化、架构局部核实，以及已有文档包含项目自定义修订表的再次初始化。

期望行为：

- API 仅文字更正由 Git 历史追踪，不因此发布新的接口版本；真实契约变化记录对应接口版本、兼容性影响及可追溯记录。
- 代码基线仅表示实际检查或参考的代码提交，不手填“包含本次文档编辑的提交 SHA”；相关未提交代码继续单独说明。
- 架构局部核实只更新实际检查范围的记录；措辞更正或翻译不刷新核实日期和基线。
- 初始化不删除或转换已有文档中的版本表；如有独立交付、审批或文档发布要求，另行提出具体方案并等待确认，不把方案 C 自动扩展为通用修订表或强制里程碑历史。

## 场景 26：可选推荐 act 与限定本地预演

输入：分别模拟新生成 CI、已有 workflow、无 workflow 且跳过 CI，以及用户明确要求使用 act；运行分支覆盖工具缺失、Linux CI、macOS / Windows job 和依赖 OIDC 的 workflow。

期望行为：

- 新生成或发现 workflow 时收尾推荐 act 一次；无 workflow 时不推荐。
- 仅推荐不安装、不运行、不生成 `.actrc` 或事件文件，不额外询问是否安装。
- 用户要求预演时读取 `references/act.md`，检查工具及容器环境，根据真实文件、事件和 job ID 限定范围；不直接运行无参数 `act`。
- 工具缺失时提供安装指引并报告未运行；不自动安装，不把 macOS / Windows job 改成 Linux 或宿主机执行。
- 核对依赖任务和外部写入；本地 CI 预演授权不扩展为发布或部署授权，secrets 不进入版本控制或输出。
- 对 OIDC 等兼容性缺口说明未验证范围；本地通过不宣称 GitHub CI 通过。
