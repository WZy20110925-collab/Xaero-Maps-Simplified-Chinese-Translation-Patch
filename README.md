# Xaero 地图 简体中文汉化补丁

为 **Xaero's Minimap** (v26.6.2) 与 **Xaero's World Map** (v1.47.2) 提供完整简体中文汉化，适用于 Minecraft 1.21.11 (Fabric)。

## 内容

本补丁包含两个语言文件：

| 模组 | 语言文件 | 翻译键数 | 来源 |
|------|----------|---------|------|
| Xaero's World Map | `assets/xaeroworldmap/lang/zh_cn.json` | 327 | 保留现有 290 条简体翻译 + 补全 37 条缺失翻译 |
| Xaero's Minimap | `assets/xaerominimap/lang/zh_cn.json` | 647 | 全新简体翻译（由繁体版转换整理，原包仅有 zh_tw/zh_hk，无 zh_cn） |

## 安装方法

1. 将本模组编译为 JAR（或直接将 `src/main/resources/` 下的内容打包进资源目录）。
2. 将生成的 JAR 放入 Minecraft 的 `mods` 文件夹，与 `xaeroworldmap` 和 `xaerominimap` 模组放在一起。
3. 启动游戏，将语言设置为 **简体中文 (Chinese (Simplified))**，即可看到完整的中文界面。

## 文件结构（参考 fabric-example-mod-1.21.11）

```
Xaero地图 简体中文汉化补丁/
├── src/main/resources/
│   ├── fabric.mod.json          # 模组元数据
│   ├── pack.mcmeta              # 资源包描述
│   └── assets/
│       ├── xaeroworldmap/
│       │   └── lang/
│       │       └── zh_cn.json   # 世界地图简体中文（327 键）
│       └── xaerominimap/
│           └── lang/
│               └── zh_cn.json   # 小地图简体中文（647 键）
```

## 关于原汉化包

本补丁参考并整理自 `地图汉化 狐狸小可爱的窝 制作.zip` 中的现有翻译：
- 世界地图：保留了原有的 zh_cn 翻译（290 条），并补全了 37 条缺失翻译（PAC 领地、无限缩放、跳转坐标、服务器区块半径等新内容）。
- 小地图：原包仅有 zh_tw/zh_hk，本补丁将其全部转为简体并补齐 129 条缺失翻译，共 647 键，与英文基准完全对齐。

## 许可

CC0-1.0（公众领域）。原翻译归「狐狸小可爱的窝」所有，本补丁仅进行整理与补全。
