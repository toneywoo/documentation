---
title: "Steam"
seo_title: "在 Armbian 上安装 Steam"
description: "在 Armbian 上安装并运行 Steam——Steam 安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/STM001.png
category: "Gaming"
comments: true
---

> 译自 [docs/software/steam.md](../../docs/software/steam.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Steam


<!--- section image START from tools/include/images/STM001.png --->
![Steam](../../docs/images/STM001.png){ .app-logo }
<!--- section image STOP from tools/include/images/STM001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/armbian/configng/issues/941)


<!--- header START from tools/include/markdown/STM001-header.md --->
适用于 **arm64** 和 **amd64** 的 Steam。

在 arm64 上，安装程序会把 Valve 的 public-beta linuxarm64 客户端下载到桌面用户的主目录中。原生 x86_64 Linux 游戏使用随 Steam 一起分发的 FEX 工具。安装程序将 FEX 官方的 Arch rootfs 解压到 `~/.local/share/fex-emu/RootFS/ArchLinux`，并链接到 `/usr/share/guestos/fex-mesa`——这是 Steam 的 FEX 工具使用的路径。它不会安装单独的 FEX 软件包。Windows 游戏使用 Proton 树内自带的 FEX 构建。Proton-CachyOS 和 Proton-GE 是可选的菜单项，每一项都会把最新的 arm64 发布版安装到 `compatibilitytools.d` 中。由于 FEX guest 路径是系统级的，每套系统只能有一个用户通过这套配置运行 x86_64 游戏。

在 amd64 上，安装程序会添加 Valve 签名的 apt 仓库，并安装官方的 `steam-launcher` 软件包，以及 `steam-libs-amd64` 和 `steam-libs-i386` 元软件包。只有当仓库密钥的指纹与 Valve 公布的密钥匹配时，才会接受该密钥。随后 Apt 会对照该签名索引检查 `.deb` 包。客户端在首次启动时下载 Steam 的其余内容。启用 i386 架构是 32 位库所需要的，且在移除后仍会保留。Proton-CachyOS 和 Proton-GE 使用与 arm64 上相同的菜单项，对应 x86_64 发布压缩包。

<!--- header STOP from tools/include/markdown/STM001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Gaming → Steam** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://github.com/armbian/configng/issues/941)。

~~~ custombash title="CLI install"
armbian-config --cmd STM001
~~~


<!--- footer START from tools/include/markdown/STM001-footer.md --->
=== "会安装什么"

    **arm64**

    - 来自 `linuxarm64` public-beta 清单的 Steam 客户端，安装到 `~/.local/share/Steam`
    - 一个启动 `steamrtarm64/steam` 的桌面启动器
    - FEX 官方的 Arch rootfs，解压到 `~/.local/share/fex-emu/RootFS/ArchLinux`，并从 `/usr/share/guestos/fex-mesa` 链接过去，以便 x86_64 Linux 游戏能够启动
    - 仅在你选择相应菜单项时才安装 Proton-CachyOS 和 Proton-GE。每一项都会安装最新的 arm64 发布版，并替换同一工具的旧副本

    宿主机软件包提供 `libibus` 和 `libva`。安装程序不会下载 steamrt3 tarball。**Update Steam** 会在 FEX 发布新镜像时刷新 FEX rootfs，并且只在相应 Proton 工具已安装时才更新它。

    **amd64**

    - Valve 的 `steam-launcher` 软件包，来自 `https://repo.steampowered.com/steam/`
    - `steam-libs-amd64` 和 `steam-libs-i386`
    - i386 dpkg 架构（如果尚未启用）
    - 仅在你选择相应菜单项时才安装 Proton-CachyOS 和 Proton-GE。每一项都会把最新的通用 x86_64 发布版安装到 `compatibilitytools.d`，并替换同一工具的旧副本

    **Update Steam** 会升级启动器软件包，并且只在相应 Proton 工具已安装时才更新它。Steam 客户端仍会在你启动它之后自行更新。

=== "首次启动"

    在 arm64 上，如果桌面用户已有图形会话，安装过程会运行一次 `steam -deckard -exitsteam`，让客户端完成引导，然后退出。菜单项本身不使用 `-deckard`。通过 SSH 且无显示环境时，会跳过这一步。从菜单启动 Steam 并登录。首次启动游戏时，Steam 会下载适用于 arm64 的 Steam Linux Runtime 4.0。

    在 amd64 上，从菜单启动 Steam 并登录。官方软件包会在那次首次启动时下载客户端。

=== "移除与清除"

    - **Remove Proton-CachyOS** 或 **Remove Proton-GE** 会为本机删除相应的兼容工具。游戏和 Steam 客户端会保留。每个菜单项只在相应工具已安装时才显示。
    - arm64 上的 **Remove** 会删除客户端以及任何 Proton-CachyOS 或 Proton-GE 树。游戏、userdata 和 FEX rootfs 会保留。在 amd64 上，它会移除 `steam-launcher` 软件包、库元软件包，以及任何 Proton-CachyOS 或 Proton-GE 树。游戏和 userdata 会保留，Valve 的 apt 仓库也会保留，以便之后的安装使用。
    - **Purge** 会删除 `~/.local/share/Steam`、`~/.steam`，以及（如果是本模块创建的）解压出的 FEX rootfs 和一个 `libvpx.so.6` 兼容链接。在 amd64 上，它还会移除启动器软件包、Valve 的 apt 源和仓库密钥。i386 架构不会被重新关闭。

<!--- footer STOP from tools/include/markdown/STM001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_steam install` |
| 更新 | `armbian-config --api module_steam update` |
| 移除 Steam 客户端 | `armbian-config --api module_steam remove` |
| 清除 Steam（含游戏和 userdata） | `armbian-config --api module_steam purge` |
| 状态 | `armbian-config --api module_steam status` |
| 帮助 | `armbian-config --api module_steam help` |
| 安装或更新 Proton-CachyOS | `armbian-config --api module_steam proton-cachyos` |
| 安装或更新 Proton-GE | `armbian-config --api module_steam proton-ge` |
| Proton-cachyos-remove | `armbian-config --api module_steam proton-cachyos-remove` |
| Proton-ge-remove | `armbian-config --api module_steam proton-ge-remove` |
| Proton-cachyos-status | `armbian-config --api module_steam proton-cachyos-status` |
| Proton-ge-status | `armbian-config --api module_steam proton-ge-status` |

---

_Armbian [Game clients and compatibility tools](gaming.md) 软件板块的一部分。_