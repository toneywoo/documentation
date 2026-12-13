---
title: "Stirling"
seo_title: "在 Armbian 上安装 Stirling"
description: "在 Armbian 上安装并运行 Stirling——Stirling PDF 查看与编辑 PDF 文件的工具。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/STR001.png
category: "Media"
comments: true
---

> 译自 [docs/software/stirling.md](../../docs/software/stirling.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Stirling


<!--- section image START from tools/include/images/STR001.png --->
![Stirling](../../docs/images/STR001.png){ .app-logo }
<!--- section image STOP from tools/include/images/STR001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.stirlingpdf.com) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8075`


<!--- header START from tools/include/markdown/STR001-header.md --->
Stirling-PDF 是一个基于 Docker 的健壮、本地托管的 Web PDF 处理工具。它能让你对 PDF 文件执行各种操作，包括拆分、合并、转换、重新组织、添加图片、旋转、压缩等。这个本地托管的 Web 应用已发展出一套全面的功能，满足你的各种 PDF 需求。

<!--- header STOP from tools/include/markdown/STR001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Stirling** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://docs.stirlingpdf.com)。

~~~ custombash title="CLI install"
armbian-config --cmd STR001
~~~


<!--- footer START from tools/include/markdown/STR001-footer.md --->
=== "目录"

    - 安装目录：`/armbian/stirling`

=== "查看日志"

    ```sh
    docker logs -f stirling-pdf
    ```

<!--- footer STOP from tools/include/markdown/STR001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_stirling install` |
| 移除 Stirling PDF | `armbian-config --api module_stirling remove` |
| 清除 Stirling PDF（含数据文件夹） | `armbian-config --api module_stirling purge` |
| 状态 | `armbian-config --api module_stirling status` |
| 帮助 | `armbian-config --api module_stirling help` |

---

_Armbian [Media servers, organizers and editors](media.md) 软件板块的一部分。_