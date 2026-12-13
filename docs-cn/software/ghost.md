---
title: "Ghost"
seo_title: "在 Armbian 上安装 Ghost"
description: "在 Armbian 上安装并运行 Ghost——Ghost CMS 安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/GHOST1.png
category: "WebHosting"
comments: true
---

> 译自 [docs/software/ghost.md](../../docs/software/ghost.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Ghost


<!--- section image START from tools/include/images/GHOST1.png --->
![Ghost](../../docs/images/GHOST1.png){ .app-logo }
<!--- section image STOP from tools/include/images/GHOST1.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://ghost.org/docs/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:9190`


<!--- header START from tools/include/markdown/GHOST1-header.md --->
Ghost 是一个强大的开源发布平台，专为专业出版、newsletter 和现代博客而设计。它构建于 Node.js 之上，提供干净、快速、可定制的 CMS 体验。

<!--- header STOP from tools/include/markdown/GHOST1-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Web Hosting → Ghost** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://ghost.org/docs/)。

~~~ custombash title="CLI install"
armbian-config --cmd GHOST1
~~~


<!--- footer START from tools/include/markdown/GHOST1-footer.md --->
=== "配置"

    初始设置包括：

    - 首次运行时自动完成数据库 schema 设置
    - 通过 Web 界面创建管理员账户
    - 默认端口：`9190`
    - 管理员 URL：`http://<your.IP>:9190/ghost`（或位于 SWAG 等反向代理之后）
    - 站点：`http://<your.IP>:9190`

=== "目录"

    - 安装目录：`/armbian/ghost`

=== "查看日志"

    ```sh
    docker logs -f ghost
    ```

<!--- footer STOP from tools/include/markdown/GHOST1-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_ghost install` |
| 移除 Ghost CMS | `armbian-config --api module_ghost remove` |
| 清除 Ghost CMS（含数据文件夹） | `armbian-config --api module_ghost purge` |
| 状态 | `armbian-config --api module_ghost status` |
| 帮助 | `armbian-config --api module_ghost help` |

---

_Armbian [Web 服务器、LEMP、反向代理、Let's Encrypt SSL](web-hosting.md) 软件的一部分。_