---
title: 安装到内置存储
seo_title: "把 Armbian 安装到 eMMC、SSD、NVMe 或 UFS"
description: "用 armbian-install 把 Armbian 从 SD 卡搬走，或在 UEFI 上从首次运行向导复制：eMMC、NVMe、SATA、USB 或 UFS 目标，SPI 引导，与 Windows 的 UEFI 双启动，btrfs 或 f2fs 根以及 LUKS 加密。"
---

> 译自 [docs/getting-started/install-to-internal-storage.md](../../docs/getting-started/install-to-internal-storage.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 安装到内置存储

`armbian-install` 把当前运行的系统复制到另一块磁盘。它也可以只烧写引导加载器。在你启动所用的 SD 卡或 USB 闪存盘上运行：

    sudo armbian-install

安装器只显示板子支持的选项。

在 UEFI 系统上，[首次运行向导](first-boot-and-login.md)也可以在设置结束时把系统复制到内置驱动器。见[从首次运行向导复制](#从首次运行向导复制)。

!!! warning "备份你的数据"

    安装器会擦除目标磁盘。唯一的例外是 Windows 双启动模式。
    `split-emmc` 模式还会擦除内置 eMMC。两个设备都要备份。

## 步骤

1. **选择操作。** 只有当板子支持多种操作时，安装器才会询问。

    ![选择操作](../../docs/images/armbian-install-action.png)

2. **选择目标磁盘。** 列表显示 SD、eMMC、NVMe、SATA、USB 和 UFS 磁盘。正在使用中的磁盘不会显示。

    ![选择目标磁盘](../../docs/images/armbian-install-disk.png)

3. **选择启动模式。** 见[启动模式](#启动模式)。

    ![选择启动模式](../../docs/images/armbian-install-mode.png)

4. **选择根文件系统。** 见[文件系统](#文件系统)。

    ![选择根文件系统](../../docs/images/armbian-install-fs.png)

5. **选择加密。** 你可以加密根文件系统。见[加密 root](#加密-root-luks)。

    ![加密根文件系统](../../docs/images/armbian-install-encrypt.png)

6. **确认。** 安装器对磁盘分区、复制系统并写入引导加载器。

    ![确认安装](../../docs/images/armbian-install-confirm.png)

重启。移除启动介质，`sd` 和 `standalone` 模式除外。

## 从首次运行向导复制

在 UEFI 系统上，首次运行向导会提议把系统复制到内置驱动器。该提议在设置完成后显示。其他系统还没有这个选项。当系统拥有足够大的内置驱动器（NVMe、SATA、eMMC 或 UFS）时，向导会显示这个提议。USB 驱动器不会显示。镜像只在设置结束后才扩展其根文件系统，所以复制保持较小。

1. **选择系统运行位置。** 继续从启动介质运行，或把系统复制到内置驱动器。选择继续用启动介质时，其根文件系统会扩展到介质的完整容量。

    ![图形向导：安装到内置驱动器](../../docs/images/firstrun-gui-install.png)

2. **确认。** 复制会擦除驱动器上的所有分区和所有数据。复制的就是当前这套系统：相同的分区、文件系统和加密。如果需要其他分区、其他文件系统或加密，请继续从启动介质运行并使用 `armbian-install`。

    ![图形向导：擦除驱动器](../../docs/images/firstrun-gui-erase.png)

3. **等待。** 向导先检查驱动器并保存已打开的文件，然后进度条显示复制过程。不要断电。

    ![图形向导：复制中](../../docs/images/firstrun-gui-copying.png)

4. **关机。** 按 **Power off** 或 **Enter**。移除启动介质，然后重新启动计算机。计算机会从内置驱动器启动，根文件系统扩展到驱动器的完整容量。

    ![图形向导：复制完成](../../docs/images/firstrun-gui-copied.png)

下次启动前移除启动介质：复制出来的系统和启动介质有相同的分区与文件系统 ID。

文本向导的步骤相同。确认时输入 `yes`：

![文本向导：安装到内置驱动器](../../docs/images/firstrun-text-install.png)

![文本向导：擦除驱动器](../../docs/images/firstrun-text-erase.png)

![文本向导：复制完成](../../docs/images/firstrun-text-copied.png)

在 live ISO 上，向导会改为安装系统：它创建带有 `ext4` 根文件系统的新分区。另一个选项 **Try without installing** 只把系统留在内存中：所有更改在断电时丢失。

从命令行做同样的复制：

    sudo armbian-install clone --target /dev/nvme0n1 --yes

## 启动模式

安装器只在硬件和引导加载器支持时才提供相应模式。

| 模式 | 目标磁盘 | 结果 |
|---|---|---|
| `emmc` | eMMC 或 SD | 引导加载器与系统都在该设备上。 |
| `sd` | 任意 | 引导加载器留在当前介质上。系统装入目标磁盘。当前介质要留在板子里。 |
| `split-emmc` | NVMe、SATA、USB | 擦除内置 eMMC 和目标磁盘。引导加载器与 `/boot` 在 eMMC 上。系统在目标磁盘上。eMMC 的其余部分挂载到 `/emmc_storage`。 |
| `mtd` | NVMe、SATA、USB、UFS | 安装器把引导加载器写入 SPI 闪存。完整系统装入目标磁盘。 |
| `spi` | NVMe、SATA、USB | 引导加载器已在板载 SPI 闪存中，例如 SpacemiT K3。完整系统装入目标磁盘。安装器不改动 SPI 闪存。 |
| `standalone` | NVMe、SATA、USB | 当前引导加载器能从目标磁盘加载 `/boot`。完整系统装入目标磁盘。安装器不改动当前介质。 |
| `ufs` | UFS | 引导加载器在 UFS 启动 LU 上。系统在 UFS 磁盘上。 |
| `native` | 任意 | 面向没有 U-Boot 的板子的自包含安装，例如 Raspberry Pi。 |
| `uefi` | 任意 | 带 GRUB 的 UEFI 安装。 |
| `bios` | 任意 | 带 GRUB 的传统 BIOS 安装。 |
| `uefi-dualboot` | 带 Windows 的磁盘 | 安装到 Windows 10 或 11 旁边。见[与 Windows 双启动](#与-windows-双启动)。 |

对于带 SPI 闪存和 NVMe 磁盘的板子，推荐 `mtd` 或 `spi` 模式。这样板子就不再需要 SD 卡。

## 文件系统

* `ext4`：默认。拿不准就选它。
* `btrfs`：写时复制、压缩与快照。安装器创建根子卷 `@` 并安装 `armbian-snapshots`。
* `f2fs`：面向闪存存储的文件系统。

安装器只在当前内核支持时才显示 `btrfs` 和 `f2fs`。U-Boot 无法读取 `btrfs`、`f2fs` 或加密的根。对于这些根，安装器会添加一个小的 `ext4` `/boot` 分区。

## 加密 root（LUKS）

安装器可以用 LUKS 加密根文件系统。`/boot` 保留在其独立的未加密分区上。`sd` 模式不支持加密。

选择 root 在启动时的解锁方式：

* **passphrase**：在控制台上输入口令。
* **ssh**：在控制台或经 SSH 输入口令。initramfs 默认在 2022 端口运行 dropbear。先把你的公钥放进 `/root/.ssh/authorized_keys`。
* **auto**：用 `/boot` 里的一个密钥文件解锁 root。如果有人偷走磁盘，这个选项起不到保护作用。

![选择解锁方式](../../docs/images/armbian-install-unlock.png)

## 与 Windows 双启动

在 UEFI 系统上，当磁盘上有 Windows 时，安装器会提供 `uefi-dualboot`。Windows 保留在磁盘上，GRUB 让你启动时选择系统。

* 安装器优先使用空闲空间。然后再收缩 Windows 分区。
* 安装器也可以替换更早的 Linux 安装的分区。
* BitLocker 卷无法收缩。在 Windows 中运行 `manage-bde -off C:` 并等待解密完成。
* 在 Windows 中禁用快速启动和休眠。

![与 Windows 双启动](../../docs/images/armbian-install-dualboot-mode.png)

## 仅引导加载器

用这个选项可以在不改动系统的情况下安装或更新 U-Boot。在第一个菜单中选择 **Flash / update the bootloader only**，或使用命令行：

![仅烧写引导加载器](../../docs/images/armbian-install-bootloader.png)

    sudo armbian-install bootloader --target mtd --yes            # SPI flash
    sudo armbian-install bootloader --target ufs --yes            # UFS boot LU
    sudo armbian-install bootloader --target /dev/mmcblk1 --yes   # SD or eMMC

## 非交互安装

为脚本或经 SSH 的安装使用命令行选项。安装器只在带 `--yes` 时才改动磁盘。

    sudo armbian-install --target /dev/nvme0n1 --boot spi --fs ext4 --yes

加密的 NVMe 安装。安装器会询问口令：

    sudo armbian-install --target /dev/nvme0n1 --boot spi --fs ext4 --encrypt --yes

双启动，给 Armbian 分 32 GiB：

    sudo armbian-install --target /dev/nvme0n1 --boot uefi-dualboot --fs ext4 --size 32 --yes

运行 `armbian-install --help` 查看所有选项。安装器把日志写到 `/var/log/armbian-install.log`。

---

**上一篇：**[登录后的第一步](first-steps.md)

**下一篇：**[让 Armbian 保持最新](updating.md)

返回[入门指南](index.md)总览。