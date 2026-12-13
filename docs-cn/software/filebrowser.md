---
title: "Filebrowser"
seo_title: "在 Armbian 上安装 Filebrowser"
description: "在 Armbian 上安装并运行 Filebrowser——Filebrowser 提供可通过浏览器访问的基于 Web 的文件管理器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/FIL001.png
category: "Media"
comments: true
---

> 译自 [docs/software/filebrowser.md](../../docs/software/filebrowser.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Filebrowser


<!--- section image START from tools/include/images/FIL001.png --->
![Filebrowser](../../docs/images/FIL001.png){ .app-logo }
<!--- section image STOP from tools/include/images/FIL001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://filebrowser.org/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8095`


<!--- header START from tools/include/markdown/FIL001-header.md --->
**Filebrowser** 是一款轻量的基于 Web 的文件管理器，让你通过任何浏览器直接访问自己的文件。它允许用户上传、删除、预览、重命名文件和文件夹并进行整理——所有操作都通过一个简洁、响应式的界面完成。

**主要功能**

- 现代且直观的 Web 界面
- 带基于角色的访问控制的用户管理
- 文件上传、下载、分享与预览
- 自定义品牌支持
- 可配置的目录访问
- 可作为单一二进制文件或 Docker 容器运行

官方网站：[https://filebrowser.org](https://filebrowser.org)

<!--- header STOP from tools/include/markdown/FIL001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Filebrowser** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://filebrowser.org/)。

~~~ custombash title="CLI install"
armbian-config --cmd FIL001
~~~


<!--- footer START from tools/include/markdown/FIL001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / admin

=== "目录"

    - 安装目录：`/armbian/filebrowser`
    - 根目录：`/armbian/filebrowser/srv`
    - 数据库目录：`/armbian/filebrowser/database`
    - 配置文件：`/armbian/filebrowser/filebrowser.json`
    - 品牌目录：`/armbian/filebrowser/branding`

=== "查看日志"

    ```sh
    docker logs -f filebrowser
    ```

<!--- footer STOP from tools/include/markdown/FIL001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_filebrowser install` |
| 移除 Filebrowser 容器 | `armbian-config --api module_filebrowser remove` |
| 清除 Filebrowser 容器（含数据文件夹） | `armbian-config --api module_filebrowser purge` |
| 状态 | `armbian-config --api module_filebrowser status` |
| 帮助 | `armbian-config --api module_filebrowser help` |

---

_Armbian [媒体服务器、整理器与编辑器](media.md) 软件的一部分。_