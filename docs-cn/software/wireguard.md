---
title: "WireGuard"
seo_title: "在 Armbian 上安装 WireGuard"
description: "在 Armbian 上安装并运行 WireGuard——WireGuard VPN 服务器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/WRG001.png
category: "VPN"
comments: true
---

> 译自 [docs/software/wireguard.md](../../docs/software/wireguard.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# WireGuard


<!--- section image START from tools/include/images/WRG001.png --->
![WireGuard](../../docs/images/WRG001.png){ .app-logo }
<!--- section image STOP from tools/include/images/WRG001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.linuxserver.io/images/docker-wireguard/#server-mode) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:51820`


<!--- header START from tools/include/markdown/WRG001-header.md --->
WireGuard 是一个极其简单却快速、现代的 VPN，采用最先进的密码学。它的目标是比 IPsec 更快、更简单、更精简、更有用，同时避开巨大的麻烦。它意在比 OpenVPN 有可观更高的性能。WireGuard 被设计为通用 VPN，既能跑在嵌入式接口上也能跑在超算上，适合许多不同场合。它最初为 Linux 内核发布，现在已跨平台（Windows、macOS、BSD、iOS、Android）且可广泛部署。被视为业界最安全、最易用、最简单的 VPN 方案。
<!--- header STOP from tools/include/markdown/WRG001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → VPN → WireGuard** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://docs.linuxserver.io/images/docker-wireguard/#server-mode)。

~~~ custombash title="WireGuard VPN server"
armbian-config --cmd WRG001
~~~


<!--- footer START from tools/include/markdown/WRG001-footer.md --->
=== "服务器"

    1. 运行 `armbian-config --api module_wireguard server`。

    2. 出现提示时，输入逗号分隔的对等端名称列表（例如 laptop,phone,router）。

    3. 对等端配置文件将创建于

        ```
        /armbian/wireguard/config/wg_confs/peer_laptop.conf
        ```
    4. 扫描二维码（移动端），或把 .conf 传输到你的客户端系统。

    5. 使用该配置连接客户端。

=== "客户端"

    1. 运行 `armbian-config --api module_wireguard client`。

    2. 系统会要求你编辑或粘贴一份有效的 WireGuard 配置。

    3. 按以下格式提供客户端配置：

    ```sh
    [Interface]
    Address = 10.13.13.2/32
    PrivateKey = <your-private-key>
    DNS = 1.1.1.1

    [Peer]
    PublicKey = <server-public-key>
    Endpoint = your.server.com:51820
    AllowedIPs = 0.0.0.0/0
    PersistentKeepalive = 25
    ```

    4. 配置将保存到：

        ```
        /armbian/wireguard/config/wg_confs/client.conf
        ```

    5. 出现提示时，输入你希望经 VPN 路由的本地 LAN 子网（例如 `10.0.10.0/24,192.168.0.0/16`）。

    6. VPN 容器将被启动，路由规则随之生成。

    7. 路由将在开机时通过 systemd 服务自动恢复。

=== "从互联网访问服务器"

    记得在路由器上通过 NAT 开放/转发 51820 端口（UDP）。
    
=== "目录"

    - 安装目录：`/armbian/wireguard`
    - 站点配置目录：`/armbian/wireguard/config`

=== "查看日志"

    ```sh
    docker logs -f wireguard
    ```
<!--- footer STOP from tools/include/markdown/WRG001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_wireguard install` |
| WireGuard VPN 客户端 | `armbian-config --api module_wireguard client` |
| WireGuard VPN 服务器 | `armbian-config --api module_wireguard server` |
| 移除 WireGuard | `armbian-config --api module_wireguard remove` |
| 清除 WireGuard（含数据文件夹） | `armbian-config --api module_wireguard purge` |
| WireGuard VPN 服务器的客户端二维码 | `armbian-config --api module_wireguard qrcode` |
| 状态 | `armbian-config --api module_wireguard status` |
| 帮助 | `armbian-config --api module_wireguard help` |

---

_Armbian [虚拟专用网络工具](vpn.md) 软件板块的一部分。_