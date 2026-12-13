---
title: "NetAlertX"
seo_title: "在 Armbian 上安装 NetAlertX"
description: "在 Armbian 上安装并运行 NetAlertX——NetAlertX 网络扫描器与通知框架。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/NAX001.png
category: "Monitoring"
comments: true
---

> 译自 [docs/software/netalertx.md](../../docs/software/netalertx.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# NetAlertX


<!--- section image START from tools/include/images/NAX001.png --->
![NetAlertX](../../docs/images/NAX001.png){ .app-logo }
<!--- section image STOP from tools/include/images/NAX001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://netalertx.com) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:20211`


<!--- header START from tools/include/markdown/NAX001-header.md --->
NetAlertX 是一款开源的网络监控与入侵检测工具，旨在让你对 Wi-Fi 或局域网（LAN）中的情况了如指掌。它会扫描网络中已连接的设备，并在检测到新设备或未知设备时向你发出警报，帮助你监控未授权访问、维护网络安全。

**主要特性：**

- **定时网络扫描：**定期扫描网络，检测新设备、重新连接、断开连接以及 IP 地址变化。

- **广泛的通知支持：**与 80 多种通知服务集成，包括电子邮件、Telegram、Pushover 和 NTFY，确保你能及时收到网络变化的警报。

- **网络可视化：**提供用户友好的界面来可视化整个网络，增强安全性并简化管理。

- **多网络监控：**支持多个网络实例的同步，跨不同设备厂商提供跨网络的可见性。

- **Home Assistant 集成：**与 Home Assistant 无缝集成，支持高级自动化工作流与智能家居集成。

- **可定制插件：**允许用户开发自定义插件，附带自动生成的用户界面和内置通知系统，让工具贴合特定的网络监控需求。

NetAlertX 正在积极维护，支持多种安装方式，包括 Docker 和裸机部署。它是维护网络健康、在问题升级之前加以预防的主动式解决方案，让个人和小型企业都能安心。

更多信息与安装指南，请访问官方 [NetAlertX 文档](https://jokob-sk.github.io/NetAlertX/)。 

<!--- header STOP from tools/include/markdown/NAX001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Monitoring → NetAlertX** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://netalertx.com)。

~~~ custombash title="CLI install"
armbian-config --cmd NAX001
~~~


<!--- footer START from tools/include/markdown/NAX001-footer.md --->
=== "目录"

    - 配置目录：`/armbian/netalertx/config`

=== "查看日志"

    ```sh
    docker logs -f netalertx
    ```

<!--- footer STOP from tools/include/markdown/NAX001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_netalertx install` |
| 移除 NetAlertX 网络扫描器 | `armbian-config --api module_netalertx remove` |
| 清除 NetAlertX 网络扫描器（含数据文件夹） | `armbian-config --api module_netalertx purge` |
| 状态 | `armbian-config --api module_netalertx status` |
| 帮助 | `armbian-config --api module_netalertx help` |

---

_Armbian [实时监控、指标收集与在线状态](monitoring.md) 软件板块的一部分。_