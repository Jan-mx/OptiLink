# 工程结构和依赖方向

[总体架构](Architecture.md) · [任务总表](tasks/TaskIndex.md)

## 从实验演进到应用

仓库目前包含项目约定和文档。以下目录是创建相应功能时的目标位置。第一阶段只建立两个控制台工程与必要测试，避免为空模块提前引入跨工程依赖。

| 路径 | 创建时机 | 归属 |
|---|---|---|
| `experiments/TcpServer/` | 01 | 服务端角色、接入与应答 |
| `experiments/TcpClient/` | 01 | 客户端角色、请求与接收 |
| `tests/OptiLink.IntegrationTests/` | 01 | 从外部启动两个进程并验证输入、输出与退出 |
| `src/OptiLink.Desktop/` | 03 | WPF 页面、ViewModel、启动时组装依赖 |
| `src/OptiLink.Core/` | 04 起按需提取 | 传输与设备接口、读数模型、可独立测试的计算逻辑 |
| `src/OptiLink.Transport/` | 04 | TCP、串口、Mock 适配器 |
| `src/OptiLink.Protocol/` | 05 | 分帧、编码、当前请求与响应的匹配 |
| `src/OptiLink.Devices/` 和 `src/OptiLink.Simulator/` | 06 | 分别负责上位机的驱动和独立运行的仪器模拟器 |
| `src/OptiLink.Application/` | 07 | 初始化、采集调度、启停、轮次和恢复流程 |
| `src/OptiLink.Infrastructure/` | 10 或出现第二种存储需求时 | 本地日志、配置和 CSV |
| `tests/OptiLink.<模块>.Tests/` | 与对应模块同步 | 只依赖本模块公开契约，测试输入使用合成数据 |

## 依赖检查

- 约定箭头表示编译依赖。`Application → Core`，`Transport → Core`，`Protocol → Core`，`Devices → Protocol + Core`。驱动通过 Core 中的抽象接收数据，不创建具体串口。
- Desktop 在程序启动时连接应用和具体实现。ViewModel 只调用应用层。Core 不引用 WPF、传输实现、文件组件或模拟器。
- Simulator 是另一个进程。可复用字节传输工具，独立实现命令响应。测试保留手工计算的固定样本，避免两端共享错误而一起通过。
- 实验可保留为教学样本。迁移时先用测试锁定行为，再提取公共代码，不能让正式产品反向依赖实验程序。

**一次评审练习**　把 TCP 换成 Mock，读取通道一的业务步骤是否需要改动？如果采集服务里还存在对 TcpClient 的直接调用，应检查职责划分。
