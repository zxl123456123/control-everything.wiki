# 开发与发布

开发环境、目录归属和测试命令见 [贡献指南](https://github.com/zxl123456123/control-everything/blob/main/.github/CONTRIBUTING.md)。当前按仓库约定执行本地检查；提交代码不会自动触发下面的 Actions。

## Actions 分别做什么

| 工作流 | 用途 | 怎么运行 |
|---|---|---|
| [repository-checks](https://github.com/zxl123456123/control-everything/actions/workflows/ci.yml) | 检查测试、构建、目录依赖及敏感内容 | 在 Actions 页面手动运行 |
| [windows-technical-prerelease](https://github.com/zxl123456123/control-everything/actions/workflows/release.yml) | 构建安装包、测试安装后的产品、发布 Windows 预览版 | 手动输入已合入 main 的完整提交编号（SHA） |

第一套工作流包含四项检查：

- `windows-tests`：TypeScript 生成物、Python 包、Rust 检查与构建，以及 Python 和前端测试。
- `architecture-boundaries`：文件放置位置、Python 模块依赖方向和隔离检查。
- `new-content-checks`：检查选定提交相对第一父提交新增的内容，防止私人资料或密钥进入仓库。
- `release-readiness`：检查全部已跟踪文件是否适合公开发布。当前手动运行时会执行；历史自动运行中曾跳过。

发布工作流先确认目标提交已合入 main，且同一提交的前三项检查成功，再构建、安装验收和发布。只有发布步骤有写入 Release 的权限；公开文件附校验摘要。

## 现在发布到哪一步了

[0.1.0a1 Windows 开发预览版](https://github.com/zxl123456123/control-everything/releases/tag/v0.1.0a1)已经发布，源码来自 `a540723d97892c80fb21ddfabd6c1be7e433c97b`。发布说明记录了当前 Windows x64 机器上的安装验证，包括不含开发工具的 PATH、两份独立数据、14 个网页资源、原生观察、备份恢复、维护阻止、同版本重装和卸载后保留数据。

安装器和原生组件尚未签名。干净 Win10/Win11、不同版本升级回退、真实 SSH/Agent/桌面返回及在线资讯的完整验收仍未完成。以 [发布说明](https://github.com/zxl123456123/control-everything/releases/tag/v0.1.0a1) 和 [安装指南](https://github.com/zxl123456123/control-everything/blob/main/docs/windows.md)列出的范围为准。

截至 2026-10-17，发布 Actions 的运行次数仍为 0。已有安装包不能证明这套自动发布流程跑通过。后续候选版本继续按 [#17](https://github.com/zxl123456123/control-everything/issues/17) 检查固定提交，按 [#18](https://github.com/zxl123456123/control-everything/issues/18) 验证安装和发布准备；由维护者选择版本并决定发布。

<details>
<summary>历史检查记录</summary>

[最近一次成功运行](https://github.com/zxl123456123/control-everything/actions/runs/39032735637)对应旧提交 `f8bdc6a`：前三项检查成功，`release-readiness` 跳过。它不能证明后续目录调整或当前 main 全部通过。

[历史失败运行](https://github.com/zxl123456123/control-everything/actions/runs/39026933018)曾在 Python 测试步骤失败，后续其他提交有成功记录。

早期 Wiki 核对 `e151955` 时，没有该提交的 check-runs，也没有公开 Release。后来发布了 0.1.0a1；早期结论仅作为历史记录。

</details>

## 怎样说明需求和改动

Issue 先写遇到什么问题、希望怎样使用、如何判断做好了。PR 写改动原因、实际变化、检查结果和未解决的问题。中文模板仍在 [PR #8](https://github.com/zxl123456123/control-everything/pull/8) 中，尚未合并。

生产 Python 包位于 `src/control_everything`，开发脚本位于 `tools/scripts`，公开示例位于 `docs/examples`。本次只核对资料，没有触发构建、安装或发布，也没有设置定时同步。
