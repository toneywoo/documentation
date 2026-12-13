---
title: "iptraf-ng"
seo_title: "在 Armbian 上安装 iptraf-ng"
description: "在 Armbian 上安装并运行 iptraf-ng——iptraf-ng IP 局域网监控。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/IPT001.png
category: "Netconfig"
comments: true
---

> 译自 [docs/software/iptraf-ng.md](../../docs/software/iptraf-ng.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# iptraf-ng


iptraf-ng IP 局域网监控


<!--- section image START from tools/include/images/IPT001.png --->
![iptraf-ng](../../docs/images/IPT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/IPT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://netbox.readthedocs.io/en/stable/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8222`


从 **[armbian-config](../../config/index.md) → Software → Netconfig → iptraf-ng** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://netbox.readthedocs.io/en/stable/)。

~~~ custombash title="iptraf-ng IP LAN monitor"
armbian-config --cmd IPT001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_netbox install` |
| 移除 | `armbian-config --api module_netbox remove` |
| 清除 | `armbian-config --api module_netbox purge` |
| 状态 | `armbian-config --api module_netbox status` |
| 帮助 | `armbian-config --api module_netbox help` |

---

_Armbian [用于测量负载与带宽的控制台网络工具](netconfig.md) 软件的一部分。_