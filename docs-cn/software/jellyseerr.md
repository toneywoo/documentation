---
title: "Jellyseerr"
seo_title: "在 Armbian 上安装 Jellyseerr"
description: "在 Armbian 上安装并运行 Jellyseerr——Jellyseerr Jellyfin/Emby/Plex 集成安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/JEL001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/jellyseerr.md](../../docs/software/jellyseerr.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Jellyseerr


<!--- section image START from tools/include/images/JEL001.png --->
![Jellyseerr](../../docs/images/JEL001.png){ .app-logo }
<!--- section image STOP from tools/include/images/JEL001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.jellyseerr.dev/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:5055`


<!--- header START from tools/include/markdown/JEL001-header.md --->
Jellyseerr 是一款免费开源的软件应用，用于管理你媒体库的请求。它是 Overseerr 的一个 fork，旨在支持 Jellyfin 和 Emby 媒体服务器！

<!--- header STOP from tools/include/markdown/JEL001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Jellyseerr** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://docs.jellyseerr.dev/)。

~~~ custombash title="CLI install"
armbian-config --cmd JEL001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_jellyseerr install` |
| 移除 Jellyseerr | `armbian-config --api module_jellyseerr remove` |
| 清除 Jellyseerr（含数据文件夹） | `armbian-config --api module_jellyseerr purge` |
| 状态 | `armbian-config --api module_jellyseerr status` |
| 帮助 | `armbian-config --api module_jellyseerr help` |

---

_Armbian [影视、剧集、音乐与字幕下载应用](downloaders.md) 软件的一部分。_