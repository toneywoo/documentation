---
seo_title: "Armbian 构建扩展列表与 ENABLE_EXTENSIONS"
description: "官方 Armbian 构建框架扩展的字母序参考、如何用 ENABLE_EXTENSIONS 启用它们，以及每个扩展的作用。"
---


> 译自 [docs/build-framework/extensions/list.md](../../../docs/build-framework/extensions/list.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 扩展参考

所有官方 Armbian 构建框架扩展的字母序参考。
扩展住在构建仓库的
[`extensions/`](https://github.com/armbian/build/tree/main/extensions)
目录中。

要启用一个或多个扩展：

```bash
./compile.sh BOARD=... BRANCH=... ENABLE_EXTENSIONS="ext-name,another-ext"
```

!!! info "本页面是生成的"
    每个条目都来自 armbian/build 中扩展源文件的 `# @description` 头部。
    要更改描述，请编辑那个头部——而不是本页面。有专属页面的扩展会在其
    条目处链接过去。


## allwinner-kernel-bump

自动化把 Allwinner（`sunxi*`）板子的 `edge` 内核提升到最新主线版本。重启时
它从 `master` 读取新的 `KERNEL_MAJOR_MINOR`，把 `KERNELPATCHDIR` 指向
`archive/sunxi-<ver>`，从 `xff.cz` 抓取 Megous 的 git bundle，并重新生成
`patches.megous` 集合以及 `series.conf`。只能用于 sunxi edge 构建。

## amlogic-fip-blobs

抓取 Amlogic SoC 上引导器组装所需的 Amlogic FIP（Firmware Image Package）
blob。通过 `fetch_from_repo` 把 `retro98boy/amlogic-fip-blobs` 以钉住的
commit 克隆进 sources tools 缓存。为 u-boot 构建需要这些私有固件 blob 才能
产出可启动镜像的 Amlogic 板子启用。

## apa

通过设置 `APA_IS_ACTIVE` 并添加 `github.armbian.com/apa` apt 仓库，在目标
镜像中启用 Armbian Package Archive（APA）。从其中安装 `armbian-common` 与
`armbian-bsp`，选定 `DESKTOP_ENVIRONMENT`（XFCE/KDE/GNOME）时还安装配套的
`armbian-desktop-*` 元软件包。启用它可让 Armbian 的核心软件包默认从 APA
获取。

## applications-ha

构建 Home Assistant Supervised 镜像：启用 `docker-ce`，安装 `os-agent` 与
Armbian 打补丁的 `homeassistant-supervised` deb，向内核命令行添加 AppArmor，
并拉入 NetworkManager、AppArmor 与 CIFS/NFS 支持。需要完整的（非 `MINIMAL`）
Debian 镜像，并在输出上追加 `-homeassistant` 后缀。

## applications-kali

把 Kali 的 `kali-rolling` APT 仓库预装进镜像并标记为 `-kali`。添加 Kali 的
签名密钥、写出源列表，并把所有 Kali 软件包钉在优先级 50，这样除非明确请求
就不会拉入任何东西。添加列出可安装 `kali-tools-*` 软件包的登录 MOTD；仅限
Debian。

## applications-omv

把 NAS Web 管理平台 OpenMediaVault（OMV）预装进镜像。在仓库定制之后于
chroot 中运行 `armbian-config --api module_omv install`，并追加 `-omv` 镜像
后缀。仅在 Debian `bookworm` 与 `trixie` 上支持；构建在其他任何发布版本上
都会报错退出。

## arm64-compat-vdso

用 `CONFIG_COMPAT` 与 `CONFIG_COMPAT_VDSO` 构建 arm64 内核，让运行此内核的
宿主机能全速原生运行 armhf 用户空间。这让 armhf rootfs/chroot 步骤以原生
方式构建，而不是经由 `qemu-user-static`（快约 10 倍）；框架通过
`PREFER_NATIVE_ARMHF` 自动检测它。GCC 构建需要 32 位 ARM 交叉编译器。

## armbian-config

从 Armbian 自己的 APT 仓库把 `armbian-config` 管理工具安装进镜像。添加
`http://github.armbian.com/configng`（stable/main，由 `APT_SIGNING_KEY_FILE`
签名）作为 APT 源，然后在 chroot 中安装该软件包。软件包由 `armbian/configng`
构建，并定期合并进主仓库。

## armbian-live-patch

把 Armbian Live Patch systemd 服务及其
`/usr/lib/armbian/armbian-live-patch` 助手安装进 BSP 软件包。在启动时以及
apt 升级前，它从 `dl.armbian.com/_patch` 下载补丁脚本，对照 Armbian keyring
验证其 GPG 签名，然后运行它——让 Armbian 能把小的实时修复推送到已部署的
系统。

## bcmdhd

把 Broadcom `bcmdhd` WiFi 驱动作为 DKMS 模块安装。从 `armbian/bcmdhd-dkms`
的 GitHub releases 下载最新的 `pcie`、`sdio` 或 `usb` 变体 `.deb`（由
`BCMDHD_TYPE` 选择）并在 chroot 中构建。强制 `INSTALL_HEADERS=yes`；当
`BCMDHD_TYPE` 未设置或内核缺少可用的头文件时跳过。

## bcmdhd-spacemit

为 SpacemiT 板子把 Broadcom `bcmdhd` WiFi 驱动作为预构建 DKMS `.deb` 安装，
从 `sven-ola/bcmdhd-spacemit-dkms` 的 Codeberg releases 下载并在 chroot 中
构建。按 `BCMDHD_SPACEMIT_TYPE`/`BCMDHD_SPACEMIT_TAG` 抓取 `pcie`、`sdio` 或
`usb` 变体。强制 `INSTALL_HEADERS=yes`，要求内核带可用的头文件。

## bluetooth-hciattach

为需要手动 `hciattach` 串口附加的板子配置蓝牙。添加 `bluetooth`/`bluez`
软件包，并安装一个运行 `rfkill unblock` 加 `hciattach` 的 systemd 服务，使用
`BLUETOOTH_HCIATTACH_PARAMS`/`BLUETOOTH_HCIATTACH_RKFILL_NUM`。仅部署在
`vendor*`/`legacy*` BSP 分支上，因为主线内核经由 serdev 绑定蓝牙。

## brostrend-aic8800-dkms

为 BroStrend USB 适配器安装 AIC8800 WiFi/BT DKMS 驱动。从
`Shadowrom2020/aic8800-dkms` GitHub 抓取最新的 `aic8800-dkms` release，并在
chroot 中构建内核模块。强制 `INSTALL_HEADERS=yes`——要求内核带可用的头文件
软件包。

## c-plus-plus-compiler

向宿主机依赖添加 C++ 编译器，`prepare-host.sh` 已不再默认包含它。把原生
`g++` 以及 `g++-aarch64-linux-gnu` arm64 交叉编译器（在 riscv64 等非标准
宿主机上跳过）追加到 `EXTRA_BUILD_DEPS`。当构建需要 C++ 编译器时启用它。

## ccache-remote

启用带远程 Redis 或 HTTP/WebDAV 后端的 ccache，使编译缓存跨构建宿主机
共享，并启用它所构建于其上的 `ccache` 扩展。显式设置
`CCACHE_REMOTE_STORAGE`，或让它通过 DNS-SD/Avahi、DNS SRV
（`CCACHE_REMOTE_DOMAIN`）或传统 `ccache.local` 自动发现服务器。需要 ccache
4.4+ 且每台宿主机上项目路径一致。

见：[ccache-remote 扩展](ccache-remote.md)

## cleanup-space-final-image

缩小最终镜像的压缩后体积。移除笨重且很少需要的固件树（`netronome`、`mrv`、
`mellanox`），在卸载后对镜像的 ext4 分区运行 `zerofree`，让未使用的块被压缩
掉，并用 `du` 记录最大的目录。分区发现用 `${LOOP}p?` 通配，因此只覆盖
个位数分区（`p1`-`p9`）。拉入 `fs-tools::zerofree`；启用它以产出更小的可
下载镜像。

## cloud-init

使用 NoCloud 数据源在镜像中安装并配置 `cloud-init`，它从 FAT `armbi_boot`
分区读取其配置。添加 `cloud-init` 与 `cloud-initramfs-dyn-netconf` 软件包，
强制 `BOOTFS_TYPE=fat`，附带空的默认配置（主机名 + DHCP），并禁用
`armbian-first-run`。给镜像打 `-ci` 标记。

## detect-unused-extensions

开发者/测试用扩展，检测"一厢情愿的钩子"——钩子点位名从未被构建实际调用的
扩展函数。经由 `extension_metadata_ready` 在后期运行以扫描
`defined_hook_point_functions`，对任何未被调用的钩子发出警告。包含一个刻意
设置的蜜罐函数，用于验证检测器本身仍然有效。

## docker-ce

从 Docker 官方 apt 仓库把 Docker CE 预装进目标镜像。抓取 Docker GPG 密钥，
为匹配的 Debian/Ubuntu 发布版本接好 `download.docker.com` 源列表，然后在
chroot 中安装 `docker-ce`、`docker-ce-cli`、`containerd.io` 与
`docker-compose-plugin`。启用它以开箱即用地提供容器支持。

## fake-vcgencmd

安装一个桩 `vcgencmd`，让探测它的 Raspberry Pi 软件能跑在非 Pi 板子上。
从 `clach04/fake_vcgencmd` v0.0.2 下载脚本（外加 LICENSE/README）到
`/usr/bin/vcgencmd` 并使其可执行。在自带真正 `vcgencmd` 的 `rpi4b` 上跳过。

## fs-btrfs-support

添加 Btrfs 文件系统支持，`prepare-host.sh` 已不再默认捆绑。把 `btrfs-progs`
追加到宿主机依赖与镜像软件包两边，并基于 `BTRFS_CHECKSUM` 把匹配的校验和
模块（`xxhash_generic` 或 `blake2b_generic`）注入 initramfs。在
`main-config.sh` 中 `ROOTFS_TYPE=btrfs` 时自动启用。

## fs-cryptroot-support

通过 `cryptsetup luksFormat` 用 LUKS 加密根分区，向镜像添加
`cryptsetup-initramfs`，并要求独立的启动分区。支持口令短语、自动生成的自动
解锁 keyfile，或 `dropbear-initramfs` 远程 SSH 解锁
（`CRYPTROOT_SSH_UNLOCK`）。在 `CRYPTROOT_ENABLE=yes` 时自动启用。

## fs-f2fs-support

向构建宿主机添加 F2FS 文件系统支持。把 `f2fs-tools` 追加到
`EXTRA_BUILD_DEPS`，使构建 f2fs 根时所需的工具就位——`prepare-host.sh` 已
不再捆绑它。在 `main-config.sh` 中 `ROOTFS_TYPE=f2fs` 时自动启用。

## fs-nilfs2-support

添加 NILFS2 根文件系统支持。把 `nilfs-tools` 安装进镜像与宿主机依赖两边，
并把 `nilfs2` 模块追加到 `/etc/initramfs-tools/modules`，使这个日志结构文件
系统能在启动时挂载。在 `main-config.sh` 中 `ROOTFS_TYPE=nilfs2` 时自动启用。

## fs-xfs-support

添加 XFS 根文件系统支持，`prepare-host.sh` 已不再默认捆绑。把 `xfsprogs`
安装进镜像，并把它加入宿主机依赖（`fs-tools::xfsprogs`），以便能创建 rootfs。
在 `main-config.sh` 中设置了 `ROOTFS_TYPE=xfs` 时自动启用。

## gateway-dk-ask

为 Mono Gateway DK（LS1046A）集成 NXP 的 ASK 数据平面加速。在树内构建 ASK
内核模块（CDX、FCI、auto-bridge、sfp-led、lp5812），然后在 chroot 中编译
用户空间工具（`fmlib`、`fmc`、`libfci`、`libcli`、`dpa-app`、`cmm`）与打
补丁的库。一切作为单个 `gateway-dk-ask` `.deb` 交付。

## gen-sample-extension-docs

为构建框架的扩展系统生成参考文档。把每个钩子点位的自动生成 Markdown 写入
`userpatches/extensions/hooks.auto.docs.md`，以及一个带完整注释的
`sample-extension.sh` 存根，两者都源自实时的钩子注册表。作为扩展开发者启用
它，以发现所有可用的钩子。

## grub

面向支持 UEFI 的板子（amd64、arm64、loong64）的标准 GRUB 引导器设置，带
可选的 amd64 BIOS 支持，以及一种 `DISTRO_GENERIC_KERNEL` 模式——引导发行版
内核而不是 Armbian 的内核。安装 `grub-efi`，生成 `grub.cfg`，并设置
`GRUB_GFXPAYLOAD_LINUX=text` 与 `splash plymouth.ignore-serial-consoles`，
让帧缓冲控制台保持在 `fbcon` 上、内核启动消息可见。

## grub-riscv64

为支持 UEFI 的 RISC-V 64 位板子设置 GRUB 引导器，使用目标 `riscv64-efi`
与 GPT/ESP 布局，而不是 u-boot。添加 `grub-efi` 与 `efibootmgr` 软件包，并把
DTB 拷贝进 ESP。沿用标准 `grub` 扩展的控制台/splash 命令行约定。

## grub-with-dtb

`grub` 扩展的超集，经由 DeviceTree 而不是 ACPI 启动，用于 ThinkPad X13s 或
Phytium D2000 这类仅 EFI 的 ARM64 机器。需要 `BOOT_FDT_FILE`/`GRUB_FDT_FILE`，
并安装一个内核钩子以及自定义的 `09_linux_with_dtb.sh` GRUB 脚本，把 DTB 部署
到启动分区。

## gxlimg

构建用于打包 Amlogic 可启动镜像的 `gxlimg` 宿主机工具。抓取钉住 commit 的
`repk/gxlimg` 并编译。提供 `gxlimg_repack_fip_with_new_uboot`，它从现有 FIP
中提取 BL2/BL3x，并与全新的 `u-boot.bin` 一起为 `gxl`/`g12a`/`g12b` SoC 重新
打包。

## image-output-abl

把完成的镜像重新打包为面向 Qualcomm/Snapdragon 板子的 Android Boot Loader
（ABL）格式。添加 `mkbootimg` 作为宿主机依赖，把 rootfs 拆分为单独的
`.rootfs.img`，然后为 `ABL_DTB_LIST` 中的每个 DTB 构建 gzipped 内核的启动
镜像，外加用第一个条目 `ABL_DTB_LIST[0]` 构建的单个 recovery 镜像。当设置了
`UEFI_GRUB_TARGET` 或 `BOOTFS_TYPE` 时跳过。

## image-output-arduino

把 Armbian 镜像转换为可用 QDL 刷写的 `.tar` 归档，面向 Arduino UNO Q
（Qualcomm QRB2210）。用 `dd` 拆分 boot 与 root 分区，并从 rootfs 中提取
U-Boot 的 `boot.img`。捆绑镜像创建期间从 `armbian/qcombin` 仓库抓取的
Qualcomm firehose 刷写二进制。

## image-output-iso

从 UEFI 镜像构建可启动的 live `.iso`，使其能从 BMC/IPMI 虚拟 CD-ROM 启动。
把内核、`live-boot` initrd 与 squashfs rootfs 打进带自包含 GRUB 的混合
ISO9660（`xorriso`/`mksquashfs`/`grub-mkstandalone`），默认丢弃 `.img`。仅限
UEFI 且 Secure Boot 关闭，限于使用 `grub` 扩展的 `uefi-*` 板子。

## image-output-oowow

使用 Khadas 的 `xze` 工具把输出镜像转换为 Khadas OOWOW recovery 格式，该
工具从 krescue 仓库下载并缓存，并嵌入按 `KHADAS_OOWOW_BOARD_ID` 匹配的板子
元数据。强制 `COMPRESS_OUTPUTIMAGE` 为 none/sha，因为 xze 已自带 xz 压缩。
要求设置 `KHADAS_OOWOW_BOARD_ID`。

## image-output-ovf

使用 `qemu-img`（调整大小 +47G）把 `image-output-qcow2` 的 qcow2 转换为
VMware VMDK，生成配套的 `.vmx`，并把它们捆绑成 `.vmware.zip`，供导入 VMware
及其他虚拟机监控器。用 `OVF_VM_CPUS` 与 `OVF_VM_RAM_GB` 调校客户机；
`OVF_KEEP_QCOW2`/`OVF_KEEP_IMG` 保留中间产物。

## image-output-qcow2

使用 `qemu-img convert` 把完成的原始镜像转换为供 QEMU/KVM 使用的 qcow2，
并向宿主机构建依赖添加 `qemu-utils`。可选地按 `QCOW2_RESIZE_AMOUNT` 扩大
磁盘，并删除原始 `.img`，除非 `QCOW2_KEEP_IMG=yes`。当 `SKIP_QCOW2=yes`
（由 Azure VHD 扩展设置）时完全跳过。

## image-output-sophgo-emmc-installer

把完成的 `.img` 改写为 Sophgo SG200x（Milk-V Duo S）的 eMMC 安装卡：提取
`fip-emmc.bin`，把整个镜像包装为 `armbian.emmc` CIMG 载荷，并构建一张可启动
的 FAT 卡，其 U-Boot `cvi_update` 负责刷写 eMMC。选择启用；当没有可据以安装
的运行中系统时使用它。

## image-output-utm

从 qcow2 输出为 macOS 产出 UTM 兼容的虚拟机包；依赖 `image-output-qcow2`。
把调整过大小的 qcow2 磁盘与生成的 `config.plist` 包装进 `.utm.zip`，通过
`UTM_VM_CPUS`/`UTM_VM_RAM_GB` 设置 CPU 与内存。启用它以在 Apple Silicon 或
Intel Mac 上的 UTM 中运行 Armbian 镜像。

## image-output-vhd-azure

通过 `qemu-img convert -O vpc` 产出面向 Microsoft Azure 的固定格式 VHD，
先按 Azure 的要求把原始磁盘向上取整到整兆加 512 字节。强制
`SKIP_QCOW2=yes`，因此与 `image-output-qcow2` 不兼容。删除原始 `.img`，
除非 `VHD_KEEP_IMG=yes`。

## image-output-vhdx

使用 `qemu-img`（调整大小 +47G）把 `image-output-qcow2` 的 qcow2 转换为
动态的 Microsoft Hyper-V VHDX，然后与一个 PowerShell 虚拟机创建脚本捆绑成
`.hyperv.zip`。启用它以得到可导入 Hyper-V 的镜像；设置 `VHDX_KEEP_QCOW2` 或
`VHDX_KEEP_IMG` 以保留中间产物。

## initramfs-usb-gadget-ums

一个早期的 initramfs `init-premount` 脚本把板子变成 USB 大容量存储 gadget。
当内核命令行上有 `ums=yes` 时，它通过 USB 暴露所有块设备并永远循环，而不是
启动。随后宿主机可以用 BalenaEtcher 或类似工具刷写 eMMC/SD/NVMe。

## interactive-shell

在构建期间、所有其他定制完成之后，在镜像 rootfs 内打开一个交互式 root
shell。shell 退出后构建继续。跨架构构建通过 qemu-user 运行 shell。需要
终端；没有终端时构建会报错停止。

## jethub-burn

把完成的 `.img` 转换为 JetHub J80/J100/J200 板子的 Amlogic USB 烧写镜像。
抓取 `jethome-iot/jethome-tools`，编译板子 DTB 分区，提取 rootfs，并用
`aml_image_v2_packer_new` 连同 U-Boot deb 中的 `u-boot.nosd.bin` 一起打包
所有内容。在正常镜像旁输出 `${version}.burn.img`。

## kernel-debug-tiers

把累积的内核调试信息烘进无头板子，使串口控制台设施（Magic SysRq、KGDB、
pstore）打印有意义的符号而不是原始十六进制。`KERNEL_DEBUG_TIER`（0-3，
默认 1）分层：先是 printk/lockup 检测，然后 pstore/ramoops 与完整 kallsyms，
然后是串口上的 KGDB/KDB。需要 `DEBUG_INFO_BTF`，因此 `KERNEL_BTF=no` 是
硬错误。

## kernel-rust

在 Linux 内核中启用 Rust 语言支持（`CONFIG_RUST`）。把 rustup 管理的工具链
（`RUST_VERSION`、`bindgen-cli`、`rust-src`）安装进
`${SRC}/cache/tools/rustup/`，按内容哈希作键，并传递 `RUSTC`/`RUSTFMT`/
`BINDGEN` make 参数。在 `linux-headers` 中附带预构建的 Rust crate 构件，
使树外 DKMS Rust 模块能够构建。

见：[kernel-rust 扩展](kernel-rust.md)

## kernel-version-toolchain

把内核编译器名称与主次版本号（例如 `gcc13.3`、`clang20.1`）追加到内核构件
版本字符串。从 `KERNEL_COMPILER` 自动检测二进制并经 `-dumpfullversion`
读取，向构件哈希添加一个 `_T` 部分。启用它，这样宿主机工具链变化时缓存的
内核会重建。

## lowmem

为 RAM 低于 256MB 的板子应用用户空间调校：写入一份 initramfs 配置
（`MODULES=dep`、固定 `RUNSIZE`），安装 `lowmem-mkswap` swapfile 服务与
`armbian-lowmem` 默认值，并禁用 `armbian-ramlog` 与 zram swap。在极低内存
板子上启用它，让 apt、locale-gen 与启动顺畅运行。

## lsmod

针对捕获的 `lsmod` 文件运行 `make localmodconfig`，把内核削减到只剩你的
硬件实际加载的模块，编译速度提高数倍。从 `userpatches/lsmod/${LSMOD}.lsmod`
读取该文件，其中 `LSMOD` 变量默认为 `$BOARD`。该文件缺失时报错退出。

## lvm

把根文件系统放在 LVM 逻辑卷上。在根分区上创建 PV/VG/LV（`lvm2`），卷大小
设为 rootfs 的约 130%，并强制独立启动分区（`BOOTPART_REQUIRED=yes`），因为
许多引导器无法读取 LVM。通过 `${LVM_VG_NAME:-armbivg}` 自定义组名；产出带
`-lvm` 后缀的镜像。

## marvell-tools

抓取组装 Marvell Armada A3720/A8040 引导器所需的宿主机源码。克隆
`A3700-utils`（bschnei 的 fork，修复了现代工具链的构建错误）、
`mv-ddr-marvell` 以及 CZ.NIC 的 `mox-boot-builder`（WTMI 安全固件），全部
钉在固定 commit；`binaries-marvell` 与 `cryptopp` 仍跟踪可变分支，因此固件
的可复现程度取决于这些分支的稳定性。供 EspressoBin/MacchiatoBin 引导器构建
使用。

## mtkflash

克隆并构建 `grinn-global/mtk-flash` 的 Rust `mtk-flash` 工具，然后在构建后
用产出的 `lk.bin`、`fip.img` 与磁盘镜像经 `/dev/ttyACMx` 刷写 MediaTek 板子。
需要 Rust 工具链与宿主机 USB 直接访问（不能用 Docker）；设置
`MTKFLASH_TTYACM_DEVICE` 选择端口。

## net-chrony

向镜像添加 `chrony` 软件包用于网络时间同步。Chrony 是功能完整的 NTP
客户端/服务器，比 `systemd-timesyncd` 同步更快，也更能应对间歇连接与抖动。
当需要精确或健壮的 NTP 时，把它作为替代的时间同步扩展启用。

## net-network-manager

用 NetworkManager 管理网络接口，由 Netplan 支撑。安装 `network-manager`、
`network-manager-openvpn` 与 `netplan.io`（外加桌面、Ubuntu 与 VPN 附加项），
启用 `systemd-resolved`，禁用 `NetworkManager-wait-online`，并部署该扩展的
Netplan/NM 配置文件。需要 `NETWORKING_STACK=network-manager`，它选择此
技术栈。

## net-systemd-networkd

用 `systemd-networkd` 加 Netplan 管理网络接口：添加 `netplan.io`，启用
`systemd-networkd` 与 `systemd-resolved`，安装 Netplan/networkd 配置以及
针对 `systemd-networkd-wait-online` 与 `apt-daily-upgrade` 的 drop-in 覆盖。
需要 `NETWORKING_STACK=systemd-networkd`，并把 Netplan 配置 chmod 为 `600`。

## net-systemd-timesyncd

向镜像添加 `systemd-timesyncd` 软件包，并在 chroot 中启用
`systemd-timesyncd.service` 用于网络时间同步。这是 systemd 轻量的内建 SNTP
客户端，不需要完整 NTP 特性时足够。把它作为 `chrony` 扩展的极简替代启用。

## nicod-armbian-gaming

向镜像添加 NicoD 的 `armbian-gaming` 项目的启动器。放入
`/usr/local/bin/nicod-armbian-gaming`，这是一个在首次运行时克隆（或
`git pull`）`NicoD-SBC/armbian-gaming` 并执行其 `armbian-gaming.sh` 的脚本。
给镜像名追加 `-gaming` 后缀；启用它以交付面向游戏的镜像。

## nomod

通过运行 `make mod2noconfig` 构建几乎禁用所有模块的内核，把配置削减到只剩
内建项。结果是一个刻意不能工作的内核。仅用它来加速内核镜像构建与打包管线
的测试，绝不要用于可用的镜像。

## nvidia

安装 NVIDIA 专有驱动并经 DKMS 构建其内核模块，把 `nouveau` 列入黑名单。
自动检测 chroot apt 索引中最高的 `nvidia-dkms-<N>`（或使用
`NVIDIA_DRIVER_VERSION`/Debian 的 `nvidia-dkms` 元软件包），强制
`INSTALL_HEADERS=yes`，并附带一个 `armbian-nvidia-autodetect` 服务，在无
GPU 的宿主机上禁用驱动。在最小镜像与没有可用头文件软件包的内核上跳过。

## odin2-preset-firstrun

把 Odin2 掌机游戏设备的首启预设烘进 `/root/.not_logged_in_yet`，设置
`odin2` 用户、默认区域设置/时区、shell，以及以太网/WiFi 网络开关。还把
`Squishy123/odin2-scripts` 克隆进 rootfs 并安装一个 `install-odin2-scripts`
启动器。**安全：**它把 `1234` 硬编码为 root 与用户密码，因此用它构建的镜像
带着众所周知的凭据出厂——在任何可被触及的地方使用此类镜像之前，请在扩展中
更改这些值，或在首次启动时重置两个密码。

## photonicat-pm

为 Ariaboard Photonicat 路由器安装 `photonicat-pm` DKMS 电源管理驱动。抓取
最新的 `HackingGate/photonicat-pm` release deb，并在 chroot 中构建内核模块，
强制 `INSTALL_HEADERS=yes`。要求内核带可用的头文件软件包，在 ≥ 6.20 的
内核上跳过。

## preset-firstrun

写入一个 `/root/.not_logged_in_yet` 文件，为首次启动向导预置答案，使镜像
无人值守地自行配置。设置网络模式（以太网与 WiFi 都启用，经
`PRESET_NET_USE_STATIC=1` 打开静态寻址）、区域设置、时区、shell，以及默认
的 root/用户名与密码。每个值——SSID 与密钥、静态 IP/掩码/网关/DNS，以及
`RootPassword`/`UserPassword` 占位符——都是示例，启用此扩展前必须编辑。

## r8125-dkms

安装 Realtek 官方的 `r8125`（v9.016.01）2.5GbE DKMS 驱动，并把有 bug 的
内核内 `r8169` 列入黑名单。宿主机侧下载 `awesometic/realtek-r8125-dkms`，
然后针对目标内核在 chroot 中添加/构建/安装该模块。强制
`INSTALL_HEADERS=yes`；在 `r8169` 弄坏 RTL8125B TX 的 EasePi-A2 rk35xx 厂商
内核上是需要的。

## radxa-aic8800

为 Radxa 板子安装 AIC8800 WiFi DKMS 驱动与固件。从最新的 `radxa-pkg/aic8800`
release 下载 `aic8800-<type>-dkms` 与固件 deb（按 `AIC8800_TYPE` 选
`pcie`/`sdio`/`usb`），并在 chroot 中构建模块。强制 `INSTALL_HEADERS=yes`，
需要可用的内核头文件，在 ≥ 7.3 的内核上跳过。

## rkbin-tools

抓取 Rockchip `rkbin` 仓库（默认 `armbian/rkbin`），把 `loaderimage` 与
`trust_merger` 宿主机工具安装进 `/usr/local/bin`，仅在 git commit 变化时
重装。打包 Rockchip U-Boot/TPL/SPL 镜像所需。用 `RKBIN_GIT_URL` 与
`RKBIN_GIT_BRANCH` 覆盖来源。

## rkdevflash

构建 Radxa 的 `rkdeveloptool`，并把刚构建的镜像经 USB 刷写到连接的
Rockchip 设备。为 `ROCKUSB_BLOB` SPL 加载器启用 `rkbin-tools`，等待板子，
把 Maskrom 切换为 Loader 模式，写入镜像（`wl`），然后复位。不能在 Docker
下运行。

## rkusbboot

克隆并构建 `RadxaNaoki/rkusbboot` 的 Rockchip `rkusbboot`，添加 `libusb`/
`libudev` 等宿主机依赖，并为加载器 blob 启用 `rkbin-tools`。构建后它把新
镜像经 USB RAMBoot 进 Maskrom 模式的设备，在主线 u-boot 中启用
`CONFIG_ROCKCHIP_MASKROM_IMAGE`。不能在 Docker 下运行。

## sophgo-sg200x-aic8800

为缺少主线驱动的 Sophgo SG200x / Milk-V Duo S 板子添加 AIC8800D80
Wi-Fi 6 + 蓝牙 5（SDIO）支持。把钉住 commit 的
`queenkjuul/aic8800-milkv-duos` 厂商驱动拷贝进内核树，并作为带编入固件路径
的树内模块构建。还配置 modprobe 顺序与一个蓝牙附加服务。

## sunxi-tools

从 `linux-sunxi/sunxi-tools` Git 仓库在宿主机上构建并安装 `sunxi-tools`
（例如 `sunxi-fexc`），仅在 commit 哈希变化时重新编译。还为 Allwinner 引导器
与 crust 构建添加 32 位 armhf（`gcc-arm-linux-gnueabi`）与 OpenRISC
（`gcc-or1k-elf`）交叉编译器；这些编译器只在 Docker 之外才需要。

## sysrq-serial-trigger

经由串口控制台启用 Magic SysRq，让操作者能对卡死的无头板子执行 sync、只读
重挂载与重启。设置 `MAGIC_SYSRQ`/`MAGIC_SYSRQ_SERIAL` 内核选项并带非空的
`SYSRQ_SERIAL_SEQUENCE`（默认 `sysrq`），把 U-Boot `BOOTDELAY` 提高到 5，
并写入 `kernel.sysrq=1` 以获得完整命令集。

## syterkit-allwinner

把 SyterKit 引导器写到完成的 Allwinner 镜像的正确偏移。为
`SYTERKIT_BOARD_ID` 下载最新的 `YuzukiHD/SyterKit` release，解压，并以 8KB
seek 用 `dd` 把 `extlinux_boot_bin_card.bin` 写入 loop 设备。对经由 SyterKit
而非 U-Boot 启动的 Allwinner 板子自动使用。

## ti-debpkgs

添加 Texas Instruments 官方的 Debian 软件包仓库
（`TexasInstruments/ti-debpkgs`）并安装 `TI_PACKAGES` 中列出的软件包。对照
仓库的 `dists` 校验 APT suite（经 GitHub API），使用 `RELEASE` 或
`TI_DEBPKGS_SUITE`/`TI_DEBPKGS_FALLBACK_SUITES` 覆盖，并安装一个
apt-preferences pin。没有匹配 suite 时优雅跳过。

## u-boot-menu

在支持它的板子上设置 U-Boot extlinux 启动菜单。安装 Debian/Ubuntu 的
`u-boot-menu` 软件包，写入 `/etc/default/u-boot`（标签、10 秒超时、FDT 目录、
来自 `${SRC_CMDLINE}` 的命令行），然后在 chroot 中运行 `u-boot-update` 生成
`extlinux.conf`。尊重 `EXTLINUX_SPECIFIC_FDT` 与 `EXTLINUX_UINITRD`。

## uboot-binman-fix-pkg-resources

修补 U-Boot 的 `binman` 工具（`tools/binman/control.py`），改用
`importlib.resources` 而不是 `pkg_resources`，在移除了 `pkg_resources` 的
`setuptools >= 82` 宿主机上恢复构建兼容性。仅当 `control.py` 仍 import
`pkg_resources` 时运行，因此在更新的 U-Boot 上是安全的空操作。覆盖
v2024.x–v2025.04。

## uboot-btrfs

在 `post_config_uboot_target` 钩子期间对引导器配置运行
`scripts/config --enable CONFIG_CMD_BTRFS`，从而在 U-Boot 中启用 Btrfs 文件
系统支持。这让 U-Boot 能从 Btrfs 的 `/boot` 读取内核与启动脚本。为使用
Btrfs 启动文件系统的板子启用。

## uboot-fix-pylibfdt-swig

修复旧 U-Boot 的 `pylibfdt` 针对 SWIG >= 4.3（Debian trixie）构建失败的问题
——该版本给 `SWIG_Python_AppendOutput()` 加了第三个参数。把两条 pylibfdt
路径下 `libfdt.i`/`libfdt_wrap.c` 中的 2 参数调用改写为版本无关的
`SWIG_AppendOutput()` 宏。旧调用不存在时是安全的空操作；与
`uboot-binman-fix-pkg-resources` 配套。

## uboot-mainline-mmc-env-storage

为无 SPI 的板子在 eMMC/SD 卡上提供一个持久化的主线 U-Boot 环境，外加一个

## uefi-edk2-rk3588

为 Rockchip RK3588 板子集成 edk2-porting 的 UEFI/EDK2 固件，启用
`grub-with-dtb` 与 `initramfs-usb-gadget-ums`，强制 GPT 布局，并在未设置时
把 `GRUB_CMDLINE_LINUX_DEFAULT` 默认为 `acpi=off`。下载最新的
`edk2-porting/edk2-rk3588` release 镜像并用 `dd` 写到 loop 设备上，然后创建
一个用于 SPL 的 `uboot` 分区。要求设置 `UEFI_EDK2_BOARD_ID`。

## ufs

通过设置 `SECTOR_SIZE=4096` 并追加 `-ufs` 镜像后缀，产出 UFS 扇区对齐的
镜像。需要 `sfdisk` >= 2.41（util-linux），因此构建宿主机必须是 Debian
Trixie（13）或更新；在 Docker 中构建时设置
`DOCKER_ARMBIAN_BASE_IMAGE=debian:trixie`。除非实际在构建镜像，否则跳过
版本检查。

## uwe5622-allwinner

在 Allwinner 板子上启用 Spreadtrum UWE5622（AW859A）WiFi/蓝牙组合。添加
`sprdbt_tty` 模块与 `bluez`/`rfkill` 软件包，安装 `aw859a-wifi` 与
`aw859a-bluetooth` systemd 服务，并部署用于蓝牙附加的 `hciattach_opi` blob。
在带此芯片的 sunxi 板子上启用。

## v4l2loopback-dkms

在 chroot 中经 DKMS 构建 `v4l2loopback` 虚拟摄像头内核模块，安装
`v4l2loopback-dkms`、`v4l2loopback-utils` 与 `v4l-utils`。强制
`INSTALL_HEADERS=yes`，并要求内核带可用的头文件软件包。在最小 CLI 镜像与
7.2 或更新的内核（模块不再能构建）上跳过。

## vmware-vm

通过启用 `image-output-ovf` 扩展（VMDK + OVF 输出）并在客户机中安装
`open-vm-tools`，构建 VMware 就绪的镜像。桌面构建还会添加
`open-vm-tools-desktop` 与 `xserver-xorg-video-vmware` 驱动以集成显示。启用
它以在 VMware 下运行 Armbian。

## watchdog

安装 `watchdog` 守护进程软件包并为其配置硬件 watchdog 支持。取消
`/etc/watchdog.conf` 中 `watchdog-device` 的注释，使守护进程用
`/dev/watchdog` 复位卡死的系统。为带硬件 watchdog、且应在 lockup 时触发
自动恢复的板子启用。

## wayland-sessions-mask

在因 GPU 或驱动限制而 Wayland 支持有限或不稳定的板子上屏蔽 Wayland 桌面
会话条目。以桌面无关、升级安全的方式，在
`/usr/local/share/wayland-sessions/` 放置空标记文件，覆盖
`/usr/share/wayland-sessions/`。经由板卡配置中的 `enable_extension` 启用；
否则会话保持启用。

## xorg-lima-serverflags

安装 `40-serverflags.conf` 到 `/etc/X11/xorg.conf.d`，以绕开开源 Lima 驱动
有缺陷的 GPU 自动检测。禁用 `AutoAddGPU`，启用 `dmabuf_capable` 调试标志，
并添加一个把 Rockchip 绑定到 `modesetting` 驱动的 `OutputClass`，以 `glamor`
加速作为主 GPU。

## yt6801

把 Motorcomm YT6801 以太网控制器驱动作为 DKMS 内核模块安装。查询 GitHub
API 获取最新的 `amazingfate/yt6801-dkms` release，把其 `.deb` 下载进 chroot
（`GITHUB_MIRROR=ghproxy` 时经 `ghproxy`）并安装，以针对目标内核构建。强制
`INSTALL_HEADERS=yes`；需要可用的头文件软件包。

## zfs

通过 DKMS 构建 `zfs` 内核模块，在镜像上安装 OpenZFS。在 chroot 中安装
`zfs-dkms` 与 `zfsutils-linux` 软件包，强制 `INSTALL_HEADERS=yes`，使模块
能针对内核头文件编译。当 `KERNEL_HAS_WORKING_HEADERS` 不是 `yes` 时自我
跳过。