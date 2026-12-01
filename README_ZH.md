[English](./README.md) | 中文

# 异界：溯源信标 · Lux3D Hackathon

> 🏆 **最新进展（2026-11-26）**：作品《异界：溯源信标》已入围 **Aholo Lux3D Hackathon 全球 Top 50**！已完成实机战斗与正式录屏，**Windows 免安装双机局域网试玩包（2026-11-24 正式录屏版）**已发布至 GitHub Releases，可直接下载试玩。

---

## 实机演示

https://github.com/user-attachments/assets/a1b54e43-8b15-4fde-90b7-d6f1c2cbc551

39 秒看完局内手绘、3D 武器锻造与双机局域网实战。[下载完整 1080p 实机演示（MP4，42 MB）](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/showcase-2026.11.29/yijie-gameplay-showcase.mp4)

[查看《异界：溯源信标》实机演示（MP4，277 MB）](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/v2026.11.24-lan-demo/yijie-suoyuan-xinbiao-gameplay.mp4)

评委提交版，含背景音乐和游戏音效。视频展示双机联机、角色战斗和手绘锻造流程。

## 📦 直接下载试玩版（Windows 独立双机联机包）

- **Release 下载页**：[v2026.11.24-lan-demo（2026-11-24 正式录屏版）](https://github.com/Chan10years/Lux3d-Hackathon/releases/tag/v2026.11.24-lan-demo)
- **分卷说明**：完整免安装客户端解压后约 **5.58 GiB**（核心资源包 `Try_GLB_Put_Into-Windows.ucas` 单文件 2.31 GiB），因 GitHub Releases 单文件上限为 2 GiB，已拆分为 **3 个 ZIP64 分卷**（1.80 GB + 1.80 GB + 1.66 GB）。

### 快速上手（3 步开玩）
1. 从 [Release 页面](https://github.com/Chan10years/Lux3d-Hackathon/releases/tag/v2026.11.24-lan-demo) 将以下 4 个文件下载到**同一个文件夹**：
   - `Yijie-Suoyuan-Xinbiao-LAN-20261124.zip.001`
   - `Yijie-Suoyuan-Xinbiao-LAN-20261124.zip.002`
   - `Yijie-Suoyuan-Xinbiao-LAN-20261124.zip.003`
   - `Extract-Game.bat`（一键校验分卷并自动解压脚本；也可自选 `SHA256SUMS.txt` 校验）
2. 双击 **`Extract-Game.bat`** 自动解压（或使用 **7-Zip / NanaZip / Bandizip / WinRAR** 右键解压 `.zip.001`）。
3. 进入解压后的 `异界溯源信标-双机联机包-20261124-正式录屏版` 目录，双击 **`Start-Game.cmd`** 启动游戏（两台电脑在同一局域网下可输入 6 位房号直接开房联机）。

> **安全与 API Key 说明**：公开下载包已排除本机日志/崩溃转储，并对 `Private/demo-credentials.json` 做了**脱密清空处理**。**不填写任何 Key 即可直接使用三名角色初始武器进行双机局域网对战**；如需在局内按 `F2` 体验云端 AI 手绘生图锻造武器，请在 `Private/demo-credentials.json` 中填入您自己的 `lux3d_key` 与 `seedream_key` 后重启游戏。

---

---

## 📁 源码仓库说明（`main` 分支）

本 Git 分支存放《异界：溯源信标》（早期代号《画个锤子》）截至 **2026-11-21** 的无素材源码快照（战斗、程序化信标、GLB 武器导入与同步、局域网联机及房号索引服务源码），**仓库代码树本身不含大型美术资源与模型包；可运行的完整成品请直接下载上方 Release**。此前远端已有的验证原型仍保留原位置。

| 目录 | 内容 |
| --- | --- |
| `unreal/Source/` | 战斗、信标、8 分钟对局、房号/网络、GLB 导入及武器同步 |
| `unreal/Plugins/TrioCombat/Source/` | 战斗、HUD 与编辑器工具源码 |
| `unreal/Plugins/glTFRuntime/` | glTFRuntime 插件源码及 MIT 许可证 |
| `unreal/Config/` | 去除本机令牌后的共享配置，保留项目资源路径作为集成参考 |
| `unreal/scripts/` | 局域网发现、生成服务网关、独立 C++ 测试入口 |
| `unreal/tests/` | 战斗规则、地图投影与本地网络测试 |
| `backend/` | FastAPI + SQLite 房号索引服务、API 文档及测试 |
| `test/1028_Lux3D_assumption_test/` | 仓库已有的早期验证原型 |

## Unreal 源码

工程入口：`unreal/Try_GLB_Put_Into.uproject`。目标环境是 Windows x64、Unreal Engine 5.8（开发环境记录为 5.8.4）和 Visual Studio C++ 工具链。模块使用 `BuildSettingsVersion.V7`，不保证较早引擎兼容。

自带插件源码为 glTFRuntime（本地版本标识 `20260826`）与 TrioCombat；其余依赖由 UE 提供。公开工程描述中已去除开发机专用的 MCP 工具插件。安装对应引擎和 C++ 工具后，生成项目文件并编译 `Try_GLB_Put_IntoEditor`。这只验证代码构建；运行完整体验需要自行取得授权素材并按 [集成说明](docs/SOURCE_ONLY.md) 配置，或直接下载上方 Release 中的编译成品。

GLB 导入与装备主要位于 `WeaponGrip.cpp`、`WeaponForgeSubsystem.cpp`、`WeaponSyncComponent.cpp`。生成 API 的客户端保留；生成后台、SDK 运行包、模型权重、账号密钥和付费服务均不在源码分支中提供。不要把房号服务当作生成服务。

## 房号服务

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.lock
.\.venv\Scripts\python -m uvicorn app.main:app --host 127.0.0.1 --port 8901
```

API 及部署说明见 [backend/README.md](backend/README.md) 和 [backend/docs/API.md](backend/docs/API.md)。需要局域网访问时在受信任的局域网内绑定对应地址并配置防火墙。运行数据库默认生成在 `backend/data/`，不应提交。

## 独立验证

```powershell
# 按上文创建 backend/.venv 并安装依赖后，在仓库根目录运行：
cd backend
.\.venv\Scripts\python -m pytest tests -q
cd ..
.\backend\.venv\Scripts\python -m unittest discover -s unreal/tests -p "test_*.py" -v
# Windows C++ 工具链（自动使用 vswhere 查找安装位置）：
.\unreal\scripts\Test-Cpp.cmd
```

上述测试不调用云端模型生成接口，也不需要付费账号。代码发布范围及历史检查结果见 [发布记录](docs/SOURCE_ONLY.md)。

## 许可证与依赖

glTFRuntime 来自 [rdeioris/glTFRuntime](https://github.com/rdeioris/glTFRuntime)，按 [MIT License](unreal/Plugins/glTFRuntime/LICENSE) 保留版权和许可；本次复用现有工程中的插件版本，没有新增运行依赖。Unreal Engine 遵循 Epic 的许可条款，仓库不分发引擎。项目自有代码的整体开源许可证尚未指定；本次公开不为第三方素材或 SDK 授予再分发许可。依赖清单见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
