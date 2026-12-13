---
title: "OMV"
seo_title: "在 Armbian 上安装 OMV"
description: "在 Armbian 上安装并运行 OMV——使用 OpenMediaVault 部署 NAS。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/OMV001.png
category: "Media"
comments: true
---

> 译自 [docs/software/omv.md](../../docs/software/omv.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# OMV


<!--- section image START from tools/include/images/OMV001.png --->
![OMV](../../docs/images/OMV001.png){ .app-logo }
<!--- section image STOP from tools/include/images/OMV001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">amd64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">i386</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.openmediavault.org/en/stable/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:80`


<!--- header START from tools/include/markdown/OMV001-header.md --->
OpenMediaVault（OMV）是一个功能强大、开源的网络附加存储（NAS）操作系统，构建于 Debian Linux 分发版之上。它旨在提供一个简单直观的基于 Web 的界面来管理存储设备与网络服务，非常适合家庭用户、小型办公室，以及寻求可定制且高效的 NAS 方案的进阶用户。

OMV 支持丰富的特性，包括各种文件系统（EXT4、XFS、BTRFS 等）、软件 RAID 配置、计划备份，以及用户和组管理。它支持常见网络协议，如 SMB/CIFS（Windows 文件共享）、NFS、FTP 和 SSH，实现跨不同平台的无缝文件访问。

凭借模块化设计，OpenMediaVault 可以通过插件轻松扩展，让用户添加 Docker 支持、媒体服务器、云同步工具、BitTorrent 客户端等功能。该系统以稳定性和易用性为设计目标，定期更新，并有强大的社区支持开发与故障排查。

无论用在专用服务器、Raspberry Pi 还是虚拟化硬件上，OMV 都提供了一种灵活可靠的方式来构建你自己的定制 NAS。  

**警告**：安装仅适用于基于 Debian（bookworm）的 Armbian 镜像。
<!--- header STOP from tools/include/markdown/OMV001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → OMV** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://docs.openmediavault.org/en/stable/)。

~~~ custombash title="CLI install"
armbian-config --cmd OMV001
~~~


<!--- footer START from tools/include/markdown/OMV001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / openmediavault（首次登录后修改）

=== "目录"

    - 默认配置目录：`/etc/openmediavault/`
    - 共享文件夹基础路径：`/srv/dev-disk-by-.../`
    - 插件数据目录可能因服务而异（例如 Docker、SMB 等）

=== "用法"

    - 使用 Web 界面配置存储、用户、服务和插件
    - 创建共享文件夹并启用 SMB/NFS，以便通过网络访问文件
    - 从仪表板监控系统状态、性能和日志

=== "插件与附加组件"

    OpenMediaVault 支持大量社区插件：

    - 通过 `openmediavault-compose` 或 `omv-extras` 获得 Docker 支持
    - 媒体服务器（例如 Plex、Jellyfin）
    - 备份工具（例如 rsync、USB 备份）
    - 云同步（例如 Rclone）

    启用 OMV-Extras 后，通过 Web 界面安装插件。

=== "查看日志"

    ```sh
    journalctl -u openmediavault-engined
    tail -f /var/log/syslog
    ```

<!--- footer STOP from tools/include/markdown/OMV001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_omv install` |
| 移除 OpenMediaVault | `armbian-config --api module_omv remove` |
| 状态 | `armbian-config --api module_omv status` |
| 帮助 | `armbian-config --api module_omv help` |

---

_Armbian [Media servers, organizers and editors](media.md) 软件板块的一部分。_