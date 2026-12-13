---
title: "Deluge"
seo_title: "在 Armbian 上安装 Deluge"
description: "在 Armbian 上安装并运行 Deluge——Deluge BitTorrent 客户端。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/DEL001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/deluge.md](../../docs/software/deluge.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Deluge


<!--- section image START from tools/include/images/DEL001.png --->
![Deluge](../../docs/images/DEL001.png){ .app-logo }
<!--- section image STOP from tools/include/images/DEL001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://deluge-torrent.org/userguide/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8112`


<!--- header START from tools/include/markdown/DEL001-header.md --->
Deluge⁠ 是一款轻量级、自由软件、跨平台的 BitTorrent 客户端。

<!--- header STOP from tools/include/markdown/DEL001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Deluge** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://deluge-torrent.org/userguide/)。

~~~ custombash title="CLI install"
armbian-config --cmd DEL001
~~~


<!--- footer START from tools/include/markdown/DEL001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：默认用户/密码 admin/deluge

=== "目录"

    - 安装目录：`/armbian/deluge`
    - 站点配置目录：`/armbian/deluge/config`
    - 下载目录：`/armbian/deluge/downloads`

=== "查看日志"

    ```sh
    docker logs -f deluge
    ```

<!--- footer STOP from tools/include/markdown/DEL001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_deluge install` |
| 移除 Deluge | `armbian-config --api module_deluge remove` |
| 清除 Deluge（含数据文件夹） | `armbian-config --api module_deluge purge` |
| 状态 | `armbian-config --api module_deluge status` |
| 帮助 | `armbian-config --api module_deluge help` |

---

_Armbian [影视、剧集、音乐与字幕下载应用](downloaders.md) 软件的一部分。_