# Xaero 模组简体中文语言包

非官方 Minecraft Java 版语言资源包，集中提供 Xaero 系列地图相关模组的简体中文（`zh_cn`）翻译。它只替换语言文本，不修改模组代码；启用后可将相关模组的界面、设置项和提示消息显示为中文。

> 本包为社区翻译，与原模组作者无官方关联。

## 包含的语言文件

| 文件 | 对应模组 | 内容 |
| --- | --- | --- |
| `resourcepack/assets/xaerobetterpvp/lang/zh_cn.json` | Better PvP | 原包已有的 Better PvP 翻译 |
| `resourcepack/assets/xaerominimap/lang/zh_cn.json` | Xaero's Minimap | 小地图、实体雷达、路径点、洞穴模式等 |
| `resourcepack/assets/xaeroworldmap/lang/zh_cn.json` | Xaero's World Map | 全屏世界地图、地图选择与导出等 |
| `resourcepack/assets/xaeroplus/lang/zh_cn.json` | XaeroPlus | 地图增强功能与设置项 |
| `resourcepack/assets/xaeros-playerposition/lang/zh_cn.json` | Xaeros playerposition | 玩家位置标记与传送请求消息 |
| `resourcepack/assets/xaeroearth/lang/zh_cn.json` | XaeroWorldMapEarth | 3D 地形、相机视角与地图界面附加模组 |

## 模组说明与来源

- [Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap)：在屏幕角落显示附近地形、玩家、生物和实体，并支持创建路径点、实体雷达、洞穴模式等功能。
- [Xaero's World Map](https://modrinth.com/mod/xaeros-world-map)：提供全屏世界地图，显示已探索区域，可与 Xaero's Minimap 配合使用。
- [XaeroPlus](https://modrinth.com/mod/xaeroplus)：为 Xaero's World Map / Minimap 增加额外功能与性能改进，尤其面向 2b2t 等无政府服务器。需与 Xaero 地图模组一同安装。
- [Xaeros playerposition](https://modrinth.com/mod/xaeros-playerposition)：Xaero 小地图/世界地图的附加模组，在地图中显示玩家具体位置，方便查找与集合。
- [XaeroWorldMapEarth](https://github.com/kltyton/XaeroWorldMapEarth/tree/main)：为 Xaero's World Map 提供 3D 地形、三种视角和 Ore 风格界面。本资源包已包含该模组的简体中文语言文件。

## 安装

1. 安装 Minecraft Java 版及对应加载器（Fabric、Forge、NeoForge 或 Quilt，按所用模组版本选择）。
2. 安装上述模组。XaeroPlus 需要与 Xaero's World Map 和 Xaero's Minimap（或 BetterPVP）一同使用；Xaeros playerposition 依赖 Xaero 的小地图/世界地图。
3. 将 `resourcepack` 目录压缩为 ZIP，或复制到 `.minecraft/resourcepacks/`。
4. 在游戏中打开 `选项 → 资源包`，启用本包并将其移到最上方。
5. 将游戏语言切换为 `简体中文`；否则资源包中的 `zh_cn` 文本不会生效。

## 语言文件来源

- **Xaero's Minimap** 与 **Xaero's World Map** 未开放源代码，其英文原文件从对应模组发布版 JAR 中解包取得。
- 其他开放源代码的模组（如 **XaeroPlus**、**Xaeros playerposition**、**XaeroWorldMapEarth**）的英文原文件从各自源代码仓库提取取得。
- 中文翻译由本资源包维护者基于上述英文原文件编写和校对。
- 发布包仅包含 `zh_cn.json`，不附带从 JAR 解包或源代码提取的英文原文文件。

## 翻译说明

- 翻译覆盖各模组英文原文中的全部键。
- 保留 `%s`、`%1$s` 等占位符、`§` 颜色码和 `\n` 换行。
- 配置项名称、实体 ID、命令示例、服务器域名等技术标识符按需保留原文，避免影响功能。
- 模组版本更新后新增的文本可能需要补充翻译。

## 许可与致谢

本资源包中由本仓库编写、整理的翻译内容采用 [CC0 1.0 Universal](LICENSE)，可自由使用、修改和再分发，包括商业用途，无需另行许可。

原模组的代码、语言文件、商标及其他权利归各自作者所有，不在本资源包的 CC0 许可范围内；其版权与许可以对应项目页面为准。

## 相关链接

- https://modrinth.com/mod/xaeros-playerposition
- https://modrinth.com/mod/xaeroplus
- https://modrinth.com/mod/xaeros-world-map
- https://modrinth.com/mod/xaeros-minimap
- https://github.com/kltyton/XaeroWorldMapEarth/tree/main
