---
title: "Docker"
seo_title: "在 Armbian 上安装 Docker"
description: "在 Armbian 上安装并运行 Docker——Docker 帮助开发者在任意位置构建、共享、运行和验证应用，无需繁琐的环境配置或管理。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/CON001.png
category: "Containers"
comments: true
---

> 译自 [docs/software/docker.md](../../docs/software/docker.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Docker


Docker 帮助开发者在任意位置构建、共享、运行和验证应用——无需繁琐的环境配置或管理。


<!--- section image START from tools/include/images/CON001.png --->
![Docker](../../docs/images/CON001.png){ .app-logo }
<!--- section image STOP from tools/include/images/CON001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.docker.com)


从 **[armbian-config](../../config/index.md) → Software → Containers → Docker** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://docs.docker.com)。

~~~ custombash title="CLI install"
armbian-config --cmd CON001
~~~


<!--- footer START from tools/include/markdown/CON001-footer.md --->
Docker 是什么？Docker 帮助开发者在任意位置构建、共享、运行和验证应用——无需繁琐的环境配置或管理。

<!--- footer STOP from tools/include/markdown/CON001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_docker install` |
| 移除 Docker | `armbian-config --api module_docker remove` |
| 清除 Docker（含所有镜像、容器与卷） | `armbian-config --api module_docker purge` |
| 状态 | `armbian-config --api module_docker status` |
| 帮助 | `armbian-config --api module_docker help` |

---

_Armbian [Docker 容器化与 KVM 虚拟机](containers.md) 软件的一部分。_