---
title: "Webmin"
seo_title: "在 Armbian 上安装 Webmin"
description: "在 Armbian 上安装并运行 Webmin——基于 Web 的管理工具。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/WBM001.png
category: "Management"
comments: true
---

> 译自 [docs/software/webmin.md](../../docs/software/webmin.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Webmin


<!--- section image START from tools/include/images/WBM001.png --->
![Webmin](../../docs/images/WBM001.png){ .app-logo }
<!--- section image STOP from tools/include/images/WBM001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">aarch64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://forum.armbian.com/)


<!--- header START from tools/include/markdown/WBM001-header.md --->
Webmin 是一个面向类 Unix 服务器的、基于 Web 的系统管理工具。它提供易用的浏览器界面，用来管理用户、配置服务、编辑文件、监控系统性能，并控制你服务器的几乎每个方面——无需碰命令行。

<!--- header STOP from tools/include/markdown/WBM001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Management → Webmin** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://forum.armbian.com/)。

~~~ custombash title="Webmin web-based management tool"
armbian-config --cmd WBM001
~~~


<!--- footer START from tools/include/markdown/WBM001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：你的系统登录凭据

<!--- footer STOP from tools/include/markdown/WBM001-footer.md --->


---

_Armbian [远程文件与管理工具](management.md) 软件板块的一部分。_