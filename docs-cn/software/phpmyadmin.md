---
title: "phpMyAdmin"
seo_title: "在 Armbian 上安装 phpMyAdmin"
description: "在 Armbian 上安装并运行 phpMyAdmin——phpMyAdmin Web 界面管理器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/MYA001.png
category: "Database"
comments: true
---

> 译自 [docs/software/phpmyadmin.md](../../docs/software/phpmyadmin.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# phpMyAdmin


phpMyAdmin Web 界面管理器


<!--- section image START from tools/include/images/MYA001.png --->
![phpMyAdmin](../../docs/images/MYA001.png){ .app-logo }
<!--- section image STOP from tools/include/images/MYA001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://www.phpmyadmin.net/docs/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8071`


从 **[armbian-config](../../config/index.md) → Software → Database → phpMyAdmin** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://www.phpmyadmin.net/docs/)。

~~~ custombash title="CLI install"
armbian-config --cmd MYA001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_phpmyadmin install` |
| 移除 phpMyAdmin | `armbian-config --api module_phpmyadmin remove` |
| 清除 phpMyAdmin（含数据文件夹） | `armbian-config --api module_phpmyadmin purge` |
| 状态 | `armbian-config --api module_phpmyadmin status` |
| 帮助 | `armbian-config --api module_phpmyadmin help` |

---

_Armbian [SQL database servers and web interface managers](database.md) 软件板块的一部分。_