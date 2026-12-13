---
title: "Grafana"
seo_title: "在 Armbian 上安装 Grafana"
description: "在 Armbian 上安装并运行 Grafana——Grafana 数据分析。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/GRA001.png
category: "Monitoring"
comments: true
---

> 译自 [docs/software/grafana.md](../../docs/software/grafana.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Grafana


<!--- section image START from tools/include/images/GRA001.png --->
![Grafana](../../docs/images/GRA001.png){ .app-logo }
<!--- section image STOP from tools/include/images/GRA001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://grafana.com/docs/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:3022`


<!--- header START from tools/include/markdown/GRA001-header.md --->
Grafana 是一款跨平台的开源分析与交互式可视化 Web 应用。连接受支持的数据源后，它可以在 Web 上生成图表、图形和告警。
<!--- header STOP from tools/include/markdown/GRA001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Monitoring → Grafana** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://grafana.com/docs/)。

~~~ custombash title="CLI install"
armbian-config --cmd GRA001
~~~


<!--- footer START from tools/include/markdown/GRA001-footer.md --->
=== "目录"

    - 安装目录：`/armbian/grafana`

=== "查看日志"

    ```sh
    docker logs -f grafana
    ```

<!--- footer STOP from tools/include/markdown/GRA001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_grafana install` |
| 移除 Grafana | `armbian-config --api module_grafana remove` |
| 清除 Grafana（含数据文件夹） | `armbian-config --api module_grafana purge` |
| 状态 | `armbian-config --api module_grafana status` |
| 帮助 | `armbian-config --api module_grafana help` |

---

_Armbian [实时监控、指标采集与运行状态](monitoring.md) 软件的一部分。_