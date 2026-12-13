---
title: "openHAB"
seo_title: "在 Armbian 上安装 openHAB"
description: "在 Armbian 上安装并运行 openHAB——openHAB 赋能智能家居。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/HAB001.png
category: "HomeAutomation"
comments: true
---

> 译自 [docs/software/openhab.md](../../docs/software/openhab.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# openHAB


openHAB 赋能智能家居


<!--- section image START from tools/include/images/HAB001.png --->
![openHAB](../../docs/images/HAB001.png){ .app-logo }
<!--- section image STOP from tools/include/images/HAB001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://www.openhab.org/docs/tutorial) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:2080`


从 **[armbian-config](../../config/index.md) → Software → Home Automation → openHAB** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://www.openhab.org/docs/tutorial)。

~~~ custombash title="CLI install"
armbian-config --cmd HAB001
~~~


<!--- footer START from tools/include/markdown/HAB001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：在首次登录 Web 界面时设置

=== "目录"

    - 安装目录：`/armbian/openhab`
    - 站点配置目录：`/armbian/openhab/conf`
    - 用户数据目录：`/armbian/openhab/userdata`
    - addons 目录：`/armbian/openhab/addons`

    另见 [openHAB 文件位置](https://www.openhab.org/docs/installation/linux.html#file-locations)。

=== "查看日志"

    ```sh
    docker logs -f openhab
    ```

<!--- footer STOP from tools/include/markdown/HAB001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_openhab install` |
| 移除 openHAB | `armbian-config --api module_openhab remove` |
| 清除 openHAB（含数据文件夹） | `armbian-config --api module_openhab purge` |
| 状态 | `armbian-config --api module_openhab status` |
| 帮助 | `armbian-config --api module_openhab help` |

---

_Armbian [Home Automation for control home appliances](home-automation.md) 软件板块的一部分。_