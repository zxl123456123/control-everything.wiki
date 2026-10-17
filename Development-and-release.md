# 开发与发布

核对日期：2026-10-17，基线 [e151955](https://github.com/zxl123456123/control-everything/commit/e151955cbba62ebe5a5694c096080e3136582438)。

## Actions 里有什么

| 工作流 | 用途 | 触发方式 | 本次核对结果 |
|---|---|---|---|
| [repository-checks](https://github.com/zxl123456123/control-everything/actions/workflows/ci.yml) | 测试、构建、目录与依赖检查、敏感内容检查 | 手动运行 | 旧提交有成功与失败记录；基线 e151955 的 check-runs 为 0 |
| [windows-technical-prerelease](https://github.com/zxl123456123/control-everything/actions/workflows/release.yml) | 构建、安装验收，再发布 Windows 技术预发布 | 手动输入已合入 main 的完整提交 SHA | 已配置；查询未见运行记录，Release 列表为空 |

当前日常提交不会自动触发这两套工作流。它们没有被作为当前快速开发阶段 main 的必过门槛；本页不改动这一政策。

### repository-checks 的四项工作

- **windows-tests**：TypeScript 生成物检查、Python 包构建、Rust 检查及构建、Python 与前端测试。
- **architecture-boundaries**：文件归属、Python 导入方向和隔离验证。
- **new-content-checks**：对所选提交与第一父提交之间的新增内容做隐私与秘密检查。
- **release-readiness**：检查当前全部跟踪文件的发布候选范围。旧自动运行记录中这项被跳过；目前手动触发时会执行。

最近一次[成功运行](https://github.com/zxl123456123/control-everything/actions/runs/39032735637)只证明 f8bdc6a 的前三项成功，不能声称完整候选扫描或当前 main 全部通过。

### 发布链路已经写好，但尚未证明全流程跑通

发布前核对目标提交已合入 main，并具有同一 SHA 的三项成功检查。然后构建 wheel、原生组件和 Windows 安装器，运行安装产品验收，输出固定公开文件及校验摘要；发布 job 才具有写入 Release 的权限。

因此，下一次正式尝试应先对选定 main 提交手动运行 repository-checks，处理失败后再决定是否启动发布。**本轮没有触发构建、安装或发布，也没有新建 tag。**

安装器和观察程序目前未签名；托管 runner 的受控环境不等于完整的干净 Windows 10/11、两版本升级回退和真实外部接入矩阵。具体范围见[安装维护指南](https://github.com/zxl123456123/control-everything/blob/main/guide/windows.md)。

## 提需求和说明改动

需求说明场景、期望行为和验收；PR 说明为什么改、实际改动、实际验证及遗留。模板变更在 [PR #8](https://github.com/zxl123456123/control-everything/pull/8)，是否生效以该 PR 的合并状态为准。

完整开发命令以[贡献指南](https://github.com/zxl123456123/control-everything/blob/main/.github/CONTRIBUTING.md)为准。当前生产包是 `src/control_everything`，开发脚本位于 `tools/scripts`，公开示例位于 `guide/examples`。

## 这次资料整理的限制

这是基于代码、文档、Git 历史和 GitHub API 的核对。本轮没有重跑产品全套测试，不把文档核对算作运行验收。未来定时整理或自动发布需要另行约定；目前没有设置。
