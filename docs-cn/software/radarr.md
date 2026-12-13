---
title: "Radarr"
seo_title: "在 Armbian 上安装 Radarr"
description: "在 Armbian 上安装并运行 Radarr——Radarr 电影自动下载器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/RAD001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/radarr.md](../../docs/software/radarr.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Radarr


<!--- section image START from tools/include/images/RAD001.png --->
![Radarr](../../docs/images/RAD001.png){ .app-logo }
<!--- section image STOP from tools/include/images/RAD001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://wiki.servarr.com/radarr) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:7878`


<!--- header START from tools/include/markdown/RAD001-header.md --->
Radarr——Sonarr 的一个 fork，像 Couchpotato 一样用于电影。

<!--- header STOP from tools/include/markdown/RAD001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Radarr** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://wiki.servarr.com/radarr)。

~~~ custombash title="CLI install"
armbian-config --cmd RAD001
~~~


<!--- footer START from tools/include/markdown/RAD001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 在首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/radarr`
    - 站点配置目录：`/armbian/radarr/config`
    - 下载目录：`/armbian/radarr/movies`
    - 客户端下载目录：`/armbian/radarr/client`

=== "查看日志"

    ```sh
    docker logs -f radarr
    ```

<!--- footer STOP from tools/include/markdown/RAD001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_radarr install` |
| 移除 Radarr | `armbian-config --api module_radarr remove` |
| 清除 Radarr（含数据文件夹） | `armbian-config --api module_radarr purge` |
| 状态 | `armbian-config --api module_radarr status` |
| 帮助 | `armbian-config --api module_radarr help` |

---

_Armbian [Download apps for movies, TV shows, music and subtitles](downloaders.md) 软件板块的一部分。_