---
title: "Domoticz"
seo_title: "在 Armbian 上安装 Domoticz"
description: "在 Armbian 上安装并运行 Domoticz——开源的 Domoticz 家庭自动化。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/DOM001.png
category: "HomeAutomation"
comments: true
---

> 译自 [docs/software/domoticz.md](../../docs/software/domoticz.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Domoticz


<!--- section image START from tools/include/images/DOM001.png --->
![Domoticz](../../docs/images/DOM001.png){ .app-logo }
<!--- section image STOP from tools/include/images/DOM001.png --->


<span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://wiki.domoticz.com) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8780`


<!--- header START from tools/include/markdown/DOM001-header.md --->
Domoticz 是一个开源的家庭自动化平台，让你能够控制和监测家中的智能设备。它支持范围广泛的设备，包括灯光、传感器、恒温器和摄像头。通过其 Web 界面或移动应用，你可以设置自动化规则和计划，获得更大的便利和能源效率。它可定制、灵活，并且可以运行在 Armbian 支持的多种硬件平台上。

=== "访问 Web 界面"

    - 用户名/密码：admin / domoticz

=== "目录"

    - 配置目录：`/armbian/domoticz`

=== "高级设置"

    - 默认启用将主 USB 设备（`/dev/ttyUSB0`）直通给 Docker 容器
    - 如需更复杂的设置，请遵循这份详尽的指南：<https://wiki.domoticz.com/Main_Page>

<!--- header STOP from tools/include/markdown/DOM001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Home Automation → Domoticz** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://wiki.domoticz.com)。

~~~ custombash title="CLI install"
armbian-config --cmd DOM001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_domoticz install` |
| 移除 Domoticz | `armbian-config --api module_domoticz remove` |
| 清除 Domoticz（含数据文件夹） | `armbian-config --api module_domoticz purge` |
| 状态 | `armbian-config --api module_domoticz status` |
| 帮助 | `armbian-config --api module_domoticz help` |

---

_Armbian [控制家用电器的家庭自动化](home-automation.md) 软件的一部分。_