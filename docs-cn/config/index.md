---
seo_title: "armbian-config：单板计算机的设置工具"
description: "armbian-config 是每个 Armbian 镜像预装的交互式、可脚本化设置工具：在单板计算机上配置网络、内核、存储、用户与软件。"
---

> 译自 [docs/config/index.md](../../docs/config/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Armbian Config

**Armbian Config**（`armbian-config`）是一个轻量、**交互式且可脚本化**的配置工具，把搭建与维护 Armbian 系统的常见任务自动化。它**预装**在每个 Armbian 镜像上，在单板计算机（SBC）上尤其好用——不用手动改配置文件就能得到一套可直接使用的系统。

## 它能做什么

- **初始设置与个性化**——主机名、时区、区域设置、键盘、用户、MOTD
- **网络**——Wi-Fi、VPN、静态 IP，以及高级/桥接配置
- **内核与固件**——选择、切换与管理内核、内核头文件、设备树覆盖（overlay）与固件
- **硬件特性**——启用与管理板子专属选项
- **存储**——安装到内部介质、ZFS、NFS、只读 root，等等
- **软件**——第三方应用与服务的沙盒化安装，以及系统与发行版更新
- **桌面环境**——安装并分档（tier）管理 XFCE、GNOME、KDE Plasma、MATE、Cinnamon 等

## 快速上手

打开终端（本地或通过 SSH）并运行：

~~~ bash
armbian-config
~~~

每个菜单操作也都可以通过**非交互**方式驱动，便于脚本与自动化：

~~~ bash
armbian-config --cmd <ID>        # run a menu command
armbian-config --api <helper>    # call a module helper directly
~~~

## 兼容性

Armbian Config 为 **[Armbian Linux](https://www.armbian.com)** 做了优化，但理论上它也能在任何基于 systemd、兼容 APT 的发行版上工作——Linux Mint、Elementary OS、Kali Linux、MX Linux、Parrot OS、Proxmox、Raspberry Pi OS 等。它在当前版本的 Debian 与 Ubuntu 上持续接受自动化测试。

<details><summary>安装在非 Armbian 发行版上</summary>

~~~ bash
wget -qO - https://apt.armbian.com/armbian.key | gpg --dearmor | \
sudo tee /usr/share/keyrings/armbian.gpg > /dev/null
cat << EOF | sudo tee /etc/apt/sources.list.d/armbian-config.sources > /dev/null
Types: deb
URIs: https://github.armbian.com/configng
Suites: stable
Components: main
Signed-By: /usr/share/keyrings/armbian.gpg
EOF
sudo apt update
sudo apt -y install armbian-config
~~~
</details>

## 贡献

想为 Armbian Config 添加新特性、新软件条目或新配置模块？欢迎贡献——见[贡献指南](../../contribute/armbian-config.md)。改动请保持模块化、易于维护，这样评审与合并都会很快。

## 源码

<https://github.com/armbian/configng>