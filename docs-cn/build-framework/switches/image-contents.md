---
seo_title: "Armbian 镜像内容构建开关"
description: "控制 Armbian 镜像里包含什么：网络栈、内核头文件、固件、WiFi 驱动、扩展以及首次运行行为。"
---

> 译自 [docs/build-framework/switches/image-contents.md](../../../docs/build-framework/switches/image-contents.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 内容

控制进入 rootfs 的东西——固件与内核软件包、网络栈、额外驱动、扩展以及首次运行行为。

#### INSTALL_ARMBIAN_FIRMWARE

`string` · 默认值：`yes`

安装 `armbian-firmware` 软件包，它是一个精心收集的固件二进制 blob 集合（Wi-Fi、蓝牙、GPU 及其他外设），许多开发板需要它才能点亮硬件。默认开启；仅当镜像由你自行提供固件，或想要尽可能小的 rootfs 时才设为 `no`。

#### BOARD_FIRMWARE_INSTALL

`string` · 默认值：空

选择安装哪个固件变体。留空安装标准 `armbian-firmware`；设为 `-full` 则安装 `armbian-firmware-full`，这个更大的软件包覆盖远更广泛的设备——当一个镜像必须支持多种不同外设时很有用，代价是额外的体积。

#### INSTALL_HEADERS

`string`

- `yes`：预装内核头文件
- `no`（默认）

在镜像中预装匹配的内核头文件，使 DKMS 及其他树外内核模块可以直接在运行中的板子上编译。默认关闭，因为头文件会带来可观的体积；当板子的使用者要自己构建内核模块时启用。

#### EXTRAWIFI

`yes`（默认）| `no`

构建并包含一组不在主线内核中的树外 Wi-Fi 和蓝牙适配器驱动，覆盖许多流行的 USB 和 SDIO 芯片。默认开启；设为 `no` 则只使用内核内驱动构建——得到更精简的镜像，或当主线驱动已经覆盖你的适配器时。参见[驱动列表](https://github.com/armbian/build/blob/main/lib/functions/compilation/patch/drivers_network.sh)。

#### BSPFREEZE

`string`

- `yes`：锁定（hold）Armbian 板卡支持软件包，使其不被升级
- `no`（默认）

将 Armbian 板卡支持软件包（U-Boot、内核、DTB 和 BSP 元软件包）标记为锁定，这样运行中系统上的 `apt upgrade` 就不会替换它们。用它来固定一套已知良好的板卡支持栈——对可复现或长期运行的部署很有用，因为无人值守的内核或 U-Boot 升级可能造成干扰。

#### SKIP_ARMBIAN_REPO

`string`

- `yes`
- `no`（默认）

构建镜像时不添加 Armbian 的 apt 仓库，系统只能看到基础的 Debian/Ubuntu 仓库。适用于在其仓库尚不存在时开发新发行版，或用于不得从 Armbian 拉取软件包的自定义镜像。

#### ARMBIAN_ZSH_SOURCE

`string` · 默认值：`https://github.com/ohmyzsh/ohmyzsh`

`armbian-zsh` 软件包从中获取 oh-my-zsh 的 git 仓库。覆盖它可针对某个 fork 或本地镜像构建——例如在防火墙之后构建，或固定某个特定的 oh-my-zsh 修订版时。

#### EXTRA_ROOTFS_NAME

`string` · 默认值：空

给缓存的根文件系统名称追加一个后缀，使自定义构建获得自己的缓存条目，而不是复用——或覆盖——标准条目。当你的 userpatches 以缓存键本无法捕捉的方式改动 rootfs 时设置它，以避免陈旧缓存带来的意外。

#### INCLUDE_HOME_DIR

`string`

- `yes`
- `no`（默认）

把构建树中放在 `/home` 下的文件包含进最终镜像，让你能把用户数据或 dotfile 烘进 rootfs。默认关闭，使全新镜像上的 `/home` 从空白开始。

#### NETWORKING_STACK

`string`

- `network-manager`
- `systemd-networkd`
- `none`（不添加任何网络扩展）

安装所需的网络栈。若参数未定义，则对 minimal 镜像（`BUILD_MINIMAL=yes`）设置 `systemd-networkd`，对其余镜像设置 `network-manager`。时间同步也会随之改变：使用 network-manager 时安装 chrony，使用 systemd-networkd 时使用 systemd-timesyncd。两种情况下，网络设置都通过 **Netplan** 控制。

```sh
./compile.sh NETWORKING_STACK="network-manager"
```

#### NTP_SERVER

`string` · 默认值：`pool.ntp.org`

准备阶段用于同步**构建宿主机**时钟（通过 `ntpdate`）的 NTP 服务器；它不改变完成镜像中的时间源。当默认的 `pool.ntp.org` 在你的网络上不可达时，把它指向内部服务器。

#### CONSOLE_AUTOLOGIN

`string`

- `yes`（默认）
- `no`

首次启动时在本地串口/HDMI 控制台上以 root 自动登录，使刚刷好的板子立即可用，省去键盘加密码的步骤。如果你的安全威胁模型要求物理控制台上有登录提示，则设为 `no`。

#### ROOTPWD

`string` · 默认值：`1234`

预设烘入镜像的 root 账户密码。默认的 `1234` 只是占位符，首次运行流程会在首次登录时标记要求修改；自动化或 kiosk 部署请设置你自己的密码。把它当作机密——它会写进镜像，所以优先使用构建配置文件或 CI 密钥，而不是在命令行上传递。

#### OPENSSHD_REGENERATE_HOST_KEYS

`boolean`

- `true`（默认）：armbian-firstrun 删除镜像自带的 OpenSSH 主机密钥并重新生成
- `false`：保持自带的密钥不变

控制 `armbian-firstrun` 是否在首次启动时删除镜像自带的 OpenSSH 主机密钥并重新生成新密钥，使每台设备最终都拥有独一无二的密钥。设为 `false` 可保持密钥原样——例如当 cloud-init 或其他置备工具负责设置它们时。

```sh
./compile.sh OPENSSHD_REGENERATE_HOST_KEYS=false
```

#### KEEP_ORIGINAL_OS_RELEASE

`string` · 默认值：`no`

保留基础发行版的 `/etc/os-release`，而不是用 Armbian 的替换它。默认情况下 Armbian 会覆盖该文件，使系统把自己标识为 Armbian；当某些软件或工具依赖上游 Debian/Ubuntu 身份识别时设为 `yes`。

#### ENABLE_EXTENSIONS

`comma-separated list`

[扩展](../extensions/index.md)为构建添加可选功能，而不使核心膨胀——额外的镜像格式、驱动、工具等等。传入以逗号分隔的扩展名列表（即 `extensions/` 下的文件名），即可为本次构建启用它们。

```sh
./compile.sh \
build \
BOARD=uefi-x86 \
BRANCH=current \
BUILD_DESKTOP=no \
BUILD_MINIMAL=no \
KERNEL_CONFIGURE=no \
RELEASE=noble \
ENABLE_EXTENSIONS=mesa-vpu,nvidia \
```