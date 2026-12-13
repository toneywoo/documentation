---
title: "Hastebin"
seo_title: "在 Armbian 上安装 Hastebin"
description: "在 Armbian 上安装并运行 Hastebin——Hastebin 粘贴板服务器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/HPS001.png
category: "Media"
comments: true
---

> 译自 [docs/software/hastebin.md](../../docs/software/hastebin.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Hastebin


<!--- section image START from tools/include/images/HPS001.png --->
![Hastebin](../../docs/images/HPS001.png){ .app-logo }
<!--- section image STOP from tools/include/images/HPS001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/rpardini/ansi-hastebin) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:7777`


<!--- header START from tools/include/markdown/HPS001-header.md --->
Hastebin 是一款快速、简单的自托管粘贴板（pastebin）服务器。它允许用户通过 Web 界面或 API 快速分享文本片段，例如日志、代码或笔记。Hastebin 轻量、易于用 Docker 部署，非常适合需要私有、临时粘贴存储的团队。

<!--- header STOP from tools/include/markdown/HPS001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Hastebin** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://github.com/rpardini/ansi-hastebin)。

~~~ custombash title="CLI install"
armbian-config --cmd HPS001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_hastebin install` |
| 移除 Hastebin | `armbian-config --api module_hastebin remove` |
| 清除 Hastebin（含数据文件夹） | `armbian-config --api module_hastebin purge` |
| 状态 | `armbian-config --api module_hastebin status` |
| 帮助 | `armbian-config --api module_hastebin help` |

---

_Armbian [媒体服务器、整理器与编辑器](media.md) 软件的一部分。_