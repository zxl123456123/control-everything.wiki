# 后续开发

下一阶段先改善日常使用：第一次打开知道怎么开始，任务多了找得到，工具出问题看得懂，数据有办法备份。具体任务和验收要求见 [开发计划 #11](https://github.com/zxl123456123/control-everything/issues/11)。这是初步安排，尚未承诺发布日期。

| 方向 | 希望带来的变化 | 任务 |
|---|---|---|
| 新手引导 | 跟着提示添加项目、创建第一条任务，可跳过工具接入 | [#12](https://github.com/zxl123456123/control-everything/issues/12) |
| 任务管理 | 按名称搜索，补充目标、完成标准和卡住原因 | [#13](https://github.com/zxl123456123/control-everything/issues/13)、[#14](https://github.com/zxl123456123/control-everything/issues/14) |
| 故障指引 | 分清未配置、旧数据和失败，知道下一步怎么处理 | [#15](https://github.com/zxl123456123/control-everything/issues/15) |
| 备份与恢复 | 找到手动备份入口，按说明恢复到新目录 | [#16](https://github.com/zxl123456123/control-everything/issues/16) |
| 资讯卡片 | 先看清标题、摘要、来源和时间，再展开采集详情 | [#9](https://github.com/zxl123456123/control-everything/issues/9) |
| 性能与安装测试 | 测出实际响应和资源使用，记录安装环境与限制 | [#10](https://github.com/zxl123456123/control-everything/issues/10)、[#17](https://github.com/zxl123456123/control-everything/issues/17)、[#18](https://github.com/zxl123456123/control-everything/issues/18) |
| 后端优化 | 减少重复查询，让慢来源少影响任务管理，更容易定位问题 | [#19](https://github.com/zxl123456123/control-everything/issues/19) |

资讯卡片需要同时考虑长标题、缺摘要、日期未知或异常、旧缓存、刷新失败、键盘操作和窄屏展示。真实来源和时间必须保留；这项任务只改展示，不新增资讯源、账号、推荐算法或模型简报。

## 怎么认领

在具体 Issue 留下负责人、准备改哪些模块、怎么验证，以及需要谁配合。由有权限的人设置 Assignee。一个任务有一位主负责人，多人改同一文件前先协调。

看板里“待开发”的任务可以认领后细化实现；“待整理”的任务先讨论方案。涉及数据格式、数据库锁、慢来源处理或服务退出的改动，先确认方案再改代码。任务详情中的验收条件仍需逐项满足。

进度以 [开发看板](https://github.com/users/zxl123456123/projects/1) 和 Issue 为准。看板是私有的，需要单独授权；公开 Issue 可以直接阅读。后端候选优化不全部作为下一版发布的前置条件，由维护者选择范围。

## 暂未安排

Agent 自动执行与审批、多人账户、云同步、自定义资讯源、模型简报、计费和自动更新尚未列入本阶段。已发布的预览版仍需补充真实环境验证，不能因已有下载就关闭安装测试任务。

更新日期：2026-10-17。本页只整理计划，没有实施上述功能，也没有设置定时同步。
