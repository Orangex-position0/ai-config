# act 本地预演

仅在用户要求使用 `act` 本地预演 GitHub Actions 时读取并执行；主流程中的推荐不触发安装或运行。

## 检查与限定范围

1. 读取目标 workflow，确定事件、job ID、runner、依赖任务及所需变量和 secrets。优先用于 Linux CI；macOS / Windows job 不自动改成 Linux，也不自动切换为宿主机执行。
2. 检查 `act --version` 和容器环境是否可用；常见 Linux runner 使用 Docker 容器。工具或环境缺失时给出[官方安装指引](https://nektosact.com/installation/index.html)，报告未运行，不自动安装工具或修改 Docker 配置。
3. 根据实际 workflow 选择文件、事件和 job，先列出任务，再运行所选范围。所选 job 的依赖也可能执行；运行前核对该范围是否包含发布、部署或其他外部写入，不把本地 CI 预演扩展为发布授权。

以下占位符必须替换为实际值；事件和 job ID 从目标 workflow 读取，不默认使用 `push` 或 `test`：

```bash
act <event> -W <workflow-path> -l
act <event> -W <workflow-path> -j <job-id>
```

不直接执行无参数 `act`，避免运行默认事件下的全部 workflow。事件上下文不足时，按实际字段需求提供事件文件；不把伪造的事件数据当作真实平台验证。

## 环境与配置

- Runner 镜像的预装工具与 GitHub 托管 runner 不完全相同，首次运行可能需要下载镜像。镜像或架构不适配时说明原因，按实际需求选择，不默认写死镜像或 `linux/amd64`。
- 仅在用户需要持久化参数或事件上下文时创建 `.actrc` 或事件文件；保留既有配置。`.actrc` 不支持注释。
- 使用实际所需的变量和 secrets；通过交互输入、环境变量或受 Git 忽略的本地 secrets 文件传入，不将凭证写入版本控制或命令示例，不在汇报中输出其值。
- `concurrency`、`job.permissions`、部署 environment、OIDC 及部分 `github` 上下文存在兼容性限制；按目标 workflow 核对[官方兼容性说明](https://nektosact.com/not_supported.html)，不为使本地运行通过而削弱真实 CI 的权限或检查。

## 验证与汇报

记录实际命令、workflow / 事件 / job 范围及退出结果，区分通过、失败、环境受限和未运行。失败时区分项目检查失败与本地模拟环境差异，无法确定时明确说明。

`act` 通过仅表示所选范围的本地预演通过；GitHub Actions 状态仍以平台执行结果为准，未查询或未执行时标记未验证。

参考：[使用说明](https://nektosact.com/usage/index.html)、[Runner 与镜像](https://nektosact.com/usage/runners.html)。
