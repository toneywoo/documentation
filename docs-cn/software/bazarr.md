---
title: "Bazarr"
seo_title: "在 Armbian 上安装 Bazarr"
description: "在 Armbian 上安装并运行 Bazarr——面向 Sonarr 与 Radarr 的 Bazarr 自动字幕下载器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/BAZ001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/bazarr.md](../../docs/software/bazarr.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Bazarr


<!--- section image START from tools/include/images/BAZ001.png --->
![Bazarr](../../docs/images/BAZ001.png){ .app-logo }
<!--- section image STOP from tools/include/images/BAZ001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://wiki.bazarr.media/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:6767`


<!--- header START from tools/include/markdown/BAZ001-header.md --->
Bazarr 是 Sonarr 和 Radarr 的伴侣应用。它可以根据你的需求管理和下载字幕。你按电视剧或电影定义偏好，Bazarr 会为你搞定一切。

<!--- header STOP from tools/include/markdown/BAZ001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Bazarr** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://wiki.bazarr.media/)。

~~~ custombash title="CLI install"
armbian-config --cmd BAZ001
~~~


<!--- footer START from tools/include/markdown/BAZ001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/bazarr`
    - 站点配置目录：`/armbian/bazarr/config`
    - 下载目录：`/armbian/bazarr/movies` `/armbian/bazarr/tv`

=== "查看日志"

    ```sh
    docker logs -f bazarr
    ```

<!--- footer STOP from tools/include/markdown/BAZ001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_bazarr install` |
| 移除 Bazarr | `armbian-config --api module_bazarr remove` |
| 清除 Bazarr（含数据文件夹） | `armbian-config --api module_bazarr purge` |
| 状态 | `armbian-config --api module_bazarr status` |
| 帮助 | `armbian-config --api module_bazarr help` |

---

_Armbian [影视、剧集、音乐与字幕下载应用](downloaders.md) 软件的一部分。_