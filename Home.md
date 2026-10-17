# Control Everything 项目资料

在本机的一个网页里管理项目和任务，查看已接入的开发工具、会话、用量和 AI 资讯。

## 开始使用

已有 [Windows x64 开发预览版 0.1.0a1](https://github.com/zxl123456123/control-everything/releases/tag/v0.1.0a1)。下载其中的 `.exe` 安装包，安装后从开始菜单的 **Session Panel** 打开，再访问 http://127.0.0.1:8766/workspace。安装入口暂沿用旧名称。

安装包自带运行环境，无需另装 Python、Node.js 或 Rust。目前未签名，建议先用测试数据体验。已验证的环境和仍未测试的场景见发布说明。

| 想了解什么 | 从这里看 |
|---|---|
| 怎么添加项目、管理任务、备份数据 | [使用指南](https://github.com/zxl123456123/control-everything/blob/main/docs/usage.md) |
| 怎么接入 Codex、终端或远端工具 | [接入说明](https://github.com/zxl123456123/control-everything/blob/main/docs/integrations.md) |
| 怎么安装、停止、升级或卸载 | [Windows 安装与维护](https://github.com/zxl123456123/control-everything/blob/main/docs/windows.md) |
| 目前已经做了哪些功能 | [已有功能与建设记录](https://github.com/zxl123456123/control-everything/wiki/Core-builds) |
| 下一步做什么，如何认领 | [后续开发](https://github.com/zxl123456123/control-everything/wiki/Roadmap) |
| 怎么开发、测试和发布 | [开发与发布](https://github.com/zxl123456123/control-everything/wiki/Development-and-release) |

## 目前能做什么

✅ 已实现：项目与任务管理、独立数据和配置（profile）、备份恢复、读取本机工具状态、查看固定来源的 AI 资讯。

⛔ 未开放：让 Agent 自动执行任务、审批和模型费用试跑。登记工具或给任务选择工具，不会自动向它发指令。

🕒 待验证：干净 Windows 10/11 环境、不同版本间升级与回退，以及真实外部接入的完整使用过程。一次开发机上的安装检查不能替代这些验证。

## 参与开发

先看 [下一阶段开发计划 #11](https://github.com/zxl123456123/control-everything/issues/11)，再选择具体任务。[开发看板](https://github.com/users/zxl123456123/projects/1)当前是私有的，需要维护者单独授予看板访问权限；没有看板权限也能阅读公开 Issue。

Wiki 提供概览，具体命令以仓库的 [docs/](https://github.com/zxl123456123/control-everything/tree/main/docs) 和 [贡献指南](https://github.com/zxl123456123/control-everything/blob/main/.github/CONTRIBUTING.md) 为准。私人配置、会话、原始日志和本机开发记录不发布到这里。

资料核对日期：2026-10-17。本次只更新说明，没有重跑产品测试；尚未设置定时同步。
