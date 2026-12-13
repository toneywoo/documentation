---
title: 把镜像写入介质
seo_title: "把 Armbian 烧写到 SD 卡或 USB"
description: "用 Armbian Imager 把 Armbian 镜像写入 SD 卡，或通过 USB 直接烧写到板子的内置 eMMC、UFS 或 SPI 存储。"
---

> 译自 [docs/getting-started/writing-the-image.md](../../docs/getting-started/writing-the-image.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 把镜像写入介质

把镜像部署到板子有多种方式。最简单也最常用的是把 Armbian 镜像写入 SD 卡。

## 烧写到 SD 卡

使用 **[Armbian Imager](https://imager.armbian.com/)** 烧写镜像。

Armbian Imager 可以：

- 下载官方 Armbian 镜像
- 烧写**已下载的 `.img`、`.img.xz` 或自定义镜像**
- 自动校验写入的数据
- 保护系统磁盘不被意外覆盖

步骤：

1. 安装并打开 **Armbian Imager**
2. 选择你的板子，或选择一个本地/自定义镜像
3. 选择你的 SD 卡或 USB 驱动器
4. 烧写，等待校验完成

!!! warning "其他工具"

    我们知道这一步有很多程序可用。但没有妥善校验和安全目标选择的工具，可能会掩盖诸如坏卡、读卡器故障、写入不完整，或误选错误驱动器之类的问题。这些问题已经导致了太多本可避免的错误报告。

    因此，**Armbian Imager 是推荐工具**。

    由于有报告称解压问题会导致镜像损坏，[balenaEtcher](https://www.balena.io/etcher/) 不推荐使用。

## 烧写到内置存储

烧写到内置存储让你能把 Armbian 镜像直接写入设备的内置存储。这个过程会完全替换现有系统，并抹掉目标驱动器上的所有现有数据。请谨慎使用：一旦开始，操作无法撤销。

### Rockchip

当 Rockchip 设备进入 **Maskrom 模式**时，你可以用 `rkdeveloptool` 通过 USB 直接把镜像烧写到它的内置存储（**eMMC**、**UFS** 或 **SPI**）。

=== "Debian"

    安装 `rkdeveloptool` 所需依赖

    ``` bash
    sudo apt-get update
    sudo apt-get install -y build-essential git wget
    sudo apt-get install -y libudev-dev libusb-1.0-0-dev dh-autoreconf pkg-config libusb-1.0
    ```

    下载并编译 `rkdeveloptool`

    ``` bash
    git clone https://github.com/rockchip-linux/rkdeveloptool
    cd rkdeveloptool
    autoreconf -i
    ./configure
    make -j $(nproc)
    ```

    可选：把 `rkdeveloptool` 安装到系统范围：

    ``` bash
    sudo cp rkdeveloptool /usr/local/sbin/
    ```

=== "MacOS"

    先确认你已安装 [brew](https://brew.sh)。然后运行以下命令安装 rkdeveloptool：

    安装依赖

    ``` bash
    brew install automake autoconf libusb pkg-config git wget
    ```

    下载并编译 `rkdeveloptool`

    ``` bash
    git clone https://github.com/rockchip-linux/rkdeveloptool
    cd rkdeveloptool
    autoreconf -i
    ./configure
    make -j $(nproc)
    ```

    可选：把 `rkdeveloptool` 安装到系统范围：

    ``` bash
    cp rkdeveloptool /opt/homebrew/bin/
    ```

1. 连接板子并让它进入 Maskrom 模式启动。通常有一个按键需要在启动时按住 5 秒，否则请查看厂商网站。
2. 运行 `rkdeveloptool ld` 列出所有已连接设备
3. 解压你的镜像 `unxz Armbian-YourBoard.img.xz`
4. 用 `rkdeveloptool db RK3XXX_loader.bin` 烧写 RK3XXX_loader.bin（查看你的 SoC），db 即 download boot
5. 用 `rkdeveloptool ef` 擦除当前存储介质（通常是 eMMC），ef 即 erase flash
6. 现在可以用 `sudo rkdeveloptool wl 0 Armbian-YourBoard.img` 烧写解压出的镜像（确保文件以 **.img** 结尾）
7. 用 `sudo rkdeveloptool rd` 重启板子，rd 即 (power) reset device

### Qualcomm

Qualcomm 板子通过 **EDL**（Emergency Download Mode，紧急下载模式）使用 **[Armbian Imager](https://imager.armbian.com/)** 烧写，不需要额外工具。Imager 直接写入板子内置的 **eMMC** 或 **UFS**，取决于具体板子。

哪些板子能用这种方式烧写、各自用什么存储、每块板子如何进入 EDL，这些信息都来自 Armbian 板卡注册表，因此无需更新 Imager 列表就会增长。目前已覆盖的板子包括 **Arduino UNO Q**（QR2210，eMMC）以及 **Radxa Dragon** 系列——**Q6A**（QCS6490，UFS）和 **Q8B**（SC8280XP，UFS）。

步骤：

1. 让板子进入 **EDL 模式**。Imager 会告诉你板子用的是哪种方式——要么把跳线帽接到 **JCTL** 引脚上，要么在上电时按住 **EDL** 按键。
2. 用 USB 线把板子连接到电脑。
3. 打开 **Armbian Imager**，选择你的板子和镜像。
4. 烧写。Imager 先上传固件加载器，然后写入各个分区。

!!! warning "UFS 镜像需要单独下载"

    烧写到 UFS 的板子需要为 UFS 构建的镜像——文件名带有 `-ufs` 标记。普通的 SD 卡镜像无法从 UFS 启动。

!!! question "Linux：`USB access denied`"

    EDL 设备显示为 USB ID `05c6:9008`，而内核内置的 `qcserial` 驱动也会认领同一个 ID。把你的用户授权访问该设备，并阻止 `qcserial` 占用它：

    ``` bash
    echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="05c6", ATTR{idProduct}=="9008", MODE="0660", GROUP="plugdev", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/51-qdl.rules
    echo 'blacklist qcserial' | sudo tee /etc/modprobe.d/blacklist-qcserial.conf
    sudo udevadm control --reload-rules
    ```

    `uaccess` 在你直接登录机器时够用；如果走 SSH，用 `sudo usermod -aG plugdev $USER` 把自己加入 `plugdev` 组，然后重新登录。

    黑名单只能阻止 `qcserial` 今后加载——它不会释放已经被占用的板子。如果模块已加载，拔掉板子，卸载模块，再重新插上板子：

    ``` bash
    sudo modprobe -r qcserial
    ```

    如果卸不掉就重启。注意黑名单是永久生效的，它也会阻止 `qcserial` 驱动其他 Qualcomm 串口设备，比如 USB 调制解调器；删除 `/etc/modprobe.d/blacklist-qcserial.conf` 即可撤销。

!!! tip "`No EDL device found`"

    板子没有进入 EDL 模式，或者 USB 线只供电不传数据。按步骤 1 的方法重新进入 EDL 模式，换一根 USB 线或换一个接口，然后重新连接。

### SpacemiT

SpacemiT 板子（如 **Firefly AIBOX-K3**）的引导加载器存放在 SPI NOR 闪存中。它们的厂商 U-Boot 可能不枚举可移动介质，因此镜像是用 SpacemiT 的烧写套件 **TitanTools / TitanFlasher** 通过 USB 直接写入板子的 **UFS** 存储。该套件可运行在 Windows 上，在 Linux 上以 AppImage 形式运行。

1. 下载 Armbian 镜像，如果是压缩格式则先解压，例如用 `unxz`。

2. 把镜像切分成它的两个分区。在 AIBOX-K3 上，布局由厂商固件固定：`bootfs` 从 12 MiB 开始、大小 256 MiB，`rootfs` 从 268 MiB 开始、占满镜像剩余部分。

    从镜像读取扇区大小与扇区数。AIBOX-K3 镜像使用 4 KiB 扇区，所以要给 `fdisk` 传扇区大小；否则它只会报告保护性 MBR：

    ``` bash
    fdisk --sector-size 4096 -l Armbian-...-aibox-k3-....img
    ```

    精确复制对应分区。镜像末尾带有分区表的备份副本，所以不带 `count` 的复制会把那份备份也写进 `rootfs.ext4`：

    ``` bash
    dd if=Armbian-...-aibox-k3-....img of=bootfs.img  bs=4096 skip=<start> count=<sectors>
    dd if=Armbian-...-aibox-k3-....img of=rootfs.ext4 bs=4096 skip=<start> count=<sectors>
    ```

3. 下载板卡厂商提供的固件包并解压。里面包含分区布局和引导加载器镜像。

4. 用电脑连接板子的 **Type-C USB 3.0** 接口。不要接 USB 串口。然后按住 **Boot** 按键，接上 12 V 电源，2~3 秒后松开按键。

    不按这个顺序来，TitanFlasher 可能检测不到板子。

5. 打开 TitanFlasher，进入 **Dev Tools** 和 **USB Download**。点击 **Scan Devices** 并选择板子，它会被识别为 DFU 设备。用 **Local Dir** 选择解压后的厂商目录，或用 **Local File** 选择压缩包。如果没有出现分区列表，启用 **Configure Partition File** 并选择 `partition_universal.json`（UFS 布局）。

    ![TitanFlasher USB Download](../../docs/images/titanflasher-usb-download.png)

6. TitanFlasher 会列出布局中的每个分区。在 `bootfs` 和 `rootfs` 旁按 **Replace**，选择步骤 2 得到的文件。其他分区保持原样。

7. 按 **Start Flashing**，等到工具报告烧写完成。如果启用了 **Reboot After Flashing**，板子会自动重启；否则等工具完成后重新上电。

    烧写过程中不要拔线或断电。写入被中断会让 UFS 无法启动。

!!! note "更换引导加载器"

    只有 `bootfs` 和 `rootfs` 属于 Armbian。仅当你还想把厂商引导加载器恢复到 SPI NOR 时，才选中其余分区。这种情况下启用 **Configure Partition File**，并同时选择 `partition_4M.json`（NOR）与 `partition_universal.json`（UFS）。

![选择分区文件](../../docs/images/titanflasher-partition-file.png)

!!! note "扇区大小"

    这些板子的 Armbian 镜像使用 4 KiB 扇区，因为 UFS 报告的是 4096 字节逻辑扇区。512 字节扇区的镜像在这种存储上无法挂载其启动分区。

!!! tip "厂商手册"

    接口的完整说明见 [SpacemiT 烧写工具手册](https://www.spacemit.com/community/document/info?lang=en&nodepath=tools%2Fuser_guide%2Fflasher_user_guide.md)与 [Firefly AIBOX-K3 固件升级指南](https://community.t-firefly.com/en/docs/products/computers/AIBOX-K3/upgrade-firmware)。

---

**上一篇：**[选择 Armbian 镜像](choosing-an-image.md)

**下一篇：**[首次启动与登录](first-boot-and-login.md)

返回[入门指南](index.md)总览。