---
title: "Proxmox VE"
seo_title: "在 Armbian 上安装 Proxmox VE"
description: "在 Armbian 上安装并运行 Proxmox VE——Proxmox VE 虚拟化平台（保留 Armbian 内核）。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/PVE001.png
category: "Management"
comments: true
---

> 译自 [docs/software/proxmox-ve.md](../../docs/software/proxmox-ve.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Proxmox VE


<!--- section image START from tools/include/images/PVE001.png --->
![Proxmox VE](../../docs/images/PVE001.png){ .app-logo }
<!--- section image STOP from tools/include/images/PVE001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8006`


<!--- header START from tools/include/markdown/PVE001-header.md --->
[Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment) 是一个完整的开源服务器虚拟化平台，可通过单一集成的 Web 界面运行 **KVM 虚拟机**和 **LXC 容器**。它整合了计算、存储和软件定义网络的工具，让你可以在浏览器中管理整台宿主机——或由其组成的集群。

本模块在 **Debian 13 (trixie)** 上、在 **amd64 与 arm64** 两种架构上，从官方 *no-subscription* 仓库安装 Proxmox VE 9，并且——与上游指南不同——**保留正在运行的 Armbian 内核**，而不是引入 Proxmox 的内核。

*主要特性*

- **KVM 虚拟机**：借助开发板支持 KVM 的 Armbian 内核，获得完整的硬件加速虚拟机。
- **LXC 容器**：与虚拟机并存的轻量、快速的系统容器。
- **Web 管理**：从 `https://<ip>:8006` 管理客户机、存储、备份和网络。
- **ZFS 存储**：安装 ZFS（通过 DKMS，针对 Armbian 内核构建），以便你为虚拟机/容器存储创建 ZFS 存储池和数据集。
- **保留你的内核**：安装 `pve-manager`（无内核依赖）而非 `proxmox-ve` 元包，因此你的 Armbian 内核和 DTB 保持不变。
- **无需订阅**：使用公开的 `pve-no-subscription` 仓库。

---

非常适合把 Armbian 开发板变成轻量级虚拟机监控器（hypervisor），同时不放弃开发板自身的内核和硬件支持。

<!--- header STOP from tools/include/markdown/PVE001-header.md --->


从 **[armbian-config](../config/index.md) → Software → Management → Proxmox VE** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie)。

~~~ custombash title="CLI install"
armbian-config --cmd PVE001
~~~


<!--- footer START from tools/include/markdown/PVE001-footer.md --->
=== "访问 Web 界面"

    - 用户名：`root`（你的系统 root 密码）

    官方文档：<https://pve.proxmox.com/pve-docs/>

=== "运行在 Armbian 内核上"

    本安装有意省略 Proxmox 内核，运行在开发板的
    Armbian 内核上：

    - 只要正在运行的内核提供所需支持（KVM / `/dev/kvm` 以及容器
      cgroups/namespaces），KVM 虚拟机和 LXC 容器即可工作——这些架构的
      Armbian 内核通常都具备这一点。
    - 本模块会为你**安装 ZFS**（通过 DKMS，针对 Armbian
      内核构建），因此 ZFS 存储池开箱即用；只有 ZFS-on-**root**
      （启动）不在支持范围内。

=== "要求"

    - **amd64** 或 **arm64** 上的 **Armbian Trixie**（Debian 13）（由安装程序强制执行）。
    - **建议：**主机名应在 `/etc/hosts` 中解析到一个
      非回环 IP，例如：

        ```text
        192.168.1.50   pve.local pve
        ```

        如果它只解析到回环地址（`127.x` 或 IPv6 `::1`），安装程序会发出
        警告并允许你继续，但在你修正 `/etc/hosts` 之前，Web UI 和集群
        功能可能无法工作。

=== "目录"

    - 配置：`/etc/pve`
    - 集群数据：`/var/lib/pve-cluster`

<!--- footer STOP from tools/include/markdown/PVE001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_proxmox install` |
| 移除 Proxmox VE | `armbian-config --api module_proxmox remove` |
| 清除 Proxmox VE（含集群数据） | `armbian-config --api module_proxmox purge` |
| 状态 | `armbian-config --api module_proxmox status` |
| 帮助 | `armbian-config --api module_proxmox help` |

---

_Armbian [Remote File & Management tools](management.md) 软件板块的一部分。_