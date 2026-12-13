---
title: "Heroic Launcher"
seo_title: "在 Armbian 上安装 Heroic Launcher"
description: "在 Armbian 上安装并运行 Heroic Launcher——Heroic Launcher 安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/HERO01.png
category: "Gaming"
comments: true
---

> 译自 [docs/software/heroic-launcher.md](../../docs/software/heroic-launcher.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Heroic Launcher


<!--- section image START from tools/include/images/HERO01.png --->
![Heroic Launcher](../../docs/images/HERO01.png){ .app-logo }
<!--- section image STOP from tools/include/images/HERO01.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher)


<!--- header START from tools/include/markdown/HERO01-header.md --->
面向 GOG、Epic 和 Amazon Games 的 Heroic Games Launcher。一个菜单项即可为本机安装最新发布版本：x86_64 上是 amd64 `.deb`，arm64 上是 arm64 `.deb`。

软件包名为 `heroic`。卸载 Heroic 时，游戏和账户数据会保留在主目录中。

<!--- header STOP from tools/include/markdown/HERO01-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Gaming → Heroic Launcher** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher)。

~~~ custombash title="CLI install"
armbian-config --cmd HERO01
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_heroic install` |
| 更新 Heroic Launcher | `armbian-config --api module_heroic update` |
| 移除 Heroic Launcher | `armbian-config --api module_heroic remove` |
| 状态 | `armbian-config --api module_heroic status` |
| 帮助 | `armbian-config --api module_heroic help` |

---

_Armbian [游戏客户端与兼容工具](gaming.md) 软件的一部分。_