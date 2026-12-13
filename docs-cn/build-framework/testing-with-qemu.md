---
seo_title: "用 QEMU 测试 Armbian 镜像"
description: "不用真实硬件在 QEMU 中运行 Armbian 镜像：快速测试现成的 UEFI 云镜像、你自己构建的镜像所用的 QEMU 板卡目标，以及如何通过 SSH 登录。"
---

> 译自 [docs/build-framework/testing-with-qemu.md](../../docs/build-framework/testing-with-qemu.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 用 QEMU 测试

你可以不用板子就试用 Armbian 镜像。QEMU 在你自己的计算机上以虚拟机方式
运行镜像，这是在把镜像刷到真实硬件之前，快速检查镜像能否启动、有无网络、
能否接受 SSH 的捷径。

本页涵盖最常见的两种情况：

- 下载页上现成的 `uefi-x86` 云镜像，用 UEFI 固件运行；
- 你自己为某个 QEMU 板卡目标构建的镜像，用 U-Boot 固件运行。

!!! note

    QEMU 测试只能证明镜像本身可用。它不测试真实板子硬件、板子特定驱动，
    也不测试板子从其自身存储启动的过程。在认定一个镜像没问题之前，务必
    在真实板子上测试。

## 你需要什么

- 一台 Linux 宿主机。下面的命令使用 Debian 或 Ubuntu。
- QEMU，以及 UEFI 测试所需的 OVMF 固件包。
- 一个 Armbian 镜像：要么是下载的 `uefi-x86` 云镜像，要么是为你构建的
  某个 QEMU 板卡目标构建的镜像。

## 快速测试：现成的 UEFI 云镜像

### 1. 安装 QEMU 与 OVMF

```bash
sudo apt install ovmf qemu-system-x86
```

### 2. 下载镜像

从 [UEFI x86 下载页](https://www.armbian.com/uefi-x86/)获取当前的
`uefi-x86` 云镜像。选以 `qcow2` 结尾的 `cloud` 文件。文件名长这样，
其中版本号、发布版本和内核会随时间变化：

```text
Armbian_<version>_Uefi-x86_<release>_cloud_<kernel>_minimal.img.qcow2
```

下面的命令里请使用你实际下载的文件名。不要照抄旧示例里的文件名：
每个发布版本都会让名字过时。

### 3. 运行它

```bash
qemu-system-x86_64 \
  -bios /usr/share/ovmf/OVMF.fd \
  -m 2048 \
  -display gtk,gl=on \
  -device virtio-net,netdev=net0 \
  -netdev user,id=net0,hostfwd=tcp:127.0.0.1:5800-:22 \
  -drive if=none,id=root,file=./Armbian_<version>_Uefi-x86_<release>_cloud_<kernel>_minimal.img.qcow2,format=qcow2 \
  -device virtio-blk,drive=root
```

一个 QEMU 窗口会打开，镜像像真实硬件上一样启动。用完之后，登录并运行
`poweroff`，或者直接关闭窗口。

### 每个开关的作用

- `-bios /usr/share/ovmf/OVMF.fd` 用 OVMF 包里的 UEFI 固件启动机器。
  云镜像需要 UEFI，而不是老的 BIOS 引导。
- `-m 2048` 给虚拟机 2048 MB 内存。
- `-display gtk,gl=on` 在 GTK 窗口中显示客户机屏幕，并开启 OpenGL。
- `-device virtio-net,netdev=net0` 插上一块快速的 virtio 网卡，连接到一个
  名为 `net0` 的网络。
- `-netdev user,id=net0,hostfwd=tcp:127.0.0.1:5800-:22` 给该网络提供
  用户态 networking，并把宿主机的 5800 端口转发到客户机内的 22 端口
  （SSH）。端口前的 `127.0.0.1` 把该转发绑定到你自己的计算机，因此其他
  机器无法通过 SSH 访问客户机。你就是通过这种方式用 SSH 到达客户机的。
- `-drive if=none,id=root,file=...,format=qcow2` 把你的镜像文件挂载为
  名为 `root` 的驱动器，并告诉 QEMU 它是 qcow2 格式。
- `-device virtio-blk,drive=root` 把该驱动器作为快速 virtio 块设备插入
  机器，客户机即可从它启动。

### 登录

在图形窗口中登录，或从宿主机通过 SSH 登录：

```bash
ssh -p 5800 root@127.0.0.1
```

密码是 `1234`。首次启动会要求你设置新的 root 密码并创建你自己的用户
账户，与真实硬件上一样。见[首次启动与登录](../getting-started/first-boot-and-login.md)。

图形窗口里出现登录提示符只能证明镜像能启动。只有当你用上面的命令通过
SSH 登录成功之后，快速测试才算通过：一次成功的 SSH 登录证明镜像能启动、
有网络、能接受 SSH。

## 测试你自己构建的镜像：QEMU 板卡目标

构建框架自带三个专为此打造的板卡目标。它们都不发布在下载页上，所以
自己构建一个：

- `qemu-uefi-x86` 用 UEFI 启动，像上面的云镜像一样。用上一节的 OVMF
  命令运行它。
- `qemu-uboot-x86` 通过 x86 上的 U-Boot 启动。构建还会在镜像旁写出一个
  `u-boot.rom` 文件，QEMU 用 `-bios` 把它当作固件。
- `qemu-uboot-arm64` 通过 ARM `virt` 机器上的 U-Boot 启动。构建同样在
  镜像旁写出一个 `u-boot.bin` 文件，用途相同。

像构建其他板子一样构建其中一个，例如：

```bash
./compile.sh build BOARD=qemu-uboot-x86 BRANCH=current RELEASE=trixie ENABLE_EXTENSIONS=image-output-qcow2
```

三个目标都要加上 `ENABLE_EXTENSIONS=image-output-qcow2`。没有它，构建
只写出一个原始 `.img` 文件，下面 QEMU 命令所期望的 `.img.qcow2` 文件
并不存在。

完整的构建设置见[入门](getting-started.md)。

### x86 上的 U-Boot

在带 KVM 加速的 Linux 上：

```bash
qemu-system-x86_64 -accel kvm -machine q35,vmport=off -smp 8 -nographic \
  -bios <version>.u-boot.rom -m 2048 \
  -nic user,model=virtio-net-pci \
  -device virtio-blk-pci,drive=drive0,bootindex=0 \
  -drive if=none,media=disk,id=drive0,file=<version>.img.qcow2,discard=unmap,detect-zeroes=unmap
```

把 `<version>` 换成你构建的镜像的版本。`-nographic` 表示没有窗口：
串口控制台在你的终端里运行。`-accel kvm` 需要 Linux x86 宿主机上有 KVM。

在 macOS 上，去掉 `-accel kvm`。macOS 的加速器会让 U-Boot 卡死，所以
改用纯模拟，虽然慢但能用：

```bash
qemu-system-x86_64 -machine q35,vmport=off -smp 8 -nographic \
  -bios <version>.u-boot.rom -m 2048 \
  -nic user,model=virtio-net-pci \
  -device virtio-blk-pci,drive=drive0,bootindex=0 \
  -drive if=none,media=disk,id=drive0,file=<version>.img.qcow2,discard=unmap,detect-zeroes=unmap
```

### ARM64 上的 U-Boot

使用 virtio 网络与存储：

```bash
qemu-system-aarch64 -m 2048 -machine virt -nographic -cpu cortex-a72 \
  -bios <version>.u-boot.bin \
  -nic user,model=virtio-net-pci \
  -drive if=none,media=disk,id=drive0,file=<version>.img.qcow2,discard=unmap,detect-zeroes=unmap \
  -device virtio-blk-pci,drive=drive0,bootindex=0
```

在受支持的 ARM64 宿主机上，可以试着给同样的命令加上 `-accel kvm` 以获得
更快的模拟。用 NVMe 磁盘代替 virtio 存储时：

```bash
qemu-system-aarch64 -m 2048 -machine virt -nographic -cpu cortex-a57 \
  -bios <version>.u-boot.bin \
  -drive if=none,file=<version>.img.qcow2,id=armbian \
  -device nvme,drive=armbian,serial=serialnumber
```

在终端的串口控制台登录：首次启动用 `root`、密码 `1234`，然后按要求
设置新密码。这些命令不把宿主机端口转发给客户机，所以从宿主机 SSH
在这里行不通。

## 其他测试方式：Incus

如果你更喜欢 Incus 而不是 QEMU，Incus 也能把同样的 qcow2 镜像当作
虚拟机运行。本页还没有给出 Incus 的操作配方。想试试的话，见
[Incus 文档](https://linuxcontainers.org/incus/docs/main/)。

从构建产出自制 qcow2 镜像、以及自动化检查镜像能启动、有网络、能接受
SSH，都是后续工作，这里尚未涵盖。