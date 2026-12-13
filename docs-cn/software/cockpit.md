---
title: "Cockpit"
seo_title: "在 Armbian 上安装 Cockpit"
description: "在 Armbian 上安装并运行 Cockpit——Cockpit 操作系统与虚拟机管理工具。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/CPT001.png
category: "Management"
comments: true
---

> 译自 [docs/software/cockpit.md](../../docs/software/cockpit.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Cockpit


<!--- section image START from tools/include/images/CPT001.png --->
![Cockpit](../../docs/images/CPT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/CPT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://cockpit-project.org/guide/latest/) · :material-lan-connect:{ title="Access port" } `https://<your.IP>:9890`


<!--- header START from tools/include/markdown/CPT001-header.md --->
Cockpit 是一个基于 Web 的服务器图形界面，面向所有用户设计。

以下是在每台运行 Cockpit 的主机上可执行任务的一个子集

- 查看和修改网络设置
- 配置防火墙
- 管理存储（包括 RAID 和 LUKS 分区）
- 创建和管理虚拟机
- 下载和运行容器
- 浏览和搜索系统日志
- 查看系统硬件
- 升级软件
- 管理用户账户
- 查看并与基于 systemd 的服务交互
- 在本地 Web 浏览器中使用远程服务器上的终端
- 在多台 Cockpit 服务器之间切换

<!--- header STOP from tools/include/markdown/CPT001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Management → Cockpit** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://cockpit-project.org/guide/latest/)。

~~~ custombash title="CLI install"
armbian-config --cmd CPT001
~~~


<!--- footer START from tools/include/markdown/CPT001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：你的系统登录凭据

=== "视频教程"

    <iframe width="1200" height="676" src="https://www.youtube.com/embed/L9fMWCRcqIE" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<!--- footer STOP from tools/include/markdown/CPT001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_cockpit install` |
| 移除 Cockpit | `armbian-config --api module_cockpit remove` |
| 清除 Cockpit（含虚拟机） | `armbian-config --api module_cockpit purge` |
| 状态 | `armbian-config --api module_cockpit status` |
| 帮助 | `armbian-config --api module_cockpit help` |

---

_Armbian [远程文件与管理工具](management.md) 软件的一部分。_