# 阶段 01 任务总表

[技术准备](../TechStack.md) · [共同约定](../design/Phase01-TCP.md) · [验证顺序](../tests/TestPlan.md) · [进度](../Progress.md)

**入口条件**　执行人能选中 .NET 10 SDK，工作区归属清楚，双方读过共同约定。此处任务卡是开发说明，当前均未启动。

| 任务 | 允许写入 | 可独立开始的工作 | 集成依赖 |
|---|---|---|---|
| [TASK-001 服务端](TASK-001-TcpServer.md) | `experiments/TcpServer/` | 用合成客户端验证收到 PING 和提前结束 | 与 002 对接 |
| [TASK-002 客户端](TASK-002-TcpClient.md) | `experiments/TcpClient/` | 用合成服务端验证 PONG、残片和拒绝连接 | 与 001 对接 |
| [TASK-003 进程测试](TASK-003-IntegrationTest.md) | `tests/OptiLink.IntegrationTests/` | 编写测试对端、断言和超时清理，先证明能发现错误 | 双进程用例需要 001、002 |

## 交付批次

1. **01A**　先完成三张卡的 basic 路径。验证 6 字节往返、截断和错误内容。主 Agent 核对两个进程的原始字节与退出码。
2. **01B**　再开启 push。测试将 PONG 和 INFO 合并写入、按指定位置拆开，确认累计计数和顺序。
3. **01C**　最后覆盖参数、超时、取消和释放。回归 01A 与 01B，完成教学复盘。三个批次只形成一次阶段合并。

所有任务只能读取其他角色的成果。对共用文档、解决方案或包版本的变更交由主 Agent 合入。工作流和阶段单提交要求见[协作流程](../AgentWorkflow.md)。
