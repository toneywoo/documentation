---
title: "Jellyfin"
seo_title: "在 Armbian 上安装 Jellyfin"
description: "在 Armbian 上安装并运行 Jellyfin——Jellyfin 媒体系统。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/JMS001.png
category: "Media"
comments: true
---

> 译自 [docs/software/jellyfin.md](../../docs/software/jellyfin.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Jellyfin


<!--- section image START from tools/include/images/JMS001.png --->
![Jellyfin](../../docs/images/JMS001.png){ .app-logo }
<!--- section image STOP from tools/include/images/JMS001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://jellyfin.org/docs/general/quick-start/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8096`


<!--- header START from tools/include/markdown/JMS001-header.md --->
Jellyfin 是一套自由软件媒体系统，让你掌控自己的媒体的管理与串流。它是专有软件 Emby 和 Plex 的替代品，通过多种应用从专用服务器向最终用户设备提供媒体。Jellyfin 源自 Emby 的 3.5.2 版本，并被移植到 .NET Core 框架以支持完整的跨平台。没有任何附加条件：没有高级许可证或高级功能，也没有隐藏议程——只有一支想要做得更好、并合力实现的团队。

<!--- header STOP from tools/include/markdown/JMS001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Jellyfin** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://jellyfin.org/docs/general/quick-start/)。

~~~ custombash title="CLI install"
armbian-config --cmd JMS001
~~~


<!--- footer START from tools/include/markdown/JMS001-footer.md --->
=== "访问 Web 界面"

    - 用户名和密码在首次登录时设置

=== "目录"

    - 安装目录：`/armbian/jellyfin`
    - 站点配置目录：`/armbian/jellyfin/config`
    - 电视剧目录：`/armbian/jellyfin/tvseries`
    - 电影目录：`/armbian/jellyfin/movies`

=== "查看日志"

    ```sh
    docker logs -f jellyfin
    ```

<!--- footer STOP from tools/include/markdown/JMS001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_jellyfin install` |
| 移除 Jellyfin | `armbian-config --api module_jellyfin remove` |
| 清除 Jellyfin（含数据文件夹） | `armbian-config --api module_jellyfin purge` |
| 状态 | `armbian-config --api module_jellyfin status` |
| 帮助 | `armbian-config --api module_jellyfin help` |

---

_Armbian [媒体服务器、整理器与编辑器](media.md) 软件的一部分。_