---
seo_title: "Armbian 内核与 U-Boot 构建开关"
description: "Armbian 构建的内核与引导加载器开关：内核源码获取、配置、编译器、BTF、stubble UKI、ATF/TF-A 及 U-Boot 选项。"
---

> 译自 [docs/build-framework/switches/kernel-uboot.md](../../../docs/build-framework/switches/kernel-uboot.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 内核

控制内核与引导加载器如何获取、配置和构建的开关：内核源码与配置、编译器、内核特性（BTF、stubble UKI）、ATF/TF-A 和 U-Boot。

#### KERNEL_GIT

`string`

- `shallow`
- `full`
- 未设置（默认）：由系统决定

当必须从零构建内核时，选择 Linux 内核 git 树的获取方式。内核仓库非常庞大；为了避免 hammering 上游 git 服务器，Armbian 在 ghcr.io 上缓存每日的 git 树导出，只 `git fetch` 小的增量部分。

- `shallow` —— 针对单个 `stable` 分支的浅树。下载小、省磁盘；适合只构建单个内核的受限设备（SBC）。
- `full` —— 完整的树（Torvalds 的 `master` 加所有受支持的 `stable` 分支）。下载和磁盘占用都大，但随着时间推移，在一台机器上构建多个内核时（CI 服务器、开发工作站）效率更高。

#### KERNEL_COMPILER

`string`

用于编译内核的编译器。通常该选项由板卡配置设置，但也可以设为 `clang`，用 LLVM 编译内核。

示例：

```sh
./compile.sh KERNEL_COMPILER=clang
```

#### KERNEL_MENUCONFIG

`string` · 默认值：`menuconfig`

选择框架打开交互式内核配置编辑器时调用的 `make` 目标。默认的 `menuconfig` 给出熟悉的 ncurses 菜单；如果你更喜欢其他界面，可设为别的内核配置前端，如 `nconfig`、`xconfig` 或 `gconfig`。它只在构建确实停下来配置内核时才起作用（见 `KERNEL_CONFIGURE`），所以大多数非交互式构建根本碰不到它。

#### KERNEL_KEEP_CONFIG

`yes` | `no`

- `yes`：对同一分支、设备家族和版本的上次编译，使用其内核配置文件
- `no`：使用默认或用户提供的配置文件

复用之前一次针对同一分支、设备家族和版本的构建导出到输出 `config/` 目录的 `.config`，而不是从自带的或用户提供的 defconfig 重新开始。这正是让你交互式 `menuconfig` 的改动延续到下一次构建而不被丢弃的机制。想要从受跟踪的配置做干净、可复现的构建就保持关闭；在反复调整内核选项时打开它，免得每次都重新应用改动。

#### KERNEL_BUILD_DTBS

`string` · 默认值：`yes`

构建内核的设备树 blob（`make dtbs`）并与内核镜像一起打包，使从 DTB 启动的开发板获得匹配的硬件描述。默认开启，因为几乎所有 ARM 和 RISC-V 板子都依赖设备树；没有设备树的架构（如 amd64）会在其配置中设为 `no`。通常没有理由手动更改它。

#### KERNEL_INSTALL_TYPE

`string` · 默认值：`install`

选择安装已构建内核镜像所用的 `make` 目标，它因架构和镜像格式而异。大多数架构用 `install`；armhf 用 `zinstall` 安装其压缩的 `zImage`；某些家族（例如 Amlogic Meson）用 `uinstall` 安装 U-Boot 镜像。板卡和架构配置会设置正确的值，所以只有当移植的新平台内核产出不同的镜像类型时才需要覆盖它。

#### KERNEL_EXTRA_CFLAGS

`string` · 默认值：空

向内核的 `KCFLAGS` 追加额外标志，原样传给编译器作用于每个内核目标文件。它主要用于缓和较新工具链对较旧内核代码抛出的编译器错误——例如传入 `-Wno-error=enum-int-mismatch`，把某个本来会中止构建的警告降级。正常构建请留空；某些家族配置会为需要它的内核自动设置，所以只有在你追一个自己看得懂的构建失败时才在这里加标志。

#### DISABLE_KERNEL_PATCHES

`yes` | `no`（默认）

清空内核补丁目录，使构建不应用任何 Armbian 内核补丁，产出尽可能接近原版的上游内核。由于树外 Wi-Fi 驱动依赖那个打过补丁的树，这也会强制 `EXTRAWIFI=no`。正常镜像请保持关闭——这些补丁带有板卡修复和新特性——只有当你要测试某个问题是出在 Armbian 补丁、还是主线同样存在时才打开。

#### KERNEL_CVE_PATCHES

`yes` | `no`（默认）

应用 [armbian/cve](https://github.com/armbian/cve) 中 stable 内核尚未携带的内核安全修复。这些修复会先应用，作用在干净的 stable 树上。

- 只有属于 `KERNEL_CVE_SERIES` 系列的 stable 内核才能获得修复。厂商内核（由家族设置的 `KERNELSOURCE`）不行。
- 只有当内核 commit 恰好是系列基线时该系列才会应用。armbian/cve 会验证该系列能在这个 commit 上应用并构建。在其他 commit 上，构建会显示警告并在没有修复的情况下继续。
- 内核版本会多出一个 `CVE` 部分，带 armbian/cve commit 的短前缀，例如 `CVE890d`。armbian/cve 有新 commit 时通常会改变这一部分，内核会重新构建。
- 构建日志会把每条修复列为 `CVE-ID : subject`。
- 使用 `OFFLINE_WORK=yes` 时，构建会跳过这些修复。

若不设 `KERNEL_CVE_PATCHES=yes`，内核及其版本不会变化。

示例：

```sh
./compile.sh kernel BOARD=rockpro64 BRANCH=current KERNEL_CVE_PATCHES=yes
```

#### KERNEL_CVE_SERIES

`string` · 默认值：`6.18 7.3`

在 `KERNEL_CVE_PATCHES=yes` 时获得修复的内核系列。对于其他系列，构建会显示警告且不改变内核。

#### KERNEL_CVE_REPO / KERNEL_CVE_BRANCH

`string` · 默认值：`https://github.com/armbian/cve` / `main`

存放 CVE 修复系列的 git 仓库和分支。只有要测试 armbian/cve 的 fork 时才更改它们。

#### KERNEL_BTF

`string`

- `yes`
- `no`

控制内核是否带 BTF（BPF Type Format）调试信息构建，现代 eBPF 工具依赖它。默认情况下框架会根据构建宿主机的可用内存自动检测，因为 BTF/LD 步骤非常吃内存：在低内存宿主机上它会报错停下，而不是把 swap 打爆。设为 `no` 可接受不带 BTF 的构建，设为 `yes` 可在低内存宿主机上强制 BTF（代价是大量使用 swap）；家族代码可能设为 `no`，让某个平台彻底不启用。有关 BTF 的更多信息见 <https://docs.kernel.org/bpf/btf.html>

#### KERNEL_DO_STUBBLE

`string`

- `yes`
- `no`（默认）

构建并打包 [stubble](https://github.com/ubuntu/stubble)，即 Canonical 的 EFI stub（`systemd-stub` 的扩展），它能在启动时从硬件 ID 数据库加载并自动选择设备树。启用后，框架会为目标架构（`amd64`/`arm64`/`riscv64`）交叉编译 `stubble.efi`，并在内核打包阶段运行 `ukify`，组装一个统一内核镜像（UKI）`.efi`，其中打包内核、stubble stub、匹配的设备树（由 `finddtbs.py` 通过 `--devicetree-auto` 对照 hwids 数据库选出）以及用于 Secure Boot 吊销的 SBAT 段。

结果是一个单独签名的 UKI，可 EFI 启动并自动为运行中的板子挑出正确的设备树——面向通用的 UEFI-on-devicetree 镜像。它对 `uefidt` 家族（板子 `uefi-arm64-dt`）默认启用，其他地方需显式选择；通过 U-Boot 启动的板子不使用它。要求构建宿主机上有所需 systemd 版本的 `ukify` 并支持 `--devicetree-auto`。

#### STUBBLE_GIT_URL

`string` · 默认值：`https://github.com/ubuntu/stubble.git`

当 `KERNEL_DO_STUBBLE=yes` 时框架为获取 stubble 源码而克隆的 git 仓库；其他情况下无效果。默认为 Canonical 的上游仓库。覆盖它可针对 fork 或本地镜像构建——例如在防火墙之后构建，或固定某个打过补丁的 stubble 版本时。

#### STUBBLE_GIT_BRANCH

`string` · 默认值：`branch:main`

选择从 `STUBBLE_GIT_URL` 检出的 git 引用，采用框架惯用的 `type:name` 形式（`branch:`、`tag:` 或 `commit:`）。默认为 `branch:main`，即上游 stubble 的最新顶端。更改它可以固定某个特定 tag 或 commit 以获得可复现的构建，或在你的 fork 上跟随别的分支。

#### ATF_LOG_LEVEL

`integer` · 默认值：`40`

设置传给 ARM Trusted Firmware（TF-A）构建的 `LOG_LEVEL`，控制安全固件在早期启动期间往控制台打印多少内容。TF-A 使用粗粒度档位——数字越大越啰嗦，默认 `40`（info），更低的值如 `20`（仅 error/warning）让启动更安静。某些家族配置为获得更干净的启动输出而调低它；调试 TF-A 或安全世界启动问题时调高它。

#### ATF_SKIP_LDFLAGS

`string` · 默认值：`no`

去掉 `--no-warn-rwx-segment` 链接器标志——Armbian 通常在 TF-A 构建中添加它，用来平息较新 binutils 关于可写且可执行段的无害警告。若某个 TF-A 树的链接调用会拒绝或错误处理该标志，将其设为 `yes`，让构建彻底不再尝试传递它。大多数平台保持 `no`；这是按板子提供的逃生门，不是该全局更改的东西。

#### ATF_SKIP_LDFLAGS_WL

`string` · 默认值：`no`

控制 `--no-warn-rwx-segment` LD 标志如何交给 TF-A 构建。默认情况下它经由编译器传递，带上 gcc 用于向链接器转发选项的 `-Wl,` 前缀；如果某个 TF-A 构建把 `TF_LDFLAGS` 直接交给链接器（`ld`）而不是经过 gcc，就把它设为 `yes`，因为那里 `-Wl,` 前缀是错的。若干直接链接 TF-A 的家族将其设为 `yes`。当 `ATF_SKIP_LDFLAGS=yes` 彻底去掉该标志时，此项被忽略。

#### UBOOT_LOGLEVEL

`integer`

- `0` 到 `9`：设置 U-Boot 日志详细级别
- `6`：（默认）

设置 U-Boot 引导加载器在控制台上的啰嗦程度，通过 `CONFIG_LOG_MAX_LEVEL` 和 `CONFIG_LOG_DEFAULT_LEVEL` 烘入构建。刻度从 `0`（静默）到 `9`（最啰嗦）；默认 `6` 对应 info 级消息。调低（某些板子设 `1`）可获得安静、看起来更快的启动；调试启动失败需要看 U-Boot 在做什么时调高。

#### FORCE_UBOOT_UPDATE

`string` · 默认值：`no`

让板卡支持软件包的 post-install 脚本在运行中的系统上每次升级 BSP 时都重新把 U-Boot 刷入启动设备。默认关闭，因为就地重写引导加载器有风险——写入被中断或写错都可能让板子无法启动——所以 Armbian 通常发布 U-Boot 更新但不自动应用。某些引导加载器位于焊存储（SPI/eMMC）、必须与 rootfs 保持同步的板子在其配置中设了 `yes`；只有当你理解并接受该风险时才自己启用。

#### UBOOT_HASH_EXTRA

`string` · 默认值：空

混入 U-Boot 构件缓存哈希的额外文本，改动它即可让缓存的软件包失效，强制重新构建和重新打包 U-Boot。它存在的原因是某些 U-Boot 构建会引入外部二进制 blob（DDR 初始化、TEE、厂商固件），常规哈希输入看不到其内容；板卡配置会设置它——通常设为版本字符串或这些 blob 的校验和——使 blob 变化能可靠地触发全新构建。除非你要打包这样的树外 blob 并需要刷新缓存，否则留空。

#### SRC_EXTLINUX

`string` · 默认值：`no`

让镜像通过标准的 `extlinux/extlinux.conf` 文件启动，而不是 Armbian 自己的启动脚本和 `armbianEnv.txt`。设为 `yes` 时，框架会写一份供 U-Boot 的 distro-boot 读取的 extlinux 配置，并跳过安装传统启动脚本。对于 U-Boot 期望 extlinux/distro-boot 流程的平台，它按板子设置；使用 Armbian 启动脚本的板子请保持 `no`，因为两种机制互斥。