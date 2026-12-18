# 验证计划

[产品验收表](../PRD.md) · [阶段设计](../design/Phase01-TCP.md) · [边界用例](BoundaryCases.md)

## 测试顺序

1. 用已知错误输入验证断言会失败。编译失败、对端未启动等环境问题不能代替业务断言失败。
2. 用可控字节流指定每次可读的字节数。用独立合成对端验证单个真实进程，再运行两个真实进程。记录测试层次。
3. 用 Windows 终端手工检查 Ctrl+C 与端口释放。无可用配对串口时只记录 TCP 和 Mock 结果。
4. 后续加入设备初始化、迟到响应、光学换算、长时间运行。业务验收继续引用 PRD 的 AC-03～AC-13，不在 01 提前声明通过。

## 工程建立后如何复测

以下命令均在项目根目录运行，需要已准备好的 .NET 10 SDK 和对应工程。先核对每一步退出码为 0，失败时先定位原因。

```powershell
dotnet build experiments/TcpServer/TcpServer.csproj
dotnet build experiments/TcpClient/TcpClient.csproj
dotnet test tests/OptiLink.IntegrationTests/OptiLink.IntegrationTests.csproj
```

手动回环时先运行终端 A，看到 LISTENING 后才执行终端 B。01A 双方改用 `basic`，01B 再用以下 `push` 参数。

```powershell
# 终端 A
dotnet run --no-build --project experiments/TcpServer/TcpServer.csproj -- --port 5000 --mode push
```

```powershell
# 终端 B
dotnet run --no-build --project experiments/TcpClient/TcpClient.csproj -- --port 5000 --mode push
```

两端结束后分别在原终端读取 `$LASTEXITCODE`。若服务端仅在等候接入，01C 用 Ctrl+C 退出。测试看门狗可设为每个已构建的进程 15 秒，超过即失败并清理。该预算与业务读写的 3000 ms 分开计时。

## 验收与证据

| 结论 | 最小证据 | 范围 |
|---|---|---|
| 01A 往返成功 | 双方退出码 0，各 6/6，逐字节核对通过，B01～B04 与 B09 记录齐全 | AC-01 的请求应答部分 |
| 01B 主动发送成功 | B05 通过，客户端 6/12、服务端 12/6。B06 能检测缺少 INFO | 补齐 AC-01 |
| 01C 可取消且可恢复 | B07～B12 记录、一次主动取消和随后重新启动成功 | AC-02 控制台部分。UI 重复连接到 03 验证 |

每条记录保存日期、版本、用例编号、环境、输入、预期、实际、退出码、判定、未验证项。状态只用通过、失败、未验证和不适用，后两种写明原因。稳定性回归时复用固定错误输入。只有合成日志摘要可进入公开文档。
