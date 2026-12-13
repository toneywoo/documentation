---
seo_title: "Armbian 文件系统与镜像构建开关"
description: "Armbian 构建的根文件系统类型、Btrfs 选项、LUKS 加密、分区大小与标签、扇区大小以及镜像压缩。"
---

> 译自 [docs/build-framework/switches/filesystem.md](../../../docs/build-framework/switches/filesystem.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 文件系统

根文件系统类型、加密、分区大小与标签，以及完成镜像的压缩方式。

## 根文件系统

#### ROOTFS_TYPE

`string` · 默认值：`ext4`

- `ext4`（默认）
- `f2fs`
- `btrfs`
- `nilfs2`
- `xfs`
- `nfs`

创建使用不同根文件系统而非默认 `ext4` 的镜像。对 `F2FS` 来说，需要把 `FIXED_IMAGE_SIZE` 设置为小于你 SD 卡容量的某个值。

#### BTRFS_CHECKSUM

`string`

- `crc32c`
- `xxhash`
- `sha256`
- `blake2`

覆盖 `btrfs` 文件系统默认的[校验和算法](https://btrfs.readthedocs.io/en/stable/Checksumming.html)。若未指定 `BTRFS_CHECKSUM`，校验和由 `mkfs.btrfs` 自动选择，目前默认为 `crc32c`。

!!! tip "提示"

    选择 `BTRFS_CHECKSUM=blake2` 可获得更好的错误检测能力，代价是更高的 CPU 占用。

#### BTRFS_COMPRESSION

`string` · 默认值：`zlib`

- `lzo`
- `none`
- `zlib`（默认）
- `zstd`

当选择 `ROOTFS_TYPE=btrfs` 时，选择 `btrfs` 文件系统的压缩方法和压缩级别。默认压缩为 `zlib`。

!!! tip "注意"

    脚本不检查输入变量（压缩比）的合法性。像 `zlib:1234` 这样的输入对脚本合法，对内核却不合法。注意设置该选项只影响镜像创建（缩小磁盘尺寸），不会调整 `/etc/fstab`；如果日常运行也想用压缩，就得由用户事后自行编辑 `/etc/fstab`（当心随机 IO 模式搭配重度压缩算法会带来严重的性能惩罚！）。

#### BTRFS_ROOT_SUBVOLUME

`string`

把 BTRFS 镜像用作文件系统时，卷 `/` 放在 btrfs 子卷 `@` 上。同一子卷会被设为默认值，这样挂载镜像时无需指定 `subvol=@` 选项。

使用 `BTRFS_ROOT_SUBVOLUME`，你可以为根文件系统子卷设置不同的名字：

```sh
./compile.sh ROOTFS_TYPE=btrfs BTRFS_ROOT_SUBVOLUME=@root
```

#### CRYPTROOT_ENABLE

`string`

- yes
- no

LUKS（Linux Unified Key Setup）是块设备加密的一项规范。它为数据确立了磁盘上格式，也确立了口令/密钥管理策略。LUKS 通过 dm-crypt 模块使用内核的 device mapper 子系统。

```title="When enabled, you need to provide additional information:"
CRYPTROOT_PASSPHRASE="MYSECRECTPASS"             # Mandatory, except with CRYPTROOT_AUTOUNLOCK
CRYPTROOT_AUTOUNLOCK="yes"                       # Default: no. Unattended unlocking with a keyfile; CRYPTROOT_PASSPHRASE is not used
CRYPTROOT_SSH_UNLOCK="yes"                       # Default: yes
CRYPTROOT_SSH_UNLOCK_PORT="2222"                 # Default: 2022
CRYPTROOT_MAPPER=armbian-root                   # Default: armbian-root
CRYPTROOT_PARAMETERS="custom cryptsetup options" # Default: --pbkdf pbkdf2
```

!!! tip "提示与警告"

    - 私钥可以放在 `$USERPATCHES_PATH/dropbear_authorized_keys`，否则它们会被生成到 `output/images/*.key` 文件中
    - 如果你想从头做加密部分，看看这篇[论坛帖子](https://forum.armbian.com/topic/15618-full-root-filesystem%C2%A0encryption%C2%A0on-an-armbian-system-new-replaces-2017-tutorial-on-this-topic/)。
    - 该功能可能无法在所有发行版上正常工作。
    - CRYPTROOT_MAPPER 名字可能影响并行镜像构建
    - CRYPTROOT_PARAMETERS 不能包含 `=`；各开关之间用空格分隔
    - CRYPTROOT_AUTOUNLOCK 把加密密钥存储在 /etc/rootfs.key
    - 使用 CRYPTROOT_AUTOUNLOCK 时，构建只用生成的 keyfile 格式化根分区，不使用 CRYPTROOT_PASSPHRASE。
    - 使用 CRYPTROOT_AUTOUNLOCK 时，某镜像的所有副本共享一把密钥。首次启动时，`armbian-luks-rekey` 会给每个安装生成自己的 keyfile，并用新的卷密钥在线重新加密根分区。完成之前系统会比较慢。motd 和桌面通知会显示进度。重启是安全的：重新加密会继续。分区扩容在重新加密（re-key）之后运行。
    - 重新加密（re-key）需要 LUKS2，即默认格式。LUKS1 根分区（在 CRYPTROOT_PARAMETERS 中用 `--type luks1`）会保留镜像密钥。
    - 当 motd 通知消失后，检查重新加密是否完成：日志以 `done` 结尾。该服务在跳过重新加密时（例如在 LUKS1 上）也会自行禁用。如果它失败了，镜像密钥仍然能解锁根分区。常见原因是 `/boot` 已满：参见 `BOOTSIZE`。该服务会在下次启动时再试。
    - CRYPTROOT_AUTOUNLOCK 防的是镜像密钥被重用，而不是磁盘被偷：密钥就在未加密的 `/boot` 上的 initramfs 里。要防磁盘被盗，请禁用 CRYPTROOT_AUTOUNLOCK 并设置 CRYPTROOT_PASSPHRASE。CRYPTROOT_SSH_UNLOCK 让你能通过 SSH 输入该口令。

```bash title="Check the first-boot re-key"
systemctl is-enabled armbian-luks-rekey          # disabled: finished or skipped
sudo tail -n 3 /var/log/armbian-luks-rekey.log   # last line: "<date> | done"
```

## 分区、大小与标签

#### SECTOR_SIZE

`value`

- `512`（默认，用于 SD/EMMC/…）
- `4096`（用于 UFS，需要 util-linux >2.41。已在 Debian Trixie 宿主机上测试）

构建在对裸镜像分区并用 losetup 挂载时传给 `sfdisk --sector-size` 和 `losetup -b` 的逻辑扇区大小，使分区表针对目标介质对齐。保持 `512`，它适合 SD 卡、eMMC 和大多数存储；只有基于 UFS 的设备才设 `4096`，它们暴露 4K 扇区，需要 util-linux 高于 2.41 的宿主机。

#### UEFISIZE

`integer`（MiB）· 默认值：`0`

在 x86 和部分 ARM64 板子等 UEFI 启动目标上，承载引导加载器的 UEFI/ESP（EFI 系统分区）的大小（MiB）；`0` 表示禁用，这是默认值，因为大多数 Armbian 板子通过 U-Boot 而非 UEFI 启动。GRUB 镜像默认为 512。在 GRUB 镜像上，把 `BOOTFS_TYPE` 设为 `ext4`（或 `ext2`）并设置 `BOOTSIZE`，可获得独立的 `/boot`。EFI 分区随后挂载在 `/boot/efi`。当 `CRYPTROOT_ENABLE=yes` 且没有独立 `/boot` 时，EFI 分区就是 `/boot`：`BOOTSIZE` 设定其大小，`UEFISIZE` 覆盖它。`BOOTSIZE` 在 1 到 8 之间时给出 512 MiB 默认值。

#### BIOSSIZE

`integer`（MiB）· 默认值：`0`

小型传统 BIOS 引导分区的大小（MiB），仅当 GPT 分区的镜像还必须能在旧的 BIOS/CSM x86 固件上启动时才需要，好让 GRUB 有地方嵌入其核心。默认为 `0`（无此分区），因为大多数镜像面向 UEFI，或面向不需要它的 ARM 板子。在 MBR 分区表上非零值会被拒绝，在那里它没有意义。

#### BOOTSIZE

`integer` · 默认值：`256`（需要独立 `/boot` 时）

独立 `/boot` 分区的大小（MB），当根文件系统自身放不下启动文件时创建——通常当 `ROOTFS_TYPE` 不是 `ext4`（btrfs、f2fs、nilfs2 等），或某块板子另有要求需要专用引导分区时。当 `BOOTFS_TYPE` 为 `ext4` 或 `ext2` 时，GRUB 镜像也会得到它；参见 `UEFISIZE`。在 `CRYPTROOT_ENABLE=yes` 且没有独立 `/boot` 的 GRUB 镜像上，`BOOTSIZE` 决定 EFI 分区（即 `/boot`）的大小。桌面镜像需要在那里为两份 initramfs 副本留出空间：用 `BOOTSIZE=2048`。空间更少时，CRYPTROOT_AUTOUNLOCK 的首次启动重新加密（re-key）可能失败。某些板子的引导加载器需要更多空间时，其板卡配置会覆盖该值；如果某次需要引导分区但该值留空或小到不可用，分区步骤会回退到 256 MB 默认值。除非你确定目标需要更大的 `/boot`，否则不要动它。

#### FIXED_IMAGE_SIZE

`integer`

强制输出镜像为固定的兆字节数，而不是默认行为（构建让镜像恰好大到能装下根文件系统即可）。当你需要可预测的镜像大小时设置它——例如为了适配特定的卡、为后续增长留空间，或者因为 f2fs 这类文件系统要求预先指定大小的镜像、没有它构建会拒绝继续。

#### EXTRA_ROOTFS_MIB_SIZE

`integer` · 默认值：`0`

在构建根据 rootfs 内容算出的大小之上，给根文件系统分区额外增加这么多 MiB 的自由空间。当默认余量太紧时用它——比如首次启动时安装的软件包、日志或数据——而不像 `FIXED_IMAGE_SIZE` 那样把整个镜像钉死在一个固定大小。

#### BOOT_FS_LABEL

`string` · 默认值：`armbi_boot`

创建独立 `/boot` 分区时写入的文件系统标签，使 `/etc/fstab` 和启动脚本能用稳定的名字引用它，而不是会漂移的设备节点。默认的 `armbi_boot` 对几乎所有构建都合适；只有当某块板子的引导加载器或外部工具期望特定标签时才覆盖它。

#### ROOT_FS_LABEL

`string` · 默认值：`armbi_root`

写入根分区的文件系统标签，让系统和内核命令行能通过标签（`root=LABEL=...`）而不是在不同板子和适配器之间会变的设备路径来定位根。默认的 `armbi_root` 适合标准构建；只有当下游有东西依赖特定根标签时才更改。

#### UEFI_FS_LABEL

`string` · 默认值：`armbi_efi`

FAT32 EFI 系统分区的文件系统标签。构建在运行 `mkfs.fat` 前会强制将其转为大写，因为 FAT32 卷标不区分大小写、且惯例是大写，所以像 `armbi_efi` 这样的值会显示为 `ARMBI_EFI`。当该分区应显示特定名字时覆盖它——如果 Windows 或 macOS 用户挂载这张卡，看到的就是这个标签。

#### UEFI_MOUNT_POINT

`string` · 默认值：`/boot/efi`

镜像内 EFI 系统分区的挂载目录，也是写入 `/etc/fstab` 的路径。默认的 `/boot/efi` 遵循常见的 Linux 惯例；某些家族会覆盖它，例如树莓派把它的引导加载器和配置放在 `/boot/firmware` 并挂载在那里。只有为了匹配某块板子期望的固件布局时才更改它。

#### UEFI_MOUNT_POINT_SKIP_FSTAB

`string` · 默认值：`no`

控制 EFI 分区是否获得一条生效的 `/etc/fstab` 条目。保持 `no` 时，分区在启动时正常挂载；设为 `yes` 则构建改为写入同样一条被注释掉的行，使 EFI 分区不被自动挂载。适用于直接访问 ESP、挂载后会受干扰的板子或固件，或你想自己管理该挂载的情形。

#### CHECK_LOOP_FOR_SIZE

`string` · 默认值：`yes`

防范一种竞态：loop 设备挂载后内核尚未报告其真实大小，可能导致镜像被截断或损坏。保持默认的 `yes` 时，构建会等待并检查 loop 设备报告了预期的大小再继续。只有为了绕开某台检查表现异常的宿主机时才设 `no`，并且要明白这样就失去了那层安全网。

#### FORCE_BOOTSCRIPT_UPDATE

`string`

- yes | no

- yes：强制在 bsp 软件包升级期间更新启动脚本

通常启动脚本（`boot.cmd`/`boot.scr`）被视为可由用户编辑，安装后便不再改动，这样板卡支持软件包升级不会覆盖本地的启动改动。设为 `yes` 则强制 BSP 软件包在每次升级时覆盖它——用于启动脚本必须始终跟随打包版本的板子。若干板卡配置自己设置了此项；除非你明确需要这种行为，否则保持未设置。

## 镜像压缩

#### SKIP_COMPRESSING

`comma/space-separated list of file extensions`

- 例如 `iso,qcow2`：即使 `COMPRESS_OUTPUTIMAGE` 启用了 `xz`/`zstd`，这些格式的镜像也保持不压缩
- 空：（默认）压缩一切

全局的、以逗号或空格分隔的镜像文件扩展名列表，即使 `COMPRESS_OUTPUTIMAGE` 要求 `xz` 或 `zstd`，列在此处的也保持不压缩。默认为空，所以每个产出的镜像都会被压缩。匹配到此处的镜像在 `COMPRESS_OUTPUTIMAGE` 含 `sha` 时仍会计算校验和；只是跳过压缩步骤。用于按原样消费的格式——直接导入虚拟机的 `qcow2`，或作为虚拟 CD 挂载的 `iso`——压缩只会给最终用户多加一步无谓的解压。

#### COMPRESS_OUTPUTIMAGE

`comma-separated list`

选择对完成镜像用于再分发时施加的后处理——校验和、GPG 签名和/或压缩归档——以下列 token 的逗号分隔列表给出。若留空（或 `no`），构建回退到 `sha,img`，产出带 SHA256 校验和的普通未压缩镜像。加上 `xz` 或 `zstd` 可发布压缩镜像，加上 `gpg` 可对其签名；两个嵌套的比率开关调节各压缩器的工作强度。

- sha：为镜像生成 SHA256 哈希
- gpg：使用 gpg 对镜像签名
- xz：仅用 xz 格式压缩镜像
  - **IMAGE_XZ_COMPRESSION_RATIO**（ 0 - 9 ）xz 镜像压缩级别。不设置时按宿主机自动选择（并在 stable `BETA=no` 构建中强制为 `0`）。调高时当心内存消耗
- zstd：仅用 zstd 格式压缩镜像
  - **ZSTD_COMPRESSION_LEVEL**（ 1 - 22 ）zstd 镜像压缩级别。不设置时按宿主机自动选择（从 `9` 起，线程和内存更多时最高到 `22`）。调高时当心内存消耗

#### IMAGE_XZ_MEMLIMIT

`string` · 默认值：约 10GiB

压缩镜像时交给 `xz --memlimit-compress` 的硬性内存上限，作为一道保险，让编码器在繁忙或小内存宿主机上自行下调线程数，而不是冒着被 OOM 杀掉的危险。默认情况下构建使用约 10 GiB，宿主机内存不足时自动降到实际可用量。在受限机器上可设置 `4GiB` 这样的显式值进一步封顶；如果内存充足、想让 xz 更激进地并行，也可调高它。

#### ROOTFS_COMPRESSION_RATIO

`integer` · 默认值：`5`

打包根文件系统 tarball 时应用的 zstd 压缩级别。默认 `5` 是快速、轻量的设置，适合正常构建过程中产出的一次性 rootfs；当构建改为生成共享的 rootfs 缓存构件时，它会把这个值提高到 `15`，用 CPU 时间换取更小的缓存下载，供后续许多构建复用。调高它以牺牲构建时间换取更小的本地 rootfs 归档，调低它则加快构建。

#### COMPRESS_MAX_THREADS

`integer` · 默认值：`16`

压缩镜像和 rootfs 时 xz/zstd 可用线程数的上限。构建通常用满宿主机所有的线程，封顶 `16`，因为超过之后多余线程带来的墙钟时间收益很小，却消耗大量内存。调低它可为其他工作留出 CPU 和内存；在大型、配置充足的构建宿主机上调高它。非数字或零值会被忽略并回退到默认 `16`。