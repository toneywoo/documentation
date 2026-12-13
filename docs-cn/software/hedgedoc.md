---
title: "HedgeDoc"
seo_title: "在 Armbian 上安装 HedgeDoc"
description: "在 Armbian 上安装并运行 HedgeDoc——HedgeDoc 协作 Markdown 编辑器安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/HDOC01.png
category: "WebHosting"
comments: true
---

> 译自 [docs/software/hedgedoc.md](../../docs/software/hedgedoc.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# HedgeDoc


<!--- section image START from tools/include/images/HDOC01.png --->
![HedgeDoc](../../docs/images/HDOC01.png){ .app-logo }
<!--- section image STOP from tools/include/images/HDOC01.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.hedgedoc.org/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:3100`


<!--- header START from tools/include/markdown/HDOC01-header.md --->
HedgeDoc 是一款功能强大、可本地托管的基于 Web 的协作 Markdown 编辑器。它让你能够实时创建、编辑和分享文档，支持实时协作、版本历史和轻松发布的团队协同。这款自托管应用为编写笔记、文档和知识库提供了灵活且安全的环境，是协作文本编辑与文档管理的完整方案。

<!--- header STOP from tools/include/markdown/HDOC01-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Web Hosting → HedgeDoc** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://docs.hedgedoc.org/)。

~~~ custombash title="CLI install"
armbian-config --cmd HDOC01
~~~


<!--- footer START from tools/include/markdown/HDOC01-footer.md --->
=== "访问 Web 界面"

    Web 界面可通过端口 **3100** 访问：

    - URL：`http://<your.IP>:3100`

=== "目录"

    - 安装目录：`/armbian/hedgedoc`

=== "查看日志"

    ```sh
    docker logs -f hedgedoc
    ```

<!--- footer STOP from tools/include/markdown/HDOC01-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_hedgedoc install` |
| 移除 HedgeDoc | `armbian-config --api module_hedgedoc remove` |
| 清除 HedgeDoc（含数据文件夹） | `armbian-config --api module_hedgedoc purge` |
| 状态 | `armbian-config --api module_hedgedoc status` |
| 帮助 | `armbian-config --api module_hedgedoc help` |

---

_Armbian [Web 服务器、LEMP、反向代理、Let's Encrypt SSL](web-hosting.md) 软件的一部分。_