---
title: "Prometheus"
seo_title: "在 Armbian 上安装 Prometheus"
description: "在 Armbian 上安装并运行 Prometheus——Prometheus 监控与告警工具包。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/PRO001.png
category: "Monitoring"
comments: true
---

> 译自 [docs/software/prometheus.md](../../docs/software/prometheus.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Prometheus


<!--- section image START from tools/include/images/PRO001.png --->
![Prometheus](../../docs/images/PRO001.png){ .app-logo }
<!--- section image STOP from tools/include/images/PRO001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://prometheus.io/docs/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:9191`


<!--- header START from tools/include/markdown/PRO001-header.md --->
Prometheus 是一个开源的监控与告警工具包，专为可靠性和可扩展性而设计。它收集并存储时间序列数据，提供强大的查询能力，并能基于既定条件发出实时告警。Prometheus 常用于云和容器化环境，与 Kubernetes 及其他现代基础设施无缝集成。

<!--- header STOP from tools/include/markdown/PRO001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Monitoring → Prometheus** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://prometheus.io/docs/)。

~~~ custombash title="CLI install"
armbian-config --cmd PRO001
~~~


<!--- footer START from tools/include/markdown/PRO001-footer.md --->
=== "目录"

    - 配置目录：`/armbian/prometheus`

=== "查看日志"

    ```sh
    docker logs -f prometheus
    ```

<!--- footer STOP from tools/include/markdown/PRO001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_prometheus install` |
| 移除 Prometheus | `armbian-config --api module_prometheus remove` |
| 清除 Prometheus（含数据文件夹） | `armbian-config --api module_prometheus purge` |
| 状态 | `armbian-config --api module_prometheus status` |
| 帮助 | `armbian-config --api module_prometheus help` |

---

_Armbian [实时监控、指标收集与在线状态](monitoring.md) 软件板块的一部分。_