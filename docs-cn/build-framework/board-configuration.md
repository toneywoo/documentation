---
seo_title: "Armbian 板卡配置变量"
description: "Armbian 板卡 .conf 文件中每个变量的参考：BOARD_NAME、BOARD_VENDOR、BOARDFAMILY、BOOTCONFIG、KERNEL_TARGET、内核模块、分区、控制台等。"
---

> 译自 [docs/build-framework/board-configuration.md](../../docs/build-framework/board-configuration.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 板卡配置

Armbian 支持的每块板子都由一个位于
[`config/boards/<board>.conf`](https://github.com/armbian/build/tree/main/config/boards)
（或视[支持状态](#支持状态)为 `.csc` / `.tvb` / `.wip` / `.eos`）的配置文件描述。
它的变量声明板子的名称、家族、引导器、内核目标，以及框架在构建该板子时
应用的其他构建时设置。本页是全部这些变量的参考；要从零添加一块全新的
板子，请从[添加开发板](adding-a-board.md)开始。

!!! tip

    如果某个变量不清楚，grep 源码找上下文：
    `grep -r -A5 -B5 "VARIABLE_HERE" /path/to/armbian/build`

## 身份标识

#### BOARD_NAME

`string` · 必填

用于欢迎文本、主机名及其他地方的、人类可读的板子名称。惯例是
`COMPANY PRODUCT VERSION`。它经常被脚本逻辑（以及 hack）引用，所以请与
板卡配置中声明的名称保持一致。

- 示例：`OLIMEX Teres A64`

#### BOARD_VENDOR

`string` · 必填

板子的厂商/制造商 slug，用小写书写（例如 `radxa`、`xunlong`、`sinovoip`、
`amlogic`）。它按制造商对板子分组，并在 CI 中校验——留空的板卡配置会被拒绝。

- 示例：`radxa`

#### BOARDFAMILY

`string` · 必填

板子所属的家族。它选择构建时应用的家族特定配置——温度限制、LED 行为、
默认 CPU 频率等。该值必须匹配
[`config/sources/families/`](https://github.com/armbian/build/blob/main/config/sources/README.md)
下定义的某个家族。

- 示例：`sun50iw1`

#### BOARD_MAINTAINER

`GitHub 用户名空格分隔列表` · 推荐

板子的维护者，按 GitHub 用户名。无人维护的板子容易荒废，所以此项为空时
CI 会告警；无人维护（`.csc`）的板子此项留空。

#### INTRODUCED

`year` · 推荐

板子首次上市的年份。用于盘点与排序。

- 示例：`2022`

## 引导器与 U-Boot

#### BOOTCONFIG

`u-boot 标识符`

构建所用 U-Boot defconfig 的名称，不带 `_defconfig` 后缀。在
[U-Boot 源码树](https://github.com/u-boot/u-boot/tree/master/configs)中查找
匹配的配置。

- 示例：`teres-i`

#### CRUSTCONFIG

`crust 标识符`

构建所用 [crust](https://github.com/crust-firmware/crust) defconfig 的名称。
仅当板子使用带 AR100 协处理器的 Allwinner CPU、且其 SoC 受 crust 固件支持时
才设置；在 [crust 源码树](https://github.com/crust-firmware/crust/tree/master/configs)
中查找该值。

- 示例：`nanopi_m1_defconfig`

#### BOOT_LOGO

`string` · 默认：`desktop`

是否显示 Plymouth 启动 logo。仅在需要偏离默认值时才设置它。

- `desktop`（默认）：在桌面镜像上显示 logo
- `yes`：在标准 CLI 镜像上也显示 logo。最小镜像没有 Plymouth，除非 `PLYMOUTH=yes`。
- `no`：从不显示 logo

#### BOOT_FDT_FILE

`string`

当指定设备树与 U-Boot 会自动选择的那个不同时，强制使用指定的设备树。

- `[family]/[file.dtb]`：改用这个设备树
- `none`：不使用设备树配置
- 示例：`rockchip/rk3568-rock-3-a.dtb`

#### OVERLAY_PREFIX

`string`

设备树与覆盖（overlay）文件路径的前缀。它用于为
[`DEFAULT_OVERLAYS`](#default_overlays) 构造覆盖文件路径，并以
`overlay_prefix=` 写入 `armbianEnv.txt`，使运行中的系统从正确的目录加载覆盖。

- 示例：`sun8i-h3`

#### DEFAULT_OVERLAYS

`空格分隔的 dtb 覆盖列表`

默认启用的设备树覆盖。每个家族自带一个基础 dtb，但各板子暴露的 SoC 功能
不同（一块板子可能接了四个 USB 口而另一块没有），所以要按板子打开相关的
覆盖。与 [`OVERLAY_PREFIX`](#overlay_prefix) 结合用于定位覆盖文件。

- 示例：`usbhost0`、`usbhost2`、`usbhost3`、`cir`、`analog-codec`、`gpio-regulator-1.3v`、`uart1`

#### FORCE_BOOTSCRIPT_UPDATE

`boolean`

- `yes`：每次升级 BSP 包时强制覆盖启动脚本
- `no`（默认）：把启动脚本视为可由用户编辑，不去动它

通常启动脚本（`boot.cmd` / `boot.scr`）安装后就不再改动，以免板级支持包
升级覆盖本地修改。对于启动脚本必须始终跟随打包版本的板子设为 `yes`；
大约有二十来个板卡配置这么做。除非明确需要该行为，否则保持未设置。

共用通用启动脚本的板子使用[启动脚本模板化](bootscript-templating.md)，
而不是每块板子一份普通启动脚本。

## 内核

#### KERNEL_TARGET

`逗号分隔的内核分支列表` · 必填

为该板子构建哪些内核分支。标准值为 `legacy`、`current` 和 `edge`；
许多板子还通过 `vendor`（以及 `vendor-edge` 等变体）构建 SoC 厂商内核。
可以列出任何有效的分支名。没有 `KERNEL_TARGET` 的板子会导致构建失败。

- 示例：`current,edge` 或 `vendor,current,edge`

#### KERNEL_TEST_TARGET

`逗号分隔的内核分支列表` · 推荐

当要测试的分支与构建目标不同时，要测试的内核分支；它也驱动构建列表的
生成，并记录在 `/etc/armbian-release` 中。（内部开关。）

- 示例：`current,edge`

#### MODULES

`空格分隔的内核模块列表`

为**所有**内核分支在启动时加载的内核模块。构建把每个名字写进镜像上的
`/etc/modules`，使这些模块在运行中的板子上被早期自动加载。

#### MODULES_CURRENT / MODULES_LEGACY / MODULES_EDGE

`空格分隔的内核模块列表`

同 [`MODULES`](#modules)，但只作用于单个内核分支（后缀指明分支——任何分支
都行，例如 `MODULES_VENDOR`）。设置了分支特定列表时，它对该分支**代替**
通用的 `MODULES`，而非叠加在其上。

#### MODULES_BLACKLIST

`空格分隔的内核模块列表`

为**所有**内核分支列入黑名单/拒绝的内核模块。每个名字写进镜像上的
`/etc/modprobe.d/blacklist-<board>.conf`，使其不会被自动加载。

#### MODULES_BLACKLIST_CURRENT / MODULES_BLACKLIST_LEGACY / MODULES_BLACKLIST_EDGE

`空格分隔的内核模块列表`

同 [`MODULES_BLACKLIST`](#modules_blacklist)，但只作用于单个内核分支
（后缀指明分支）。分支特定的黑名单对该分支替代通用的 `MODULES_BLACKLIST`，
而非在其基础上追加。

## 分区与文件系统

#### IMAGE_PARTITION_TABLE

`string` · 默认：`msdos`

镜像的磁盘标签类型。

- `msdos`（默认）：DOS/MBR 磁盘标签
- `gpt`：GPT 磁盘标签

#### BOOTFS_TYPE

`string` · 默认：`ext4`

启动分区的文件系统。

- `none`：`/boot` 保留在根文件系统上（不设独立启动分区）
- `ext4`（默认）：[Fourth Extended Filesystem](https://en.wikipedia.org/wiki/Ext4)
- `ext2`：[Second Extended Filesystem](https://en.wikipedia.org/wiki/Ext2)
- `fat`：[FAT32](https://en.wikipedia.org/wiki/File_Allocation_Table#FAT32)

#### BOOTSIZE

`integer`（MiB）· 默认：`256`（当需要独立 `/boot` 时）

独立 `/boot` 分区的大小，单位 MiB，在需要时创建。如果板子的引导器需要更多
空间，可覆盖此值；当需要启动分区但该值留空或小到不可用时，分区步骤会回退
到 256 MiB。

## 控制台与硬件

#### SERIALCON

`逗号分隔的终端接口列表 [:bandwidth]` · 默认：`ttyS0`

系统启用哪些串口控制台（每个都会启动一个 getty，该值还会传给启动脚本和
U-Boot）。追加 `:bandwidth` 可让控制台以非默认波特率运行。未设置时默认为
`ttyS0`。

- 示例：`ttyS0:15000000,ttyGS1`

#### DEFAULT_CONSOLE

`string` · 默认：未设置

启动输出的默认控制台，以 `console=` 写入 `armbianEnv.txt`——对无头设备
很有用。

- `serial`：把启动消息发到串口控制台
- `both`：串口和显示器
- 未设置（默认）：沿用家族默认值

#### DESKTOP_SUPPORT

`boolean`

- `yes`（默认）：板子获得桌面与 CLI 镜像
- `no`：板子只获得 CLI 镜像

在没有显示器或没有可用桌面的板子上设 `no`。它有三个效果：

- 构建列表会跳过该板子的桌面目标。要在板子文件里设置，而不是家族文件：构建列表清单只读板子文件。
- 为该板子做的桌面构建会报错停止。
- Plymouth 关闭。

`HAS_VIDEO_OUTPUT` 已移除。板子设置它时，构建会报错停止。框架在家族文件里忽略它。

#### POWER_MANAGEMENT_FEATURES

`boolean`

- `yes`：启用 systemd 睡眠模式（挂起、休眠、混合睡眠）
- `no`（默认）：禁用所有睡眠模式

控制构建出的镜像是否允许系统睡眠。默认关闭，因为在大多数单板计算机上
挂起/休眠不稳定；只在已知睡眠可用的硬件上启用。

#### CPUMIN

`integer`（kHz）

系统降频到的最低 CPU 频率。默认值因家族而异（例如 sunxi8 板子上是
`480000`）；仅在需要覆盖家族默认值时设置。

#### CPUMAX

`integer`（kHz）

系统升频到的最高 CPU 频率。默认值因家族而异（例如 sunxi8 板子上是
`1400000`）；仅在需要覆盖家族默认值时设置。

#### GOVERNOR

`string`

CPU 频率调速器（governor），例如 `ondemand`、`schedutil` 或 `performance`。
当任何簇使用 `ondemand` 时，启动时会应用 ondemand 调优参数。

#### CPUMIN_POLICY*n*, CPUMAX_POLICY*n*, GOVERNOR_POLICY*n*

`CPUMIN`/`CPUMAX` 为 `integer`（kHz），`GOVERNOR` 为 `string`

在 big.LITTLE SoC 上为单个 CPU 簇覆盖 `CPUMIN`、`CPUMAX` 和 `GOVERNOR`。
`<n>` 是该簇的第一个 CPU，如 `/sys/devices/system/cpu/cpufreq/policy<n>`。
例如 `GOVERNOR_POLICY4=performance` 设置的是 RK3399 的 Cortex-A72 簇。
构建会拒绝非整数的频率。

#### CPUBOOST

`string` · 默认：`false`

- `true`：启动时启用 CPU boost
- `off`：启动时禁用 CPU boost
- `false`（默认）：保持内核默认

构建会把所有 CPU 频率值写入 `/etc/default/cpufrequtils`。
`armbian-hardware-optimization` 在启动时应用它们，`armbian-config` 可以
修改它们。

## 软件

#### SKIP_ARMBIAN_REPO

`boolean` · 默认：`no`

- `yes`：镜像中排除 Armbian apt 仓库（`armbian.sources` 保持 `.disabled`）
- `no`（默认）：包含 Armbian 仓库

构建不带 Armbian apt 仓库的镜像，系统只能看到 Debian/Ubuntu 基础仓库。
在其仓库尚不存在的新发布版本开发期间，或对于不能从 Armbian 拉包的定制
镜像，这很有用。

#### PACKAGE_LIST_BOARD

`空格分隔的软件包列表`

在家族与发行版默认值之外，为该板子的镜像额外安装的软件包。

#### PACKAGE_LIST_BOARD_REMOVE

`空格分隔的软件包列表`

要从该板子的镜像中移除的软件包。

#### DESKTOP_AUTOLOGIN

`boolean` · 默认：`no`

- `yes`：自动登录到桌面
- `no`（默认）：显示桌面登录提示符

## 已弃用

#### BOOTCONFIG_LEGACY / BOOTCONFIG_CURRENT / BOOTCONFIG_EDGE

`u-boot 标识符`

按分支的 U-Boot defconfig 覆盖。已弃用——改用 [`BOOTCONFIG`](#bootconfig)。

#### PACKAGE_LIST_BOARD_DESKTOP / PACKAGE_LIST_BOARD_DESKTOP_REMOVE

`空格分隔的软件包列表`

仅桌面的软件包增删列表。已弃用——改用
[`PACKAGE_LIST_BOARD`](#package_list_board) /
[`PACKAGE_LIST_BOARD_REMOVE`](#package_list_board_remove)。

## 支持状态

板子的支持状态编码在其配置文件的扩展名中，并显示在登录提示符处：

| 文件扩展名 | 说明 |
|:--|:--|
| `.conf` | 标准、受支持的板子 |
| `.csc` 或 `.tvb` | 社区作品，或无在职维护者 |
| `.wip` | 进行中 |
| `.eos` | 生命周期结束 |