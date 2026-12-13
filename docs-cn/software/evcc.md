---
title: "EVCC"
seo_title: "在 Armbian 上安装 EVCC"
description: "在 Armbian 上安装并运行 EVCC——太阳能充电自动化。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/EVCC01.png
category: "HomeAutomation"
comments: true
---

> 译自 [docs/software/evcc.md](../../docs/software/evcc.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# EVCC


<!--- section image START from tools/include/images/EVCC01.png --->
![EVCC](../../docs/images/EVCC01.png){ .app-logo }
<!--- section image STOP from tools/include/images/EVCC01.png --->


<span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.evcc.io/en) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:7070`


<!--- header START from tools/include/markdown/EVCC01-header.md --->
evcc 是一套聚焦电动出行的能源管理系统。该软件控制你的 EV 充电器或智能插座。它与你的车辆、逆变器或家庭储能设备通信，做出智能的充电决策。该软件为开源，由社区驱动。

<!--- header STOP from tools/include/markdown/EVCC01-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Home Automation → EVCC** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://docs.evcc.io/en)。

~~~ custombash title="CLI install"
armbian-config --cmd EVCC01
~~~


<!--- footer START from tools/include/markdown/EVCC01-footer.md --->
=== "访问 Web 界面"

    - 管理员密码在首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/evcc`
    - 站点配置目录：`/armbian/evcc/evcc.yaml`

=== "查看日志"

    ```sh
    docker logs -f evcc
    ```

<!--- footer STOP from tools/include/markdown/EVCC01-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_evcc install` |
| 移除 EVCC - 太阳能充电自动化 | `armbian-config --api module_evcc remove` |
| 清除 EVCC（含数据文件夹） | `armbian-config --api module_evcc purge` |
| 状态 | `armbian-config --api module_evcc status` |
| 帮助 | `armbian-config --api module_evcc help` |

---

_Armbian [控制家用电器的家庭自动化](home-automation.md) 软件的一部分。_