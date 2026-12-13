---
title: "Prowlarr"
seo_title: "在 Armbian 上安装 Prowlarr"
description: "在 Armbian 上安装并运行 Prowlarr——面向 PVR 的 Prowlarr 索引器管理器与代理。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/PRW001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/prowlarr.md](../../docs/software/prowlarr.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Prowlarr


<!--- section image START from tools/include/images/PRW001.png --->
![Prowlarr](../../docs/images/PRW001.png){ .app-logo }
<!--- section image STOP from tools/include/images/PRW001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://prowlarr.com/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:9696`


<!--- header START from tools/include/markdown/PRW001-header.md --->
Prowlarr 是一个索引器管理器/代理，构建在流行的 arr 系列 .net/reactjs 基础技术栈之上，用于与你的各种 PVR 应用集成。Prowlarr 同时支持 Torrent Tracker 和 Usenet 索引器。它与 Sonarr、Radarr、Lidarr 和 Readarr 无缝集成，提供索引器的完整管理，无需按应用分别设置索引器（这些它全都代劳）。

<!--- header STOP from tools/include/markdown/PRW001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Prowlarr** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://prowlarr.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd PRW001
~~~


<!--- footer START from tools/include/markdown/PRW001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 在首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/prowlarr`
    - 站点配置目录：`/armbian/prowlarr/config`

=== "查看日志"

    ```sh
    docker logs -f prowlarr
    ```

<!--- footer STOP from tools/include/markdown/PRW001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_prowlarr install` |
| 移除 Prowlarr | `armbian-config --api module_prowlarr remove` |
| 清除 Prowlarr（含数据文件夹） | `armbian-config --api module_prowlarr purge` |
| 状态 | `armbian-config --api module_prowlarr status` |
| 帮助 | `armbian-config --api module_prowlarr help` |

---

_Armbian [Download apps for movies, TV shows, music and subtitles](downloaders.md) 软件板块的一部分。_