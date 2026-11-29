# 异界：溯源信标 · 作品展示

**画一把武器，把它锻造成 3D 模型，再带进一场 8 分钟的信标争夺战。**

《异界：溯源信标》是用 Unreal Engine 5.8 制作的局域网动作对战游戏，入围 **Aholo Lux3D Hackathon 全球 Top 50**。

## 实机演示与首支 PV

- **实机演示（2 分 02 秒，1080p）**。从 01:03 开始看局内手绘，01:24 看草图与 3D 成品同屏，01:34 看双机联机实战。[下载实机演示](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/showcase-2026.11.29/yijie-gameplay-showcase.mp4)
- **首支 PV（33 秒）**。从主城全景切到角色出击与战斗演出。[下载首支 PV](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/showcase-2026.11.29/yijie-trailer.mp4)

## Windows 双机局域网试玩

打开试玩版发布页，在 **Assets** 下载 `.zip.001`、`.zip.002`、`.zip.003` 和 `Extract-Game.bat`。将四个文件放在同一文件夹，双击脚本解压，再运行 `Start-Game.cmd`。[打开试玩包下载页](https://github.com/Chan10years/Lux3d-Hackathon/releases/tag/v2026.11.24-lan-demo)

## 技术架构

玩家在局内提交草图，生成服务返回 GLB，Unreal 在运行时加载模型并适配角色握持。联机时，游戏同步装备描述，各客户端通过 HTTP 获取模型。[查看技术架构原图](technical-architecture.png)
