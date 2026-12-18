# 技术选择与开发环境

[项目首页](../README.md) · [阶段进度](Progress.md) · [协作流程](AgentWorkflow.md)

## 已确认的选择

| 领域 | 选择 | 何时引入及理由 |
|---|---|---|
| 工作方式 | 个人学习与工程实践并行。ZCode 为主要 AI 编码工具，VS Code 用于编辑、断点调试和检查差异 | 每次先理解一条链路，再由 Agent 实现并讲解。文档和任务卡可直接交给不同工具使用 |
| 平台 | Windows、PowerShell 7、C#、.NET 10 LTS | 控制台和纯逻辑项目以 `net10.0` 为目标。只有桌面项目使用 `net10.0-windows` |
| 网络与串口 | System.Net.Sockets、System.IO.Ports | 01 使用 TcpListener、TcpClient、NetworkStream。02 确认可用端口后再引入串口依赖 |
| 异步 | async/await、CancellationToken | 通过单个读取入口协调收发。超时、用户取消、正常结束和通信异常分别记录 |
| 桌面端 | WPF、MVVM、CommunityToolkit.Mvvm | 03 引入，采用现代工业软件布局，连接状态和单位保持可见。先用内置控件，曲线库到 08 再评估 |
| 测试 | xUnit、可控字节流、MockTransport、本机进程 | 核心逻辑先写失败测试。UI 通过可运行原型和手工路径验证。串口实测独立记录 |
| 数据 | System.Text.Json、CSV、简单日志接口 | 先保留原始字节证据。10 再处理配置、文件失败和导出。首版不引入数据库或云端服务 |

## 编码前自检

在项目根目录打开 PowerShell 7。以下命令只读取环境信息，可在没有工程文件时运行。

```powershell
$PSVersionTable.PSVersion
Get-Location
git --version
git status --short --branch
dotnet --list-sdks
dotnet --list-runtimes
```

1. 核对目录和目标分支。初次准备时检查 `main`，开发时应在已分配的阶段或任务分支。
2. SDK 列表至少应有一条 `10.0.xxx`。仅有运行时不能编译工程。若列表为空，先完成 [Windows 版 .NET 10 SDK 准备](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)，重新打开终端并复查。
3. 运行 `dotnet --version` 检查当前目录选中的 SDK。若同时装有多个主版本，创建工程前确定实际可用的 10.0 SDK 和补丁策略，再决定是否提交 `global.json`。
4. VS Code 负责调试时，确认可用的 C# 调试扩展能命中断点。ZCode 中明确打开仓库根目录并手动提供任务卡路径，不假定工具自动载入全部规则。

## 可延后的选择

- 阶段 01 仅需标准库和测试依赖。新增 NuGet 包时记录用途、版本、授权、可替代方案和测试影响。SDK、目标框架和 NuGet 包版本分别记录。
- 现场设备的超时、指令含义、量程与重试规则要按型号手册验证。教学参数不得作为生产判定标准。
- 自动化流水线、第三方图表库、插件系统待出现实际需求后再评估。驱动安装和真实设备接入不属于本阶段。

参考 [Microsoft .NET 支持周期](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)。
