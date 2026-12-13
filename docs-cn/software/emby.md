---
title: "Emby"
seo_title: "在 Armbian 上安装 Emby"
description: "在 Armbian 上安装并运行 Emby——Emby 整理视频、音乐、直播电视和照片。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/EMB001.png
category: "Media"
comments: true
---

> 译自 [docs/software/emby.md](../../docs/software/emby.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Emby


<!--- section image START from tools/include/images/EMB001.png --->
![Emby](../../docs/images/EMB001.png){ .app-logo }
<!--- section image STOP from tools/include/images/EMB001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://emby.media) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8091`


<!--- header START from tools/include/markdown/EMB001-header.md --->
Emby 整理来自个人媒体库的视频、音乐、直播电视和照片，并将它们串流到智能电视、流媒体盒子及移动设备。此容器打包为独立的 emby 媒体服务器。

<!--- header STOP from tools/include/markdown/EMB001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Emby** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://emby.media)。

~~~ custombash title="CLI install"
armbian-config --cmd EMB001
~~~


<!--- footer START from tools/include/markdown/EMB001-footer.md --->
=== "目录"

    - 安装目录：`/armbian/emby`
    - 站点配置目录：`/armbian/emby/config`
    - 数据目录：`/armbian/emby/tvshows` `/armbian/emby/movies`

=== "查看日志"

    ```sh
    docker logs -f emby
    ```

<!--- footer STOP from tools/include/markdown/EMB001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_embyserver install` |
| 移除 Emby 服务器 | `armbian-config --api module_embyserver remove` |
| 清除 Emby 服务器（含数据文件夹） | `armbian-config --api module_embyserver purge` |
| 状态 | `armbian-config --api module_embyserver status` |
| 帮助 | `armbian-config --api module_embyserver help` |

---

_Armbian [媒体服务器、整理器与编辑器](media.md) 软件的一部分。_