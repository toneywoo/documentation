---
seo_title: "Armbian 故障排除：启动、电源与 SD 卡问题"
description: "面向单板计算机的 Armbian 硬件故障排除：诊断由电源（适配器）或 SD 卡问题引起的启动失败、死机、崩溃与 USB 问题。"
---

> 译自 [docs/user-guide/troubleshooting.md](../../docs/user-guide/troubleshooting.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 硬件故障排除指南

急救视频指南：
<iframe width="560" height="315" src="https://www.youtube.com/embed/UpVMO7gbnYM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

如果你遇到以下至少一种问题：

- 板子无法启动
- 板子死机、崩溃，或随机重启、或在连接 USB 设备时重启
- 插上的 USB 设备检测不到（`lsusb` 输出中没有列出）
- 首次启动修改 root 密码时报错（Authentication token manipulation error）
- 因只读文件系统而无法安装或更新软件包报错

并且你用的是稳定的 Armbian 镜像，那么很可能你遇到的是两类常见问题之一——**供电问题**或 **SD 卡问题**。

请注意，

- _“我知道我的电源是好的”、“昨天还能用”、“换个设备就能用”_ 等等，都**不是**跳过供电相关诊断的**客观理由**
- _“我知道我的 SD 卡是好的”、“昨天还能用”、“换个设备就能用”_ 等等，都**不是**跳过存储相关诊断的**客观理由**
- 欠压会引发与 SD 卡问题相关的症状，比如文件系统损坏和数据丢失，所以必须先检查供电


## 供电注意事项

- 大多数板子，即便是带 PMIC（电源管理集成电路）的，也没有任何措施能对欠压作出防止不稳定性的反应
- 你的电源输出多少电压不重要，重要的是到达板载稳压器的电压是多少
- 热门板子的峰值功耗从 5V 0.9A（基于 H3 的 Orange Pi PC）到 5V 1.7A（基于 RK3288 的 Tinkerboard）不等，且都不带任何 USB 设备之类的外设
- 根据欧姆定律，线缆与连接器电阻造成的压降与电流成正比，所以大多数时候问题出现在 CPU 负载或 HDD 起转等引起的电流尖峰时刻


### 电源（适配器）

- 廉价手机充电器可能提供不了标签上标注的电流，长时间工作尤其如此
- 一些廉价手机充电器没有适当的基于反馈的稳压，输出电压会随负载变化
- 电源会随时间老化（尤其 24/7 运行时）
- 有些问题如输出滤波电容退化，因电压波形非线性，即使用万用表也诊断不出来


### 线缆

- 线缆越长越细，电阻越大，负载下的压降就越大
- 看起来粗的线缆内部可能也很细，所以不要相信线缆外径


### 连接器

- MicroUSB 连接器额定最大电流 1.8A，连这个数字都无法保证。尝试通过更大电流（哪怕只是一瞬间）可能导致电压跌落到 USB 规范以下
- 大多数板子也可以通过 GPIO 引脚供电。这可以绕过 microUSB 连接器，从而提高稳定性


## SD 卡

- SD 卡是一种复杂的存储设备，内置控制器处理读写擦除操作、磨损均衡、错误与损坏检测，但它不提供 S.M.A.R.T. 之类的诊断协议
- SD 卡会随时间老化，最终可能以各种方式失效——变成完全或部分只读，或造成无声的数据损坏


### SD 卡品牌

- 根据当前价格和 Armbian 用户做的性能测试，推荐使用 Samsung Evo、Samsung Evo Plus 和 Sandisk Ultra 卡
- 其他不错的替代品日后可能会补充到本页


### SD 卡容量与速度等级

- SD 卡的速度等级和容量不直接影响可靠性，但更大的容量意味着可写入的总数据量更大，即使你只用掉卡上空间的 10-20%


### SD 卡检测

- 市面上有很多假 SD 卡。eBay 和 Amazon Marketplace 以卖假货闻名，但有时连信誉好的零售商也会中招。
- 最常见的情况是小容量卡被重新编程以显示为更大容量，但超出真实容量写入的任何文件都会丢失或损坏。
- 我们建议每张新 SD 卡都[用 f3 测试容量](https://fight-flash-fraud.readthedocs.io/en/latest/usage.html)。


### 把镜像写入 SD 卡

- 把镜像写入卡了，并不意味着写入过程没有出错
- 所以写入后务必用一些工具校验镜像，比如 _balenaEtcher_，它是目前唯一强制在写入时校验的流行跨平台工具（日后可能有更轻量的替代品补充到本页）
- 一些工具提供的“检查坏块”功能对 SD 卡基本没用
- 注意 _balenaEtcher_ 只校验初始未扩容镜像占用的 1-2GB，并不校验整张 SD 卡


## 网络


### MAC 地址冲突

如果你遇到奇怪的网络问题，尤其当你用同一套操作系统跑多块这种 SOC 板子时，问题可能出在没有真正的硬件 MAC 地址。操作系统会尝试从 CPUid 生成硬件 MAC 地址，但如果那个 SOC 连 CPUid 都没有呢？

那你就得手动设置了。根据系统和网络安装方式的不同，有几种办法：

- 首选方法：修改 `/boot/armbianEnv.txt` 并添加一行：

        ethaddr=XX:XX:XX:XX:XX:XX

但这个文件是由 u-boot 解析的，发生在启动过程很早的阶段，而并非每个 u-boot 都能读这个文件。

- 设置 mac 地址的下一个办法是更改网络配置。在 **ifupdown** 系统上，可以修改 `/etc/network/interfaces`。添加这些行：

        auto eth0
        iface eth0 inet dhcp
            hwaddress ether XX:XX:XX:XX:XX:XX

- 如果上面都不行，那你的网络很可能由 **Network-manager** 控制。目录 `/etc/Networkmanager/system-connections` 里有个文件 `Wired connection 1.nmconnection`。修改 **[ethernet]** 组中的 _cloned-mac-address_ 条目：

        [connection]
        id=Wired connection 1
        type=ethernet

        [ethernet]
        cloned-mac-address=XX:XX:XX:XX:XX:XX


## 视频


### 4k 分辨率下无画面

某些板子/内核版本组合不支持 4k 分辨率。把板子接到 4k 分辨率设备上时可能黑屏。不换内核的解决办法是强制视频模式为 1080p。把这条指令加入 `/boot/armbianEnv.txt` 并重启系统：

    extraargs=video=HDMI-A-1:1920x1080@60

 - 即便有了这个配置，一些应用仍可能尝试使用 4k 分辨率，例如 _Retroarch_。这时你得修改应用配置改用 1080p 分辨率。

 - 没有画面时无法编辑文件，你可以用 ssh 连接板子。另一个办法是把 sd 卡挂到另一台设备上。


## 板子配置

- 有些板子需要正确设置设备树文件才能启动。详情查看对应板子的文档。


## 恢复

95% 的情况下，都是出问题的/来路不正的/假冒的 [SD 卡](#sd-卡)或[供电不足](#电源适配器)造成了各种 _不工作_ 的问题！所以请先确认你已经检查过上面的章节，再继续往下。

下面的选项按照（或多或少）递增的绝望程度排列。但别灰心！:) 请按顺序来。


### 访问 U-Boot Shell

如果你把系统搞坏了，可以试试这个办法。你需要进入 u-boot 命令提示符，可以用串口适配器，或者显示器加 USB 键盘。

- 注意：u-boot 的 USB 支持目前并非在所有 H3 板子上都启用。

上电或重启后，u-boot 加载时按键盘上的某个键（或通过终端发送按键），中止默认启动序列进入命令提示符：

``` console
U-Boot SPL 2015.07-dirty (Oct 01 2015 - 15:05:21)
...
Hit any key to stop autoboot:  0
sunxi#
```

输入以下命令，必要时替换 root 设备路径。

- 注意：这些命令用于主线内核启动；legacy 内核相关的命令请查看你设备的 `boot.cmd`。

串口方式：

``` console
sunxi# setenv bootargs init=/bin/bash root=/dev/mmcblk0p1 rootwait console=ttyS0,115200
```

显示器方式：

``` console
sunxi# setenv bootargs init=/bin/bash root=/dev/mmcblk0p1 rootwait console=tty1
```

然后：

``` console
sunxi# ext4load mmc 0 0x49000000 /boot/dtb/${fdtfile}
sunxi# ext4load mmc 0 0x46000000 /boot/zImage
sunxi# env set fdt_high ffffffff
sunxi# bootz 0x46000000 - 0x49000000
```

系统最终应该启动到 bash shell：

``` console
root@host:/#
```

现在你可以尝试修复坏掉的系统了。


### 替换 /boot

当问题严重到系统无法启动（也无法通过上面说的 u-boot 方式进入）时，就按这个办法来。你需要一台能挂载故障 SD 卡的基于 Debian 的 Linux 机器。用这个流程你会重新安装内核与硬件设置。大多数情况下这足以把板子救活。

建议在挂载前先做文件系统检查。把下面的 `X` 和 `Y` 分别替换为你的设备和分区（如果不是闪存类设备，甚至可能是 `/dev/sdXY` 之类）。

``` console
/ # fsck /dev/mmcblkXpY -f
```
	
挂载 SD 卡。

``` console
/ # cd /mnt
/mnt # mkdir sdcard
/mnt # mount /dev/mmcblkXpY /mnt/sdcard
```

在别处再建一个临时目录（我们例子里是 `~/tmp/recovery`），下载适配你的板子和当前所用系统的 Linux root、内核、固件与 dtb 软件包。

- 注意：这个例子只针对 **Nanopi Neo 2** 配 **Ubuntu Focal**、**current** 内核（主线）与 **Armbian 20.08.13** 固件。请按你的设备名、SOC 家族、内核与固件版本替换软件包名！

``` console
/mnt $ cd
~ $ mkdir -p tmp/recovery
~ $ cd tmp/recovery

(Root file system):
~/tmp/recovery $ wget https://apt.armbian.com/pool/main/l/linux-focal-root-current-nanopineo2/linux-focal-root-current-nanopineo2_20.08.13_arm64.deb

(Kernel):
~/tmp/recovery $ wget https://apt.armbian.com/pool/main/l/linux-5.8.16-sunxi64/linux-image-current-sunxi64_20.08.13_arm64.deb

(Firmware):
~/tmp/recovery $ wget https://apt.armbian.com/pool/main/a/armbian-firmware/armbian-firmware_20.08.13_all.deb

(Device Tree Binary (DTB)):
~/tmp/recovery $ wget https://apt.armbian.com/pool/main/l/linux-5.8.16-sunxi64/linux-dtb-current-sunxi64_20.08.13_arm64.deb
```

把所有 Debian 软件包（`.deb` 文件）解压到挂载好的 sd 卡上。

``` console
~/tmp/recovery # for f in *.deb; do dpkg -x $f /mnt/sdcard; done
```

进入 `/mnt/sdcard/boot` 并创建符号链接：

``` console
~/tmp/recovery # cd /mnt/sdcard/boot
/mnt/sdcard/boot # ln -s vmlinuz-5.8.16-sunxi64 zImage
/mnt/sdcard/boot # ln -s uInitrd-5.8.16-sunxi64 uInitrd
/mnt/sdcard/boot # ln -s dtb-5.8.16 dtb
```

如果你从很旧的构建升级过来，可能需要更新启动脚本。

- 注意：下面的例子适用于 Allwinner 板子。

- 注意：你的宿主机系统上需要 `u-boot-tools` 软件包。

``` console
/mnt/sdcard/boot # wget https://raw.githubusercontent.com/armbian/build/master/config/bootscripts/boot-sunxi.cmd
/mnt/sdcard/boot # mv boot-sunxi.cmd boot.cmd
/mnt/sdcard/boot # mkimage -C none -A arm -T script -d boot.cmd boot.scr
```

卸载 SD 卡。

``` console
/mnt/sdcard/boot # cd /
/ # umount /mnt/sdcard
```

把卡装回板子并上电。如果问题依旧，查看串口输出找错误。


### 烧写引导加载器

有时我们需要从别的 Linux 烧写引导加载器。接上带 SD 卡的读卡器，按以下方式操作：

``` console
/mnt $ cd
~ $ mkdir -p tmp/recovery
~ $ cd tmp/recovery
~ $ wget https://imola.armbian.com/apt/pool/main/l/linux-u-boot-nanopineo2-current/linux-u-boot-current-nanopineo2_20.08.13_arm64.deb
~ $ dpkg-deb -x linux-u-boot-current-nanopineo2_20.08.13_arm64.deb pack
~ $ source pack/usr/lib/u-boot/platform_install.sh
~ $ write_uboot_platform pack/usr/lib/linux-u-boot-nanopineo2-current /dev/XXX # replace XXX with the actual device /dev/sdb
```

把卡装回板子并上电。如果问题依旧，查看串口输出找错误。