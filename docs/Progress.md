# 开发进度

[项目首页](../README.md) · [实施计划](ImplementationPlan.md) · [任务总表](tasks/TaskIndex.md)

## 2026-12-18 · Phase 00.5

| 项目 | 状态 | 证据或下一步 |
|---|---|---|
| 00 需求与架构 | 已形成文档 | [PRD](PRD.md) 覆盖 FR-01～FR-09 和 AC-01～AC-13。验收条件尚待软件实现 |
| 技术与协作决策 | 已确认 | [技术选择](TechStack.md)、[工程结构](ProjectStructure.md)、[编码规范](CodingStandards.md)、[协作流程](AgentWorkflow.md) |
| 01 开发准备 | 说明已编写 | [详细设计](design/Phase01-TCP.md)、三张任务卡、[测试计划](tests/TestPlan.md)和 [12 组边界输入](tests/BoundaryCases.md) |
| 教学 | 可预习 | [第一课](learning/01-TCP-Basics.md)和[第二课](learning/02-Async-Programming.md)均为预测示例，未进行运行时验证 |
| 本地 Git | 已连接 | main 跟踪 origin/main，保留远程初始 MIT 许可证。各阶段按单提交合入 |
| 编译环境 | 待准备 | PowerShell 7 可用，检测到 ZCode 和 VS Code。检查时 `dotnet --list-sdks` 无输出，尚未验证编译与断点 |
| TASK-001～003 | 未启动 | 无工程、无构建或测试结果。TCP、虚拟串口和真实设备均未实测 |

## 进入下一次实验

准备好 .NET 10 SDK 后，先核对当前目录选中的 SDK。由主 Agent 准备阶段工作分支，先进行 01A。目标是观察一条成功往返和一次半帧断开。只在取得实际证据后更新本表。

后续记录以日期、任务编号、版本、执行条件、实际结果和遗留问题为单位。公开记录仅含合成输入和去敏结论。
