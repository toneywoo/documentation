---
title: "qBittorrent"
seo_title: "在 Armbian 上安装 qBittorrent"
description: "在 Armbian 上安装并运行 qBittorrent——qBittorrent BitTorrent 客户端。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/QBT001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/qbittorrent.md](../../docs/software/qbittorrent.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# qBittorrent


<!--- section image START from tools/include/images/QBT001.png --->
![qBittorrent](../../docs/images/QBT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/QBT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/qbittorrent/qBittorrent/wiki/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8090`


<!--- header START from tools/include/markdown/QBT001-header.md --->
qBittorrent 项目旨在提供 µTorrent 的开源软件替代品。qBittorrent 基于 Qt 工具包和 libtorrent-rasterbar 库。

<!--- header STOP from tools/include/markdown/QBT001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → qBittorrent** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://github.com/qbittorrent/qBittorrent/wiki/)。

~~~ custombash title="CLI install"
armbian-config --cmd QBT001
~~~


<!--- footer START from tools/include/markdown/QBT001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 在首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/qbittorrent`
    - 站点配置目录：`/armbian/qbittorrent/config`
    - 下载目录：`/armbian/qbittorrent/downloads`

=== "查看日志"

    ```sh
    docker logs -f qbittorrent
    ```

<!--- footer STOP from tools/include/markdown/QBT001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_qbittorrent install` |
| 移除 qBittorrent | `armbian-config --api module_qbittorrent remove` |
| 清除 qBittorrent（含数据文件夹） | `armbian-config --api module_qbittorrent purge` |
| 状态 | `armbian-config --api module_qbittorrent status` |
| 帮助 | `armbian-config --api module_qbittorrent help` |

---

_Armbian [Download apps for movies, TV shows, music and subtitles](downloaders.md) 软件板块的一部分。_