---
title: "Lidarr"
seo_title: "在 Armbian 上安装 Lidarr"
description: "在 Armbian 上安装并运行 Lidarr——Lidarr 自动音乐下载器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/LID001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/lidarr.md](../../docs/software/lidarr.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Lidarr


<!--- section image START from tools/include/images/LID001.png --->
![Lidarr](../../docs/images/LID001.png){ .app-logo }
<!--- section image STOP from tools/include/images/LID001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://wiki.servarr.com/lidarr) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8686`


<!--- header START from tools/include/markdown/LID001-header.md --->
Lidarr 是一款面向 Usenet 和 BitTorrent 用户的音乐收藏管理器。它可以监控多个 RSS 源，寻找你喜欢的艺人的新曲目，并自动抓取、整理和重命名。它还可以配置为在出现更高画质格式时，自动升级已下载文件的质量。

<!--- header STOP from tools/include/markdown/LID001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Lidarr** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://wiki.servarr.com/lidarr)。

~~~ custombash title="CLI install"
armbian-config --cmd LID001
~~~


<!--- footer START from tools/include/markdown/LID001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/lidarr`
    - 站点配置目录：`/armbian/lidarr/config`
    - 下载目录：`/armbian/lidarr/downloads` `/armbian/lidarr/music`

=== "查看日志"

    ```sh
    docker logs -f lidarr
    ```

<!--- footer STOP from tools/include/markdown/LID001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_lidarr install` |
| 移除 Lidarr | `armbian-config --api module_lidarr remove` |
| 清除 Lidarr（含数据文件夹） | `armbian-config --api module_lidarr purge` |
| 状态 | `armbian-config --api module_lidarr status` |
| 帮助 | `armbian-config --api module_lidarr help` |

---

_Armbian [影视、剧集、音乐与字幕下载应用](downloaders.md) 软件的一部分。_