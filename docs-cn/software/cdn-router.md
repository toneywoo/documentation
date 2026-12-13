---
title: "CDN router"
seo_title: "在 Armbian 上安装 CDN router"
description: "在 Armbian 上安装并运行 CDN router——仓库镜像自动化路由。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/ART001.png
category: "Armbian"
comments: true
---

> 译自 [docs/software/cdn-router.md](../../docs/software/cdn-router.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# CDN router


<!--- section image START from tools/include/images/ART001.png --->
![CDN router](../../docs/images/ART001.png){ .app-logo }
<!--- section image STOP from tools/include/images/ART001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">aarch64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://forum.armbian.com/)


<!--- header START from tools/include/markdown/ART001-header.md --->
Armbian Router 是一套智能重定向系统，通过自动将用户导向最佳可用镜像来优化文件下载。它根据地理位置、服务器健康状况和文件可用性评估每个下载请求，确保更快的下载、均衡的负载分布和高可用性。这项核心服务支撑着 Armbian 的可扩展镜像网络，无缝调度流量，提升全球最终用户的性能与可靠性。

<!--- header STOP from tools/include/markdown/ART001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Armbian → CDN router** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://forum.armbian.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd ART001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_armbianrouter install` |
| 移除 CDN router | `armbian-config --api module_armbianrouter remove` |

---

_Armbian [Armbian 基础设施服务](armbian.md) 软件的一部分。_