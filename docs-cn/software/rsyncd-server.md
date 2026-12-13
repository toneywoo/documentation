---
title: "Rsyncd server"
seo_title: "在 Armbian 上安装 Rsyncd server"
description: "在 Armbian 上安装并运行 Rsyncd server——Rsyncd 服务器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/RSD001.png
category: "Armbian"
comments: true
---

> 译自 [docs/software/rsyncd-server.md](../../docs/software/rsyncd-server.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Rsyncd server


<!--- section image START from tools/include/images/RSD001.png --->
![Rsyncd server](../../docs/images/RSD001.png){ .app-logo }
<!--- section image STOP from tools/include/images/RSD001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">aarch64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://forum.armbian.com/)


从 **[armbian-config](../../config/index.md) → Software → Armbian → Rsyncd server** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://forum.armbian.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd RSD001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_armbian_rsyncd install` |
| 移除 Armbian rsyncd 服务器 | `armbian-config --api module_armbian_rsyncd remove` |

---

_Armbian [Armbian infrastructure services](armbian.md) 软件板块的一部分。_