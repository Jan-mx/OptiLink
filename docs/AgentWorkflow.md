# ZCode 协作与阶段合并

[任务总表](tasks/TaskIndex.md) · [进度记录](Progress.md) · [测试计划](tests/TestPlan.md)

## 一次只给出一个能验收的任务

主 Agent 维护公共契约、任务分配、集成和教学。ZCode 中的开发会话分别实现服务端与客户端。测试会话从协议与验收用例独立推导预期。若只有一个可用会话，就按同样的任务卡串行推进。

在 ZCode 中打开项目根目录，显式附上 `AGENTS.md` 和任务卡。以下内容可直接用于服务端任务。开始编码的前提是用户已安排相应阶段、环境检查通过且工作分支已准备好。

> 只执行 docs/tasks/TASK-001-TcpServer.md 的 01A 部分。先读 AGENTS.md、docs/design/Phase01-TCP.md 和该任务引用的边界用例。先说明正常 PING 与只发送 PI 后断开的预期，再给出失败证据、最小实现和复测结果。仅修改任务允许的文件。若发现协议矛盾，记录冲突与影响，交由主 Agent 一次性修订。不要进入 01B，不要自行推送。交付时给出复现命令和一个断点练习。

## 协作顺序

1. 主 Agent 核对 SDK、工作区和阶段目标，统一两端的参数、报文、日志与退出码。公共工程文件、依赖、任务状态和跨模块设计由主 Agent 维护。
2. 测试会话先实现可独立运行的对端和断言，验证错误行为能触发失败。服务端与客户端按约定各自开发。任务目录互斥，若使用不同分支则用独立工作区，禁止在其他会话正在编辑时切换共享目录的分支。
3. 开发者先使用合成对端测试。集成时只给一个会话使用固定端口 5000。自动化测试可使用独立的回环端口，记录实际分配值。端口绑定失败时重新分配，不终止无关进程。
4. 集成人员将任务结果汇总到同一阶段分支，运行双进程测试，复核边界与退出行为。审查人员按需求举反例。未经验证的结论保留为未验证。
5. 更新进度与教学笔记，写明改动、证据、失败原因、恢复方式与一个自测题。阶段验收后才进入下一阶段。

## Git 约定 · 一个阶段只进入 main 一次

```text
main                 M0 ───────────────────────── M1
                       ╲                         ↑
阶段 feature/phase-01    S1 ─ S2 ─ S3 ─ 验收完成 ┘  Squash
```

M1 只有一个父提交 M0。S1、S2、S3 可留在开发分支或评审记录中，不成为 main 的祖先，提交正文也不复制子提交列表。阶段内若拆出多个任务分支，先汇集到阶段分支。不要让每个任务分别向 main 合入一次。

**两种方式二选一**

- GitHub 上以阶段分支向 main 发起一次 PR，选择 **Squash and merge**。手写单行标题，清空自动拼接的子提交正文。禁止把同一阶段再在本地合并一次。
- 本地由集成人员在干净且同步的 main 上执行下列示例。前提是阶段分支已存在、审查通过，并且当前操作已获授权。若快进失败、有冲突或测试未通过，先处理原因，不强推覆盖远程记录。

```powershell
git fetch origin
git switch main
git merge --ff-only origin/main
$before = git rev-parse HEAD
git merge --squash feature/phase-01
git diff --cached --stat
git diff --cached --check
```

检查全部暂存差异，复测实际待提交的内容，确认无凭据、敏感日志或生成物。通过后再创建单个提交。示例标题须反映本阶段实际通过的功能。

```powershell
git commit -m "feat: 完成本机 TCP 双向通信与异常退出实验"
git rev-list --count "$before..HEAD"
git rev-list --parents -n 1 HEAD
git log -1 --format=%B
```

第一项计数应为 1。第二项只包含新提交和唯一的父提交，父提交等于 `$before`。最后一项只显示一行摘要。确认远程目标和发布范围后，推送 `origin main`，核对远程哈希和本地 HEAD。下一阶段从更新后的 main 开始。

提交标题采用 `docs: 中文摘要`、`feat: 中文摘要`、`fix: 中文摘要` 等格式。首次文档基线若直接基于已有 LICENSE 提交，只需新增一个文档提交。保留已有历史，无需额外制造合并提交。

## 对外发布检查

仓库公开，教学文档可随同阶段提交。样本仅使用回环地址、虚拟设备与合成数据。检查新增文本、文件名和提交作者信息。禁止上传本机凭据、未脱敏截图、现场采集文件或第三方内部资料。子分支若也公开，每次推送前都要检查，压缩合并无法清除已公开的内容。

参考 [Git merge 的 squash 语义](https://git-scm.com/docs/git-merge) 和 [GitHub 的合并方式](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)。
