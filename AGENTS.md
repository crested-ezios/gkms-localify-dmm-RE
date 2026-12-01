# gkms-localify-dmm-RE 工作规约

本仓库位于 `git-work/gkms-localify-dmm-RE`，采用单分支 `main` 模式维护。

## 远端与分支语义

- **单分支模型**：日常开发与发布基线统一在 `main` 分支进行。
- **远端定义**：
  - `origin`：`https://github.com/chihya72/gkms-localify-dmm-RE`（上游仓库）
  - `fork`：`https://github.com/crested-ezios/gkms-localify-dmm-RE`（个人复刻远端）

## 构建、打包与测试命令

依赖 PowerShell 7（`pwsh`）、.NET SDK 8+、Visual Studio C++ x64 工具链与 Windows SDK：

- **构建框架与 SDK NuGet 包**（输出至 `out/Framework/<Configuration>` 与 `out/sdk`）：
  ```powershell
  pwsh -NoProfile -File Build.ps1 -Configuration Release
  ```
- **单独构建原生代理与托管覆盖层**（生成 `version.dll` 与 `Gkms.NativeOverlay.dll`，或配合 `-Tests` 生成测试夹具）：
  ```powershell
  pwsh -NoProfile -File Bridge/Build-Native.ps1 -Configuration Release
  pwsh -NoProfile -File Bridge/Build-Native.ps1 -Configuration Release -Tests
  ```
- **打包框架与 SDK Release 产物**（输出 `out/Release/Gkms-RE-<version>-win-x64.zip` 与 `out/sdk/Gkms.Sdk.<version>.nupkg`）：
  ```powershell
  pwsh -NoProfile -File Pack-Release.ps1 -Configuration Release
  ```
- **官方插件兼容性集成测试**（需先备妥官方插件构建输出目录，加 `-Overlay` 同时验证原生 Overlay 与 Manager UI）：
  ```powershell
  pwsh -NoProfile -File Tests/Test-OfficialPlugins.ps1 -OfficialPluginOutput <path> -Configuration Release [-Overlay]
  ```

## 托管模式契约（与 `GakuLocalifyReHost` 协同）

- `GakuLocalifyReHost` 通过 `hostfxr` 在 Unity 主线程加载 `gakumas-local/re/Gkms.Runtime.dll`（`Gkms.Bridge.Entry, Gkms.Runtime::Initialize` / `Shutdown`），并传入 `StartupV2` 结构体（含 `GameAssembly`、`Create`、`Enable`、`Disable`、`GameDirectory`、`OverlayLibrary`）。
- 托管模式下无需替换游戏根目录的 `version.dll`：`OverlayLibrary` 指向 `gakumas-local\re\Gkms.NativeOverlay.dll`，宿主可通过导出函数 `GkmsOverlaySetHooks(ExternalCreateHook, ExternalToggleHook, ExternalToggleHook)`（及 `GkmsOverlayCapturesInput`）将 Hook 后端接入 `gakuloader.shared-hooks`，避免重复挂载交换链或拦截输入。
- 修改 `StartupV2` 字段布局、`Entry.Initialize`/`Shutdown` 签名或 `NativeOverlay.cpp` 导出接口时，必须同步评估并验证 `GakuLocalifyReHost` 契约兼容性。

## 文档与交接规范

- `Tests/` 目录下的测试记录与计划文档（如 `Tests/FIXES_20261122.md`、`Tests/IN_GAME_*.md`）属于**上游维护文档**，除非在本地明确被取代，否则**不要**擅自删除或修改上游 `Tests/*.md`。
- 仅限本地的临时交接说明、调试记录与已被取代的阶段性产物，请统一放在本地 `DevAgents/handoffs/`（已通过 `.gitignore` 中的 `DevAgents/` 忽略）。
- 根目录持久文档（`README.md`、`PLUGIN_DEVELOPMENT.md`、`PLUGIN_GETTING_STARTED.md`、`AUDIT.md`、`RELEASE_NOTES.md`）中的相对 Markdown 链接应保持有效。

## 操作边界与上游协同规范

1. **自动化实机部署与验收边界**：
   - 当具备自动化实机验收条件（如已知游戏目录 `F:\Games\gakumas` 且 `GakuAutoTools` 可用）时，应先将游戏目录中将被替换的目标文件备份至 `backup/{timestamp}/`（严禁将备份纳入源码仓库追踪），再部署至游戏目录执行实机验收。
   - **不稳定新功能探索**：验收完毕后默认**必须**从 `backup/{timestamp}/` 还原游戏环境。
   - **已知问题修复**：实机验收通过后可默认保留在游戏目录。
   - 若不具备自动化实机验收条件，严禁擅自部署或控制游戏进程。
2. **Git 检查点与推送边界**：
   - `feat/<name>` 与 `fix/<name>` 分支：每完成一轮修改即自动本地提交作为检查点，保持工作区干净。
   - `main` 分支：涉及实机运行期行为的改动若仅通过离线测试、尚未经过实机验收，则保留在工作区，待实机验收通过后再自动本地提交；纯文档或治理类已授权修改可直接本地提交。
   - 除非收到明确指令，否则**严禁**执行 `git push`。
3. **上游同步与 PR 排除规范**：
   - 操作本仓库时若条件允许，应优先检查并同步上游 `origin`（`chihya72/gkms-localify-dmm-RE`）更新。
   - 本地向上游 `origin` 提交 PR 时，默认**不得**将 `AGENTS.md`、`DevAgents/` 以及仅面向本地托管联调的私有说明一并带入 PR（除非明确要求包含）。
