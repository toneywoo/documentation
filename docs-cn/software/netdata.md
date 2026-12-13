---
title: "Netdata"
seo_title: "在 Armbian 上安装 Netdata"
description: "在 Armbian 上安装并运行 Netdata——实时监控指标。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/NTD001.png
category: "Monitoring"
comments: true
---

> 译自 [docs/software/netdata.md](../../docs/software/netdata.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Netdata


<!--- section image START from tools/include/images/NTD001.png --->
![Netdata](../../docs/images/NTD001.png){ .app-logo }
<!--- section image STOP from tools/include/images/NTD001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://learn.netdata.cloud/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:19999`


<!--- header START from tools/include/markdown/NTD001-header.md --->
Netdata 是一款部分开源的工具，用于收集实时指标，如 CPU 使用率、磁盘活动、带宽用量、网站访问量等，并以实时、易于解读的图表将其展示出来。

<!--- header STOP from tools/include/markdown/NTD001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Monitoring → Netdata** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://learn.netdata.cloud/)。

~~~ custombash title="CLI install"
armbian-config --cmd NTD001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_netdata install` |
| 移除 Netdata | `armbian-config --api module_netdata remove` |
| 清除 Netdata（含数据文件夹） | `armbian-config --api module_netdata purge` |
| 状态 | `armbian-config --api module_netdata status` |
| 帮助 | `armbian-config --api module_netdata help` |

---

_Armbian [实时监控、指标收集与在线状态](monitoring.md) 软件板块的一部分。_