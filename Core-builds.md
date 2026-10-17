# 核心建设记录

核对日期：2026-10-17。以下是历史代码交付记录，不是本轮重新运行全部功能的验收报告。“已合入”与“已发布安装包”分开判断。

| 建设 | 用户得到什么 | 公开证据 | 当前结论 |
|---|---|---|---|
| 项目工作台与独立配置 | 管理项目、人工进度和任务；每位使用者保留自己的 profile 和接入配置 | [基础交付](https://github.com/zxl123456123/control-everything/commit/94d29e1)、[PR #1](https://github.com/zxl123456123/control-everything/pull/1) | ✅ 代码已合入 |
| 统一任务与显式迁移 | 任务和关联管理统一，旧库通过明确入口迁移并保留备份 | [任务迁移](https://github.com/zxl123456123/control-everything/commit/aa6febd) | ✅ 代码已合入；真实数据迁移需单独验收 |
| 本机工具登记与观察 | 登记工具、观察进程资源，核验后尝试返回窗口 | [工具登记](https://github.com/zxl123456123/control-everything/commit/23c0000)、[PR #2](https://github.com/zxl123456123/control-everything/pull/2) | ✅ 代码已合入；窗口切换受 Windows 与宿主能力限制 |
| 每日 AI 资讯 | 查看固定来源文章、摘要、时间和缓存状态 | [资讯建设](https://github.com/zxl123456123/control-everything/commit/8112e01)、[当前前端](https://github.com/zxl123456123/control-everything/blob/e151955cbba62ebe5a5694c096080e3136582438/web/workspace/news.ts) | ✅ 代码已合入；不代表全网检索或 AI 生成简报 |
| 模块边界与检查 | 让多人修改有清楚的目录职责，减少反向依赖 | [PR #4](https://github.com/zxl123456123/control-everything/pull/4)、[当前规则](https://github.com/zxl123456123/control-everything/blob/main/tools/architecture/importlinter.ini) | ✅ 已有目录检查和导入约束 |
| Python 包与命名整理 | 通过 wheel 交付后端和页面资源，源码统一使用 control_everything | [PR #5](https://github.com/zxl123456123/control-everything/pull/5)、[包名调整](https://github.com/zxl123456123/control-everything/commit/2cad9ef)、[目录整理](https://github.com/zxl123456123/control-everything/commit/e151955) | ✅ 代码已合入；最新整理尚无远端检查记录 |
| Windows 安装构建 | 组合私有运行时、原生观察组件和安装器，管理升级与卸载 | [PR #6](https://github.com/zxl123456123/control-everything/pull/6)、[安装说明](https://github.com/zxl123456123/control-everything/blob/main/guide/windows.md) | ✅ 构建代码已合入；⛔ 尚无 Release 或发布工作流运行记录 |
| 产品首页与公开指南 | 首页介绍产品，使用、接入、安装资料各有入口 | [PR #7](https://github.com/zxl123456123/control-everything/pull/7)、[当前指南](https://github.com/zxl123456123/control-everything/tree/main/guide) | ✅ 文档已合入 |

## 证据如何使用

[最近一次成功的 repository-checks](https://github.com/zxl123456123/control-everything/actions/runs/39032735637) 对应旧提交 f8bdc6a，windows-tests、architecture-boundaries、new-content-checks 成功，release-readiness 跳过。它不能替代后续包名和目录迁移的检查。

[一次历史失败](https://github.com/zxl123456123/control-everything/actions/runs/39026933018) 的 windows-tests 在 Python 测试步骤失败；后续其他提交已有成功记录。这里保留失败事实，不将全部历史描述成一次通过。

任务卡的“已完成”只针对标题所说的历史代码交付；发布、真实环境验证及后续体验改进另有待办。
