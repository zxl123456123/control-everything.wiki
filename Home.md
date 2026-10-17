# Control Everything 项目资料

这是一款 Windows 本地多 Agent 工作台，把项目、任务、进度、工具观察和 AI 资讯放在同一个入口，方便人掌握开发现场。

本页按 2026-10-17 的公开仓库整理；代码核对基线为 [e151955](https://github.com/zxl123456123/control-everything/commit/e151955cbba62ebe5a5694c096080e3136582438)。功能“已实现”表示代码已合入，具体设备、安装版和外部接入仍需各自验收。

## 从哪里开始

- [使用指南](https://github.com/zxl123456123/control-everything/blob/main/guide/usage.md)：源码启动、项目与任务、资讯、工具观察、备份恢复。
- [可选接入](https://github.com/zxl123456123/control-everything/blob/main/guide/integrations.md)：Codex、SSH、终端和本机工具。
- [Windows 安装与维护](https://github.com/zxl123456123/control-everything/blob/main/guide/windows.md)：构建、安装、升级与验收约定。**核对时尚无公开 Release，不能据此假设安装器已可下载。**
- [核心建设记录](https://github.com/zxl123456123/control-everything/wiki/Core-builds)：已合入的主要能力及证据。
- [开发与发布](https://github.com/zxl123456123/control-everything/wiki/Development-and-release)：Actions 做什么、哪些实际跑过。
- [后续方向](https://github.com/zxl123456123/control-everything/wiki/Roadmap)：待讨论需求和验收边界。
- [开发看板](https://github.com/users/zxl123456123/projects/1)：需要看板访问权限；看板当前为私有。
- [参与开发](https://github.com/zxl123456123/control-everything/blob/main/.github/CONTRIBUTING.md)：环境、目录和验证要求。

## 当前边界

✅ 已实现：本地项目和任务管理、profile 隔离、备份恢复、本机只读观察、固定来源 AI 资讯、Python 包及 Windows 安装构建代码。

⛔ 当前不开放：Agent 执行、审批和模型费用试跑。不要把仓库里保留的历史代码当成已开放产品能力。

🕒 尚待验证或讨论：首个 Windows 技术预发布、完整干净机器与两版本升级回退验收、资讯卡片体验改进。

## 资料如何维护

Wiki 提供中文概览和决策背景，操作细节以仓库中的 `guide/` 和贡献指南为准，避免复制两份长文档。每次整理注明基线、日期、证据和未验证项。本轮是一次性整理，未设置定时任务或自动同步工作流。

本机 ignored `docs/` 的开发记录、私人路径、配置、会话和原始日志不搬到公开 Wiki。
