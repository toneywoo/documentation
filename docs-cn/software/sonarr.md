---
title: "Sonarr"
seo_title: "在 Armbian 上安装 Sonarr"
description: "在 Armbian 上安装并运行 Sonarr——Sonarr 电视剧自动下载器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/SON001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/sonarr.md](../../docs/software/sonarr.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Sonarr


<!--- section image START from tools/include/images/SON001.png --->
![Sonarr](../../docs/images/SON001.png){ .app-logo }
<!--- section image STOP from tools/include/images/SON001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://wiki.servarr.com/sonarr) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8989`


<!--- header START from tools/include/markdown/SON001-header.md --->
Sonarr（原名 NZBdrone）是面向 Usenet 和 BitTorrent 用户的 PVR。它可以监视多个 RSS 源，追踪你喜爱的剧集的新集数，并自动抓取、整理和重命名。它还可以配置为在出现更高质量的格式时，自动升级已下载文件的质量。

<!--- header STOP from tools/include/markdown/SON001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Sonarr** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://wiki.servarr.com/sonarr)。

~~~ custombash title="CLI install"
armbian-config --cmd SON001
~~~


<!--- footer START from tools/include/markdown/SON001-footer.md --->
=== "目录"

    - 安装目录：`/armbian/sonarr`
    - 站点配置目录：`/armbian/sonarr/config`
    - 下载目录：`/armbian/sonarr/tvseries`
    - 客户端下载目录：`/armbian/sonarr/client`

=== "查看日志"

    ```sh
    docker logs -f sonarr
    ```

<!--- footer STOP from tools/include/markdown/SON001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_sonarr install` |
| 移除 Sonarr | `armbian-config --api module_sonarr remove` |
| 清除 Sonarr（含数据文件夹） | `armbian-config --api module_sonarr purge` |
| 状态 | `armbian-config --api module_sonarr status` |
| 帮助 | `armbian-config --api module_sonarr help` |

---

_Armbian [Download apps for movies, TV shows, music and subtitles](downloaders.md) 软件板块的一部分。_