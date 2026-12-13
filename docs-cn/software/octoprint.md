---
title: "OctoPrint"
seo_title: "在 Armbian 上安装 OctoPrint"
description: "在 Armbian 上安装并运行 OctoPrint——OctoPrint 基于 Web 的 3D 打印机管理工具。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/OCT001.png
category: "Printing"
comments: true
---

> 译自 [docs/software/octoprint.md](../../docs/software/octoprint.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# OctoPrint


<!--- section image START from tools/include/images/OCT001.png --->
![OctoPrint](../../docs/images/OCT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/OCT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://transmissionbt.com/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:7981`


<!--- header START from tools/include/markdown/OCT001-header.md --->
OctoPrint 是一款开源的 3D 打印机控制应用，为连接的打印机提供 Web 界面。它显示打印机状态和关键参数，并允许用户安排打印任务、远程控制打印机。
<!--- header STOP from tools/include/markdown/OCT001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Printing → OctoPrint** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://transmissionbt.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd OCT001
~~~


<!--- footer START from tools/include/markdown/OCT001-footer.md --->
=== "目录"

    - 安装目录：`/armbian/octoprint`

=== "查看日志"

    ```sh
    docker logs -f octoprint
    ```

<!--- footer STOP from tools/include/markdown/OCT001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_octoprint install` |
| 移除 OctoPrint | `armbian-config --api module_octoprint remove` |
| 清除 OctoPrint（含数据文件夹） | `armbian-config --api module_octoprint purge` |
| 状态 | `armbian-config --api module_octoprint status` |
| 帮助 | `armbian-config --api module_octoprint help` |

---

_Armbian [打印与 3D 打印工具](printing.md) 软件板块的一部分。_