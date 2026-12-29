---
seo_title: "Armbian 构建扩展钩子参考"
description: "Armbian 构建框架每个扩展钩子点位的参考，如 custom_kernel_config、post_family_config 与 run_after_build，用于定制 ARM 镜像构建。"
---

> 译自 [docs/build-framework/extensions/hooks.md](../../../docs/build-framework/extensions/hooks.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 扩展钩子

- 本页面由 armbian/build 源码自动生成。要从构建树重新生成它，运行
  [`./compile.sh show-extensions SHOW_EXTENSIONS=docs`](../commands/advanced.md#show-extensions)
  ——它还会列出由你自己的 userpatches 添加的钩子，这些本页面未涵盖。
- 钩子按字母序列出；构建按代码顺序调用它们，而不是按这个顺序。
- 单个钩子函数可以被[跳过/退出](index.md#如何退出某个特定的钩子函数)。

### `add_host_dependencies`
> *在安装宿主机依赖之前运行*

在这里把要安装的软件包追加到 `EXTRA_BUILD_DEPS` 数组，例如
`EXTRA_BUILD_DEPS+=("pkg")`。
可选地给软件包加一个 Docker 层组前缀，例如
`EXTRA_BUILD_DEPS+=("fs-tools::pkg")`；不带前缀的归入"core"。

### `armbian_kernel_config`
> *Armbian 核心默认的钩子点位，用于 pre-olddefconfig 的内核配置修改*

非用户用途。不要使用这个钩子，这是 Armbian 内部的。
请改用 `custom_kernel_config`，它运行得更晚，可以撤销这一步做过的任何事。
重要：这个钩子可能被运行多次，且其中一次可能还没有 .config 就位！
因此，如果你想修改内核配置，请用 "if [[ -f .config ]]; then" 检查一下。
无论如何，该钩子_必须_把有代表性的改动加入 `kernel_config_modifying_hashes`
数组，用于内核配置哈希。
请注意：手动更改选项不会检查 .config 文件的有效性。检查你的构建日志中
有没有警告。

### `artifact_kernel_version_parts`
> *自定义内核构件版本字符串的各个部分*

在所有内置版本部分收集完毕之后调用。
扩展可以修改：
- artifact_version_parts：key=value 对的关联数组
  - 添加：artifact_version_parts["T"]="gcc13.3"
  - 移除：unset artifact_version_parts["B"]
  - 修改：artifact_version_parts["S"]="custom"
- artifact_version_part_order：带 "NNNN-KEY" 条目的索引数组，用于可排序的插入
  - 添加：artifact_version_part_order+=("0085-_T")
  - 移除：从数组中删除条目，或在 artifact_version_parts 中 unset 该键
  以 "_" 开头的键不会包含在输出中（只使用值）。

### `atf_make_config`
> *自定义 ATF（TF-A）构建环境的钩子*

在 ATF 的编译器检查与 make 之前调用。make 继承构建环境：export 或 unset
变量来更改它，或设置 CCACHE / ATF_COMPILER，CC 与 CROSS_COMPILE 由它们
构建而来。

### `btrfs_root_add_subvolumes`
> 自定义的 btrfs rootfs 创建后钩子

当 rootfs 是 btrfs 时调用，就在 `@` 子卷创建之后，因此扩展可以添加其他
独立的 btrfs 子卷（同时创建它们的挂载点与 fstab 条目）。示例：
```bash
run_host_command_logged btrfs subvolume create $MOUNT/@home
run_host_command_logged btrfs subvolume create $MOUNT/@var
run_host_command_logged btrfs subvolume create $MOUNT/@var_log
run_host_command_logged btrfs subvolume create $MOUNT/@var_cache
run_host_command_logged btrfs subvolume create $MOUNT/@srv
```

### `btrfs_root_add_subvolumes_fstab`
> 自定义钩子，用于添加 btrfs 子卷的 fstab 条目

在 `btrfs_root_add_subvolumes` 之后调用，用于挂载额外的子卷并写出它们的
`/etc/fstab` 条目。示例：
```bash
run_host_command_logged mkdir -p $MOUNT/home
run_host_command_logged mount -odefaults${mountopts[$ROOTFS_TYPE]},subvol=@home $rootdevice $MOUNT/home
echo "$rootfs /home btrfs defaults${mountopts[$ROOTFS_TYPE]},subvol=@home 0 2" >> $SDCARD/etc/fstab
run_host_command_logged mkdir -p $MOUNT/var
run_host_command_logged mount -odefaults${mountopts[$ROOTFS_TYPE]},subvol=@var $rootdevice $MOUNT/var
echo "$rootfs /var btrfs defaults${mountopts[$ROOTFS_TYPE]},subvol=@var 0 2" >> $SDCARD/etc/fstab
run_host_command_logged mkdir -p $MOUNT/var/log
run_host_command_logged mount -odefaults${mountopts[$ROOTFS_TYPE]},subvol=@var_log $rootdevice $MOUNT/var/log
echo "$rootfs /var/log btrfs defaults${mountopts[$ROOTFS_TYPE]},subvol=@var_log 0 2" >> $SDCARD/etc/fstab
run_host_command_logged mkdir -p $MOUNT/var/cache
run_host_command_logged mount -odefaults${mountopts[$ROOTFS_TYPE]},subvol=@var_cache $rootdevice $MOUNT/var/cache
echo "$rootfs /var/cache btrfs defaults${mountopts[$ROOTFS_TYPE]},subvol=@var_cache 0 2" >> $SDCARD/etc/fstab
run_host_command_logged mkdir -p  $MOUNT/srv
run_host_command_logged mount -odefaults${mountopts[$ROOTFS_TYPE]},subvol=@srv $rootdevice $MOUNT/srv
echo "$rootfs /srv btrfs defaults${mountopts[$ROOTFS_TYPE]},subvol=@srv 0 2" >> $SDCARD/etc/fstab
```

### `build_custom_uboot`
> *允许扩展构建自己的 uboot*

用于下游 uboot 之类。
设置 \`EXTENSION_BUILT_UBOOT=yes\`，随后即可跳过常规编译。

### `build_host_tools`
> *在宿主机侧为构建构建所需的工具*

在源码抓取之后，构建构建所需的宿主机侧工具。

### `ccache_post_compilation`
> *在经 ccache 包装的编译完成后调用（无论成功或失败）*

适合显示远程缓存统计或其他构建后信息。

### `check_uboot_produced_binary_file`
> *检查一个产出的 u-boot 二进制*

对*每个*产出的 u-boot 二进制文件各调用一次，在把它们打包进 .deb 包之前。
你可以用它来分析产出二进制文件的正确性，或从中提取一些信息。
你可以用变量 binfile 访问二进制文件的完整路径，用 base_binfile 只访问
文件名。

### `compile_prepare_vars`
> *面向 ccache / sccache / 类似后端的编译缓存环境设置钩子*

由 main_default_start_build 调用一次，在所有扩展 prepare_config 钩子运行
之后、kernel/u-boot/ATF/Crust 的 make 调用开始之前。各实现 export 其后端
所需的环境变量（CCACHE、CCACHE_DIR、CCACHE_UMASK、SCCACHE_DIR……），以便
后面的数组构建代码捕获它们；如果需要 wrapper 前缀目录，则调整 PATH。
后端会把自己的名字追加到 COMPILE_CACHE_BACKENDS；启用多个后端是错误。

### `compile_wrapper_post`
> *缓存包装器及类似物的编译后钩子*

在被包装的编译命令完成（无论成功或失败）或被中断后调用一次。实现可以
显示统计、刷写远程缓存写缓冲、关停辅助服务器等。

### `compile_wrapper_pre`
> *缓存包装器（ccache、sccache……）及类似后端无关设置的编译前钩子*

在被包装的编译命令运行前一刻调用一次。实现可以将统计计数器归零、启动
长驻辅助进程、验证远程后端可达等。即使后面的 pre 钩子失败或构建被中断，
配对的 compile_wrapper_post 钩子也保证会触发，因此可以放心依赖对这里
启动的资源做清理。

### `create_partition_table`
> *仅当 USE_HOOK_FOR_PARTITION=yes 时调用，用于创建完整的分区表*

终于，我们可以拿到自己的分区表了。你得自己给 ${SDCARD}.raw 分区。
祝你好运。

### `crust_make_config`
> *自定义 Crust 构建环境的钩子*

在 Crust 的编译器检查与 make（先 defconfig，然后目标）之前调用。make
继承构建环境：export 或 unset 变量来更改它，或设置 CCACHE /
CRUST_COMPILER，CROSS_COMPILE 由它们构建而来。

### `custom_apt_repo`
> *自定义 apt sources.list.d 和/或部署仓库密钥*

在 Armbian 核心完成对 SDCARD 的 /etc/apt/sources.list.d/ 中
debian.sources/ubuntu.sources 与 armbian.sources 的设置之后调用。
如果 SKIP_ARMBIAN_REPO=yes，则存在的是 armbian.sources.disabled。
全局 Armbian GPG 密钥已被去 armor 并部署到 SDCARD 的
${APT_SIGNING_KEY_FILE}。
你可以实现这个钩子来添加、移除或修改 sources.list.d 条目，和/或部署
额外的 GPG 密钥。
重要：尊重 $CUSTOM_REPO_WHEN；如果它 ==rootfs，不要添加携带
armbian/build 产出 .deb 的仓库/组件。
理想情况下，如果 `$CUSTOM_REPO_WHEN==image-early`，也不要添加任何可能
冲突的仓库。
`$CUSTOM_APT_REPO==image-late` 在镜像构建的最后阶段传入，此时所有软件包
都已安装/升级完毕。

### `custom_kernel_config`
> *内核 .config 已就位，仍是 git 版本的干净状态*

在 ${LINUXCONFIG}.config 就位（.config）之后调用。
是直接定制 .config 的好地方。
Armbian 默认的 Kconfig 修改已经应用，可以被覆盖。
重要：这个钩子可能被运行多次，且其中一次可能还没有 .config 就位！
因此，如果你想修改内核配置，请用 "if [[ -f .config ]]; then" 检查一下。
无论如何，该钩子_必须_把有代表性的改动加入 `kernel_config_modifying_hashes`
数组，用于内核配置哈希。
请注意：手动更改选项不会检查 .config 文件的有效性。检查你的构建日志中
有没有警告。

### `custom_kernel_make_params`
> *编译前自定义内核 make 参数*

在所有标准 make 参数设置完毕、但调用 make 之前调用。
扩展可以修改以下数组：
- `common_make_params_quoted`——传给 make 的参数（例如 CROSS_COMPILE_COMPAT）
- `common_make_envs`——make 的环境变量

### `extension_finish_config`
> *在配置即将完成前给扩展最后一次配置机会*

在内核版本已设定、软件包名已确定等等之后。
它运行得*很晚*，是完成配置前的最后一步。
不要更改任何并非来自其他变量、或本应由用户配置的东西。

### `extension_metadata_ready`
> *元-元时刻！*

实现这个钩子，以处理/使用扩展管理器提供的元数据。
值得处理的东西：
- `"${EXTENSION_MANAGER_TMP_DIR}/hook_point_calls.txt"` 包含按顺序列出的
  所有被调用钩子点位。
- 对列表中的每个 hook_point，还会有更多文件包含关于该钩子点位的元数据。
  - `${EXTENSION_MANAGER_TMP_DIR}/hook_point.orig.md` 包含调用点处的钩子
    文档（行内文档），希望是 Markdown 格式。
  - `${EXTENSION_MANAGER_TMP_DIR}/hook_point.compat` 包含这些钩子的兼容名。
  - `${EXTENSION_MANAGER_TMP_DIR}/hook_point.exports` 包含_被导出_的
    环境变量。
  - `${EXTENSION_MANAGER_TMP_DIR}/hook_point.vars` 包含_所有_环境变量。
- `${defined_hook_point_functions}` 是_所有_已定义钩子点位函数及其扩展
  信息的映射。
- `${hook_point_function_trace_sources}` 是_构建期间确实被调用过的_所有
  钩子点位函数及其 BASH_SOURCE 信息的映射。
- `${hook_point_function_trace_lines}` 相同，但是 BASH_LINENO 信息。
这个钩子完成后，`${EXTENSION_MANAGER_TMP_DIR}` 将被移除。

### `extension_prepare_config`
> *允许扩展在用户配置完成后准备自己的配置*

实现者应保留预先设置的变量值，但可以设置默认值和/或对它们做校验。
它在 user_config *之后*运行。不要更改任何并非来自其他变量、或本应由
用户配置的东西。

### `fetch_custom_uboot`
> *允许扩展抓取额外的 uboot 源码*

用于下游 uboot 之类。
这在 `fetch_from_repo` 之后、实际编译 u-boot 之前进行。

### `fetch_sources_tools`
> *抓取工具与构建所需的宿主机侧源码*

尽早运行，通过 fetch_from_repo 或其他方式为所需工具获取源码。

### `format_partitions`
> *如果你创建了自己的分区，这是格式化它们的好时机*

loop 设备已挂载，因此 ${LOOP}p1 是它的第一个分区，等等。

### `grub_early_config`
> 允许早期的 GRUB 配置。

这在 `configure_grub` 之后、清空 /boot/dtb* 之后调用。
chroot（$MOUNT）尚未挂载。

### `grub_late_config`
> 允许晚期的 GRUB 配置。

这在 grub-install 与 update-grub 之后调用。
chroot（$MOUNT）已挂载。将要执行完整性检查。

### `grub_pre_install`
> 在实际安装 GRUB 并运行 update-grub 之前，用于 GRUB 调校的最后一刻钩子。

chroot（$MOUNT）已挂载。

### `host_dependencies_known`
> *在所有宿主机依赖都已知（但尚未安装）后运行*

此时我们可以读取 `${FINAL_HOST_DEPS}`，但更改它不会有任何效果。
所有依赖——包括默认/核心依赖以及通过 `EXTRA_BUILD_DEPS` 数组添加的依赖
——在此时都已确定，但尚未安装。

### `host_dependencies_ready`
> *在所有宿主机依赖都安装后运行*

此时我们可以读取 `${FINAL_HOST_DEPS}`，但更改它不会有任何效果。
所有依赖——包括默认/核心依赖以及通过 `EXTRA_BUILD_DEPS` 数组添加的依赖
——在此时都已安装。系统时钟尚未同步。

### `host_pre_docker_launch`
> *在 Docker 容器启动前一刻在宿主机上运行*

扩展可以通过向 DOCKER_EXTRA_ARGS 数组追加来添加 Docker 参数。
每个数组元素应是一个完整的参数（例如 "--env" 与 "MY_VAR=value" 作为
分开的元素）。
示例：DOCKER_EXTRA_ARGS+=("--env" "MY_VAR=value" "--mount" "type=bind,src=/a,dst=/b")
可用的变量：
  - DOCKER_ARGS[@]：当前的 Docker 参数（不要直接修改）
  - DOCKER_EXTRA_ARGS[@]：用于追加 docker run 额外参数的数组
  - DOCKER_ARMBIAN_TARGET_PATH：容器内的路径（/armbian）

### `image_specific_armbian_env_ready`
> *镜像构建期间，armbianEnv.txt 已就绪、可做镜像特定的定制（不在 BSP 中）*

你可以在这里写 `"${SDCARD}/boot/armbianEnv.txt"`，保证它存在。

### `kernel_copy_extra_sources`
> *把额外的内核源码拷贝到正在编译的内核的钩子*

### `kernel_extra_create_patches`
> *在 kernel_drivers 之后为内核暂存更多补丁*

这在 kernel_drivers_create_patches（wifi-drivers）之后调用，可用于暂存
更多待应用的补丁。它在实际打补丁前一刻进行，因此在任何哈希完成之后。
这让实现者可以暂存自定义补丁（例如把树外驱动弄进 userpatches），而不
影响内核版本/哈希。

### `kernel_make_config`
> *自定义内核 make 环境与参数的钩子*

在为内核编译调用 make 前一刻调用。
可修改的数组：
  - common_make_envs[@]：经 "env -i" 传递的环境变量（例如 CCACHE_REMOTE_STORAGE）
  - common_make_params_quoted[@]：make 命令参数（例如自定义 flag）
可用的只读变量：
  - KERNEL_COMPILER、ARCHITECTURE、BRANCH、LINUXFAMILY

### `late_family_config`
> *晚期默认值/覆盖，KERNELSOURCE/BRANCH 与 BOOTSOURCE/BRANCH 等的主要钩子点位*

### `mainline_kernel_decide_version`
> *基于家族 / KERNEL_MAJOR_MINOR 等决定 KERNELBRANCH*

当我们知道该家族使用主线（但并未设置 KERNELSOURCE）、而家族/板子/钩子
还没有确定 KERNELBRANCH（tag/branch/commit 引用）时，运行这个钩子。
所有钩子按通常顺序调用，最后一个设置它的"获胜"。
预期这里的钩子能够：
- 如果内核处于 RC 期，把比如 6.7 转换为 tag:v6.7-rc7
- 把某些家族（或所有家族）"锁定"到分支中的某个 tag；比如把 6.6 转换为
  tag:v6.6.6
- 更改 KERNELSOURCE，以适应尚未出现在稳定内核 git 树中的过新 -rc 发布

### `post_aggregate_packages`
> *在所有聚合完成之后*

在聚合所有软件包列表之后调用。
此钩子调用后软件包仍会被安装。不过不可能更改任何东西。

也称为（仅为向后兼容）：
- `user_config_post_aggregate_packages`

### `post_armbian_repo_customize_image`
> *在 post_customize_image 之后运行，且在 Armbian 标准仓库已被启用时才运行*

所有仓库都已启用，包括 Armbian 仓库与自定义仓库。
你可以在这里从 Armbian 仓库安装软件包。

### `post_build_image`
> *自定义构建后钩子*

在最终 .img 文件构建完成之后、（可能）被写入 SD 写入器之前调用。
- *注意*：这个钩子过去用参数（$1）接收产出的最终镜像。
  - 现在它以环境变量 `${FINAL_IMAGE_FILE}` 传入
这是修改 `$CARD_DEVICE` 的最后可能机会。

### `post_build_image_write`
> *自定义构建后钩子*

在最终 .img 文件就绪、并可能已写入 SD 卡之后调用。
镜像的完整路径在 `${built_image_file}` 中可用。

### `post_config_uboot_target`
> *允许扩展在配置之后、编译某个 u-boot 目标之前做准备*

某些 u-boot 目标在编译前需要额外的配置或预处理。
编译前更改 u-boot .config 的最后机会。
也是更改（局部）数组 `uboot_cflags_array` 的唯一机会。

### `post_create_partitions`
> *在所有分区都创建之后、尚未格式化时调用*

### `post_customize_image`
> *customize-image.sh 之后的钩子*

在 customize-image.sh 脚本运行之后、overlay 被卸载之后运行。
注意：此时只启用了发行版默认仓库；不能使用 Armbian 或自定义仓库。

也称为（仅为向后兼容）：
- `image_tweaks_post_customize`

### `post_determine_cthreads`
> *给配置一个以编程方式修改 CTHREADS 的机会。例如构建服务器用超线程数减 1 可能更好。*

在任何编译工作开始之前很早调用。

也称为（仅为向后兼容）：
- `config_post_determine_cthreads`

### `post_family_config`
> *给配置一个覆盖家族/架构默认值的机会*

这个钩子在家族配置（`sources/families/xxx.conf`）被 source 之后调用。
由于家族可以覆盖来自用户配置与板卡配置的值，它常被反过来用于覆盖那些值。

也称为（仅为向后兼容）：
- `config_tweaks_post_family_config`

### `post_family_config_branch_<branch>`
> *给配置一个按分支覆盖家族/架构默认值的机会*

这个钩子在家族配置（`sources/families/xxx.conf`）被 source 之后、且
`post_family_config()` 钩子已经运行之后调用。
其唯一目的是避免在板卡配置里写 "case ... esac for $BRANCH"，让不同分支
可以用分开的函数。不客气。

### `post_family_tweaks`
> *自定义由 $LINUXFAMILY 特定的 family_tweaks 所做的调校*

它在软件包安装进 rootfs 之后、启用附加服务之前运行。
它让实现者能在软件包安装后、rootfs（`${SDCARD}`）尚处原始状态时访问它。

### `post_family_tweaks_bsp`
> *family_tweaks_bsp 会覆盖配置中的内容，所以给它一个覆盖家族调校的机会*

这应由配置来实现，用于调校 BSP，在板子或家族有过机会之后。
你可以在这里写 `$destination`，它会被打包。
你还可以向 `preinst_functions`、`postinst_functions` 与 `postrm` 数组追加，
这些函数的_内容_将分别被加入 preinst、postinst 与 postrm 脚本。

### `post_install_kernel_debs`
> *允许配置对已安装的内核/头文件做更多事*

在软件包、u-boot、内核与头文件安装进 chroot 之后、BSP 安装之前调用。

### `post_post_debootstrap_tweaks`
> *在 chroot 已卸载、移除 diversions 与 qemu 之后运行*

在 `${SDCARD}` 文件系统被拷贝到最终介质之前，动它的最后机会。

也称为（仅为向后兼容）：
- `config_post_debootstrap_tweaks`

### `post_repo_customize_image`
> *在 post_customize_image 之后、仓库已被启用后运行*

所有仓库都已启用，包括自定义仓库；Armbian 仓库不保证被启用。
你可以在这里从默认的 Debian/Ubuntu 仓库或自定义仓库安装软件包。
要从 Armbian 仓库安装软件包，请使用 post_armbian_repo_customize_image
钩子。

### `post_uboot_custom_postprocess`
> *允许扩展在 uboot_custom_postprocess 之后做额外的 u-boot 后处理*

用于在 u-boot 编译并后处理之后对产出二进制文件动手脚。

### `post_umount_final_image`
> *允许配置在卸载之后对镜像动手脚*

在 `/root` 与 `/boot` 都卸载之后调用。

也称为（仅为向后兼容）：
- `config_post_umount_final_image`

### `post_write_sdcard`
> *在把 img 写入 sdcard 之后运行*

在镜像被写入 `${device}` 之后、验证它之前。
你仍然可以设置 SKIP_VERIFY=yes 来跳过验证。

### `post_write_uboot_platform`
> *允许自定义写入 uboot——仅在镜像构建期间*

在 `write_uboot_platform()` 之后调用。
它收到 `UBOOT_CHROOT_DIR`，其中是 chroot 内 u-boot 目录的完整路径。
重要：这只在构建系统内被调用。
请注意 `write_uboot_platform()` 也会在板子侧被调用，比如更新 uboot 时
（例如 nand-sata-install）。

### `pre_config_uboot_target`
> *允许扩展在配置与编译某个 u-boot 目标之前做准备*

某些 u-boot 目标在编译前需要额外的配置或预处理。
例如，更换 `${BIN_WORK_DIR}/python` 符号链接即可更改 Python 版本。

### `pre_customize_image`
> *在 customize-image.sh 之前运行*

这个钩子在 `customize-image-host.sh` 被调用之后、overlay 挂载之前调用。
因此它可用于与 `customize-image-host.sh` 相同的用途。
注意：此时只启用了发行版默认仓库；不能使用来自 Armbian 或自定义仓库的
软件包。
如果你需要仓库，请考虑 `post_armbian_repo_customize_image` 或
`post_repo_customize_image`。

也称为（仅为向后兼容）：
- `image_tweaks_pre_customize`

### `pre_install_distribution_specific`
> *给配置一个在 install_distribution_specific 之前行动的机会*

在 `create_rootfs_cache`（_准备基础 rootfs：解包缓存或从零创建_）之后、
`install_distribution_specific`（_安装发行版与板子特定应用_）之前调用。

也称为（仅为向后兼容）：
- `config_pre_install_distribution_specific`

### `pre_install_kernel_debs`
> *在安装 Armbian 构建的内核 deb 软件包之前调用*

在这里 `KERNELSOURCE='none'` 还不算晚，可以避免内核安装。

### `pre_package_kernel_headers`
> *打包前修正内核头文件*

某些（legacy/厂商）内核在打包前需要对产出的内核头文件做预处理。
用这个钩子来做，方式是就地修改 `${headers_target_dir}` 目录中的文件。
内核源码可在 `${kernel_work_dir}` 中找到。

### `pre_package_kernel_image`
> *打包内核前修正 Image/uImage/zImage*

某些（legacy/厂商）内核在打包前需要对产出的 Image/uImage/zImage 做预处理。
用这个钩子来做，方式是就地修改 `${kernel_pre_package_path}` 目录中的文件。
最终将被使用的文件存放在 `${kernel_image_pre_package_path}`——你不该
更改它。

### `pre_package_uboot_image`
> *允许在 u-boot 打包前做最后一刻的改动*

这应由配置来实现，用于调校 uboot 软件包，在板子或家族有过机会之后。
你可以在这里写 `$destination`，它会被打包。
你还可以向 `postinst_functions` 数组追加，这些函数的_内容_将被加入
postinst 脚本。

### `pre_prepare_partitions`
> *允许为 mkfs 自定义选项*

这是更改 mkfs 选项、类型等东西的好时机。

也称为（仅为向后兼容）：
- `prepare_partitions_custom`

### `pre_umount_final_image`
> *允许配置在卸载之前对镜像动手脚*

在 `/root` 与 `/boot` 卸载之前调用。

也称为（仅为向后兼容）：
- `config_pre_umount_final_image`

### `pre_update_initramfs`
> *允许配置介入 initramfs 创建过程*

在 rsync 已把目标上的 `/root` 与 `/root` 同步之后、调用 `update_initramfs`
之前调用。

也称为（仅为向后兼容）：
- `config_pre_update_initramfs`

### `prepare_image_size`
> *允许基于 $rootfs_size 动态决定大小*

在 `${rootfs_size}` 已知之后、`${FIXED_IMAGE_SIZE}` 被纳入考虑之前调用。
是基于 `rootfs_size` 决定 `FIXED_IMAGE_SIZE` 的好地方。
UEFISIZE 可设为 0 表示不设 UEFI 分区，或设为以 MiB 为单位的大小来包含
一个 UEFI 分区。
设置 `USE_HOOK_FOR_PARTITION`=yes、然后实现 create_partition_table 钩子
点位的最后机会。

也称为（仅为向后兼容）：
- `config_prepare_image_size`

### `prepare_root_device`
> *专门的存储扩展通常把根设备变换为映射设备，应在这里挂入 *

在此阶段 ${rootdevice} 已被定义、指向一个 loop 设备分区。映射根设备的
扩展必须相应地更新 rootdevice。

### `run_after_build`
> *构建后运行的函数的钩子，例如更改 `$SRC` 的属主*

确实是最后被调用的钩子之一。构建已结束。祝贺。
- *注意：*只有在构建过程中没有错误时它才会运行。

### `uboot_make_config`
> *自定义 u-boot make 环境的钩子*

在为 u-boot 编译调用 make 前一刻调用。
可修改的数组：
  - uboot_make_envs[@]：经 "env -i" 传递的环境变量（例如 CCACHE_REMOTE_STORAGE）

### `user_config`
> *调用带用户覆盖的函数*

允许覆盖在其他任何地方设置的配置值。