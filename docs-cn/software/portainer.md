---
title: "Portainer"
seo_title: "在 Armbian 上安装 Portainer"
description: "在 Armbian 上安装并运行 Portainer——Portainer 容器管理平台。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/POR001.png
category: "Containers"
comments: true
---

> 译自 [docs/software/portainer.md](../../docs/software/portainer.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Portainer


<!--- section image START from tools/include/images/POR001.png --->
![Portainer](../../docs/images/POR001.png){ .app-logo }
<!--- section image STOP from tools/include/images/POR001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.portainer.io/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:9000`


<!--- header START from tools/include/markdown/POR001-header.md --->
Portainer 通过 Portainer Web 界面简化你的 Docker 容器管理。它能更快地部署应用，并提供实时可见性。

<!--- header STOP from tools/include/markdown/POR001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Containers → Portainer** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://docs.portainer.io/)。

~~~ custombash title="CLI install"
armbian-config --cmd POR001
~~~


<!--- footer START from tools/include/markdown/POR001-footer.md --->


<!--- footer STOP from tools/include/markdown/POR001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_portainer install` |
| 清除 Portainer（含数据文件夹） | `armbian-config --api module_portainer remove` |
| 清除 | `armbian-config --api module_portainer purge` |
| 状态 | `armbian-config --api module_portainer status` |
| 帮助 | `armbian-config --api module_portainer help` |

---

_Armbian [Docker containerization and KVM virtual machines](containers.md) 软件板块的一部分。_