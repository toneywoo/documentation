---
title: "Samba"
seo_title: "在 Armbian 上安装 Samba"
description: "在 Armbian 上安装并运行 Samba——SAMBA 远程文件共享。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/SMB001.png
category: "Management"
comments: true
---

> 译自 [docs/software/samba.md](../../docs/software/samba.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Samba


<!--- section image START from tools/include/images/SMB001.png --->
![Samba](../../docs/images/SMB001.png){ .app-logo }
<!--- section image STOP from tools/include/images/SMB001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">aarch64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://forum.armbian.com/)


<!--- header START from tools/include/markdown/SMB001-header.md --->
Samba 是一个开源软件套件，可实现 Linux/Unix 服务器与 Windows 客户端之间无缝的文件和打印机共享。它允许 Linux 机器在 Windows 网络环境中充当域控制器、文件服务器或打印服务器，支持跨平台互操作。

<!--- header STOP from tools/include/markdown/SMB001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Management → Samba** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://forum.armbian.com/)。

~~~ custombash title="SAMBA Remote File share"
armbian-config --cmd SMB001
~~~


---

_Armbian [Remote File & Management tools](management.md) 软件板块的一部分。_