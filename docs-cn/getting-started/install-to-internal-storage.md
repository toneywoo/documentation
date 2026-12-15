---
title: 安装到内置存储
seo_title: "把 Armbian 安装到 eMMC、SSD、NVMe 或 UFS"
description: "用 armbian-install 把 Armbian 从 SD 卡搬走，或在 UEFI 上从首次运行向导复制：eMMC、NVMe、SATA、USB 或 UFS 目标，SPI 引导，与 Windows 的 UEFI 双启动，btrfs 或 f2fs 根，以及口令或 FIDO2 安全密钥的 LUKS 加密（也可自首次运行向导）。"
---

> 译自 [docs/getting-started/install-to-internal-storage.md](../../docs/getting-started/install-to-internal-storage.md)｜基线 commit `67bfae71`（2026-12-16 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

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

5. **选择加密。** 你可以加密根文件系统。见[加密 root](#加密-rootluks)。

    ![加密根文件系统](../../docs/images/armbian-install-encrypt.png)

6. **确认。** 安装器对磁盘分区、复制系统并写入引导加载器。

    ![确认安装](../../docs/images/armbian-install-confirm.png)

重启。移除启动介质，`sd` 和 `standalone` 模式除外。

## 从首次运行向导复制

在 UEFI 系统上，首次运行向导会提议把系统复制到另一个驱动器。该提议在设置完成后显示。其他系统还没有这个选项。驱动器足够大、且计算机能从它启动时，向导就会显示它：NVMe、SATA、eMMC、UFS，也有 USB。镜像只在设置结束后才扩展其根文件系统，所以复制保持较小。

1. **选择系统运行位置。** 继续从启动介质运行，或把系统复制到另一个驱动器。选择继续用启动介质时，其根文件系统会扩展到介质的完整容量。

    ![图形向导：安装到内置驱动器](../../docs/images/firstrun-gui-install.png)

    带 Windows 的驱动器还会显示 **Install next to Windows**。见[在 Windows 旁边安装](#在-windows-旁边安装自首次运行向导)。

2. **确认。** 此步骤用于把系统复制到整个驱动器。复制会擦除驱动器上的所有分区和所有数据。选择 **Erase all data**。复制的就是当前这套系统：相同的分区、文件系统和加密。要使用自己的分区，请继续从启动介质运行并使用 `armbian-install`。

    ![图形向导：擦除驱动器](../../docs/images/firstrun-gui-erase.png)

    **Advanced**（仅图形向导）做的是一次全新安装而不是复制：

    * **File system**：`ext4`、`btrfs` 或 `f2fs`，以正在运行的内核支持为准。
    * **Encryption**：加密的根文件系统。该行会打开自己的页面。见[加密自首次运行向导](#加密自首次运行向导)。

    ![图形向导：带加密的高级安装](../../docs/images/firstrun-gui-advanced.png)

3. **等待。** 向导先检查驱动器并保存已打开的文件，然后进度条显示复制过程。不要断电。

    ![图形向导：复制中](../../docs/images/firstrun-gui-copying.png)

4. **关机。** 按 **Power off** 或 **Enter**。移除启动介质，然后重新启动计算机。计算机会从内置驱动器启动，根文件系统扩展到驱动器的完整容量。

    ![图形向导：复制完成](../../docs/images/firstrun-gui-copied.png)

复制之后，在下次启动前移除启动介质：复制出来的系统和启动介质有相同的分区与文件系统 ID。

文本向导的步骤相同，没有 Advanced。在 live ISO 上，文本向导在确认后提供加密。确认时输入 `yes`：

![文本向导：安装到内置驱动器](../../docs/images/firstrun-text-install.png)

![文本向导：擦除驱动器](../../docs/images/firstrun-text-erase.png)

![文本向导：复制完成](../../docs/images/firstrun-text-copied.png)

在 live ISO 上，向导会改为安装系统：它创建带有 `armbian-install` 默认文件系统的新分区。**Advanced** 里也有文件系统、加密，以及已安装系统的[桌面与内核](first-boot-and-login.md#桌面与内核)。另一个选项 **Try without installing** 只把系统留在内存中：所有更改在断电时丢失。

从命令行做同样的复制：

    sudo armbian-install clone --target /dev/nvme0n1 --yes

### 加密自首次运行向导

选择 **Encrypt Armbian**。然后选择 Armbian 每次启动时如何解锁：

* **Passphrase**：输入两遍。计算机每次启动时都会询问它。
* **No passphrase**：每次启动时用一个密钥文件解锁 root。如果有人偷走驱动器，这起不到保护作用。
* **Unlock with a FIDO security key ([YubiKey](https://link.amazon/B06zAnnZm))**：每次启动时触碰密钥。该选项只在插着 FIDO2 密钥时显示。此时口令输入框会隐藏。
* **Also log in with a touch**：有安全密钥时默认开启。该密钥还用于登录、解锁锁屏与确认 `sudo`。见[安全密钥](first-boot-and-login.md#安全密钥)。

![图形向导：用安全密钥加密](../../docs/images/firstrun-gui-encryption.png)

用安全密钥时，安装过程会要求触碰密钥。每个提示都会说明是哪一次触碰、为什么：

1. 密钥登记登录。这次触碰只用于 **Also log in with a touch**。
2. 密钥生成磁盘密钥。
3. 密钥确认磁盘密钥。

密钥闪烁时触碰它。

![图形向导：触碰安全密钥](../../docs/images/firstrun-gui-touch.png)

最后，向导显示一个**恢复密钥**：8 组 5 位数字。没有安全密钥时，恢复密钥就能解锁 Armbian。把它写下来。向导只显示它一次。选择 **I wrote down the recovery key** 之后 **Power off** 才可用。

![图形向导：恢复密钥](../../docs/images/firstrun-gui-recovery.png)

你也可以把恢复密钥放在 FAT 或 exFAT 的 U 盘上。插上 U 盘，然后选择 **Write the recovery key to the USB stick**。U 盘会得到文件 `armbian-recovery-<id>.key`。插着这个 U 盘时，Armbian 不需要安全密钥就能启动。恢复密钥也要写下来：新的 U 盘需要它。把 U 盘保存在安全的地方、远离设备：它能解锁磁盘。

![图形向导：U 盘上的恢复密钥](../../docs/images/firstrun-gui-recovery-usb.png)

在文本向导中，**Left** 与 **Right** 选择加密方式：不加密、口令或 FIDO 安全密钥。下一步询问是否用触碰登录。

![文本向导：加密](../../docs/images/firstrun-text-encryption.png)

![文本向导：用触碰登录](../../docs/images/firstrun-text-login-touch.png)

![文本向导：触碰安全密钥](../../docs/images/firstrun-text-touch.png)

在最后一页，按 **w** 把恢复密钥写入 U 盘。写下恢复密钥之后按 **p** 关机。**Enter** 不会关机：[YubiKey](https://link.amazon/B06zAnnZm) 的一次触碰就能敲出 **Enter**。

![文本向导：恢复密钥](../../docs/images/firstrun-text-recovery.png)

### 在 Windows 旁边安装（自首次运行向导）

**Install next to Windows** 保留 Windows 及其文件。Armbian 得到自己的分区。Windows 不被擦除。

1. **选择 Armbian 的大小。** 安装先用空闲空间。只有空闲空间不够时 Windows 才会缩小。然后选择 **Make Windows smaller** 确认。先备份 Windows：这一步断电可能损坏 Windows。如果 Windows 无法缩小，向导会说明原因，例如 BitLocker 或快速启动。
2. **等待，然后关机。** 下次启动时，在启动菜单中选择 Armbian 或 Windows。

如果驱动器上有更早的 Linux 安装，第一页还提供 **Replace the Linux on** 该驱动器。Armbian 随后占据它的分区。Windows 不变。

这里也有 **Advanced**。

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
* **key**：触碰 FIDO2 安全密钥（例如 [YubiKey](https://link.amazon/B06zAnnZm)）解锁 root。没有安全密钥时，恢复密钥也能解锁 root。安装器只在系统支持时才显示这个选项。选择它之前先插上密钥。
* **auto**：用 `/boot` 里的一个密钥文件解锁 root。如果有人偷走磁盘，这个选项起不到保护作用。

![选择解锁方式](../../docs/images/armbian-install-unlock.png)

用 **key** 时，安装过程会要求触碰密钥两次：

![触碰安全密钥](../../docs/images/armbian-install-touch.png)

最后，安装器显示恢复密钥：8 组 5 位数字。把它写下来。

![恢复密钥](../../docs/images/armbian-install-recovery.png)

然后安装器提议把恢复密钥文件写入 FAT 或 exFAT 的 U 盘。启动时，这个 U 盘不需要安全密钥就能解锁 root。保管好 U 盘。选择 **Cancel** 跳过。

![把恢复密钥文件写入 U 盘](../../docs/images/armbian-install-recovery-usb.png)

在命令行上，插上密钥并加 `--security-key`。安装过程会要求触碰两次。然后它打印一个恢复密钥：没有安全密钥时，恢复密钥就能解锁 root。用 `--autounlock` 时，只有安全密钥与恢复密钥能解锁 root。用口令时，口令也仍然有效。

    sudo armbian-install --target /dev/nvme0n1 --boot uefi --fs ext4 --encrypt --autounlock --security-key --yes

`--recovery-key-file FILE` 把恢复密钥写到 `FILE` 而不是屏幕。

要之后给加密系统添加安全密钥，运行 `sudo armbian-security-key enroll-disk`。它也会打印一个恢复密钥。加密镜像与镜像的所有副本共享它的 LUKS 卷密钥。这样安全密钥就起不到额外的保护作用：先用 `armbian-config` 里的 **LUKS re-key** 更新卷密钥。自向导或自 `armbian-install` 的安装会生成新的卷密钥。

### 丢失的安全密钥、恢复密钥或恢复 U 盘

丢失的密钥或 U 盘仍能解锁磁盘。要吊销它。下面的命令中，`/dev/sdX2` 是 root 的 LUKS 分区。

* **恢复 U 盘**：写一个新的 U 盘。新 U 盘会吊销旧的。命令会询问恢复密钥。

        sudo armbian-install --api recovery-usb --luks /dev/sdX2 --usb /dev/sdY1

* **恢复密钥**：触碰安全密钥。命令打印一个新的恢复密钥，并移除旧密钥的槽位。

        sudo systemd-cryptenroll --unlock-fido2-device=auto --recovery-key --wipe-slot=recovery /dev/sdX2

    在关闭输出之前写下新的恢复密钥。它含字母，不是数字。安装器与 `armbian-security-key enroll-disk` 会标记数字恢复密钥的槽位，所以命令也会把它移除。

    检查结果。列表显示一个 `recovery` 槽，即新的那个：

        sudo systemd-cryptenroll /dev/sdX2

    如果你留有旧恢复密钥的副本，也检查它是否失败：

        sudo cryptsetup open --test-passphrase /dev/sdX2

* **安全密钥**：

    1. 先检查恢复密钥。在提示处输入它。没有消息就说明它能用。

            sudo cryptsetup open --test-passphrase /dev/sdX2

    2. 移除磁盘上的安全密钥。命令会移除全部安全密钥，且不询问密钥。

            sudo systemd-cryptenroll --wipe-slot=fido2 /dev/sdX2

    3. 插上新密钥并登记它。命令会询问恢复密钥。它生成一个新的恢复密钥并吊销旧的。在关闭输出之前写下新的恢复密钥。

            sudo armbian-security-key enroll-disk

        检查第 1 步的旧恢复密钥确实失败。在提示处输入它。报错就说明它不再能解锁磁盘。

            sudo cryptsetup open --test-passphrase -v /dev/sdX2

        如果它仍能解锁，输出会点名它的槽位，例如 `Key slot 1 unlocked`。只移除这个槽位。这里不要用 `--wipe-slot=recovery`：那也会移除新的恢复密钥。

            sudo systemd-cryptenroll --wipe-slot=1 /dev/sdX2

    4. 移除每个用户的触碰登录。然后登记新密钥。

            sudo armbian-security-key remove-login jane
            sudo armbian-security-key enroll-login jane

    5. 从 `~/.ssh/authorized_keys` 与 GitHub 移除丢失密钥的 SSH 密钥。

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