# OptiLink

OptiLink 是一个工业设备通信学习项目。计划在同一台 Windows 电脑上运行两个程序，用上位机向虚拟双通道光功率计发送指令，再从原始字节追踪到功率读数、分光比和异常记录。

**当前进度 · Phase 00.5**　需求、设计、开发任务和前两课已整理。仓库尚无可运行程序。下一步是确认 .NET 10 SDK 可用，按 [01A 实验](docs/ImplementationPlan.md) 运行第一对控制台程序。

## 从哪开始

| 想做什么 | 先读 | 读完应能回答 |
|---|---|---|
| 理解第一次通信 | [TCP 的六个字节](docs/learning/01-TCP-Basics.md) | 一次发送为什么可能分几次收到？ |
| 理解停止与退出 | [异步等待和取消](docs/learning/02-Async-Programming.md) | 点击停止后，怎么知道后台任务确实结束了？ |
| 准备实现 | [技术选型](docs/TechStack.md) · [工程结构](docs/ProjectStructure.md) · [阶段设计](docs/design/Phase01-TCP.md) | 服务端和客户端要共同遵守什么约定？ |
| 分配 ZCode 任务 | [协作流程](docs/AgentWorkflow.md) · [任务总表](docs/tasks/TaskIndex.md) · [编码规范](docs/CodingStandards.md) | 每个任务能修改哪些文件，交付什么证据？ |
| 核对结果 | [测试计划](docs/tests/TestPlan.md) · [边界用例](docs/tests/BoundaryCases.md) · [进度](docs/Progress.md) | 哪些结论已实测，哪些只完成了设计？ |

## 第一条通信链路

```text
客户端                                  服务端
                                        监听 127.0.0.1:5000
连接 ──────────────────────────────────→ 接入一个对端
PING + CRLF ─────── 6 字节 ────────────→ 收满并核对
核对回复 ←───────── 6 字节 ───────────── PONG + CRLF
```

实验 01A 先固定每条消息为 6 字节。01B 增加服务端主动发送，01C 练习取消和失败。后续才加入可变长度的仪器命令、虚拟串口、WPF 界面和故障恢复。学习路线见[实施计划](docs/ImplementationPlan.md)。

## 业务演示目标

在同一轮里依次读取两个通道。若 A 为 0.5 mW、B 为 0.5 mW，两路各占 50%。若 B 超时，保留 A，B 的数值和两路比例留空。日志要能说明失败发生在哪一轮、哪个通道。参见[产品需求](docs/PRD.md)和[总体架构](docs/Architecture.md)。

仓库只使用自定义教学协议和可公开的合成样本。不要提交现场报文、设备标识、生产数据或本机凭据。协作前阅读 [AGENTS.md](AGENTS.md)。项目采用 [MIT 许可证](LICENSE)。
