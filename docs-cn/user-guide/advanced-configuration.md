---
seo_title: "Armbian 高级配置：键盘、区域设置与语言"
description: "面向单板计算机的 Armbian 高级配置：通过 armbian-config 或 Debian、Ubuntu 的工具更改键盘布局、系统语言与区域设置。"
---

> 译自 [docs/user-guide/advanced-configuration.md](../../docs/user-guide/advanced-configuration.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 高级特性与任务

虽然底层操作系统提供了做各种定制的工具与流程，但**首选方法**是使用所有 Armbian 镜像自带的交互式 [_armbian-config_](../config/index.md) 工具来更改大部分设置。它还提供了安装[预配置应用与高级服务](../software/index.md)的途径。

通常，下面所有命令都需要提升的权限，必须以 root 运行，或前面加 _sudo_ 命令。


## 键盘布局

这通常由 [_armbian-config_](../config/localisation.md#change-keyboard-layout) 处理。个别特殊情况也可以用以下命令更改键盘布局：

```sh
dpkg-reconfigure keyboard-configuration
```

如果上一条命令中没有你想要的标准，你可能还需要设置 keymap 配置。

```sh
# Check the actual keymap config
localectl status | grep -i keymap

# Set the desired keymap config. In the example below it is set to 'br-abnt2'
localectl set-keymap br-abnt2
```


## 系统语言

这通常由 [_armbian-config_](../config/localisation.md#change-locales-reconfigure-the-language-and-character-set) 处理。如有必要，可以用系统工具处理：对 [Debian](https://wiki.debian.org/ChangeLanguage) 运行：

```sh
dpkg-reconfigure locales
```

对 [Ubuntu](https://help.ubuntu.com/community/Locale) 则运行

```sh
update-locale LANG=[options] && dpkg-reconfigure locales
```


## 控制台字体与代码页

```sh
dpkg-reconfigure console-setup
```


## 时区

这通常由 [_armbian-config_](../config/localisation.md#change-global-timezone) 处理。如有必要，也可以运行：

```sh
dpkg-reconfigure tzdata
```


## 默认声音输出

!!! note

    在新版 Debian 与 Ubuntu 中，`pulseaudio` 已被 `pipewire` 取代。以下建议在那些版本上不起作用。

用 pulseaudio 检查可用的声音输出选项（“sinks”）：

```sh
pacmd list-sinks | less
```

默认 sink 会用星号 "\*" 标出。按 <kbd>q</kbd> 退出。

要定义新的默认声音输出：

```sh
pacmd set-default-sink <NAME-OF-DESIRED-OPTION>
```

HDMI 声音输出设备的名称可能随设备而变化。如果不想应付不同的名称，可以运行：

```sh
pacmd set-default-sink $(pactl list short sinks | grep -i 'hdmi' | awk '{print $2}')
```

定义默认 sink 的命令不是持久性的。要让它持久生效，把它加进 `~/.bashrc` 文件。


## 修复 SunXi/Allwinner SoC 的 HDMI 屏幕分辨率

极少数情况下，一些 SunXi/Allwinner 板子无法检测 HDMI 的全高清支持，只以 720p 启动。这个问题现在应该已经解决，以下步骤仅供参考，以防你仍遇到它。
!!! tip "旧版本"

    用你选择的编辑器（如 `nano`）打开 `/boot/boot.cmd` 文件，在内核命令行中添加或修改 [`disp.screen0_output_mode`](https://linux-sunxi.org/Display#HDMI) 选项。要固定模式（例如 60 Hz 下的 1280x720），设置为：

    ```sh
    disp.screen0_output_mode=1280x720p60
    ```

    然后运行

    ```sh
    mkimage -C none -A arm -T script -d /boot/boot.cmd /boot/boot.scr
    ```


## 在 X.Org 中启用自定义屏幕分辨率

有时并非所有想要的分辨率都能开箱即用。下面这个简短的教程演示如何启用自定义分辨率并把它加入你的 X.Org 配置。内容基于用户 @maxlinux2000 的[这篇论坛帖子](https://forum.armbian.com/topic/10403-add-undetected-hdmi-resolution-to-x11xorg/)（感谢！）。`xrandr` 与 `cvt` 命令必须在图形会话中以当前用户执行，**不要**用 root 用户！

首先，找到对应的 HDMI 输出（必须已安装 `x11-xserver-utils` 软件包）：

```sh
xrandr --listmonitors
```

然后，计算 VESA CVT 模式行。下面这条命令针对 1440x900 的自定义分辨率计算：

```sh
cvt 1440 900
```

命令会输出一个新的 modeline。以我们的例子为例，可能长这样：

```
# 1440x900 59.89 Hz (CVT 1.30MA) hsync: 55.93 kHz; pclk: 106.50 MHz
Modeline "1440x900_60.00"  106.50  1440 1528 1672 1904  900 903 909 934 -hsync +vsync )
```

新 modeline 可以直接用来创建并添加新模式，然后启用它。下面的命令针对输出设备 _HDMI-1_ 完成这些操作。

```sh
xrandr --newmode "1440x900_60.00" 106.50 1440 1528 1672 1904 900 903 909 934 -hsync +vsync
xrandr --addmode HDMI-1 1440x900_60.00
xrandr --output HDMI-1 --mode 1440x900_60.00
```

如果效果好，还可以把新模式加入 `/etc/X11/xorg.conf.d/` 中 X.Org 的配置，让它永久可用/生效。否则这些命令每次重启后都得重新执行。要在设备启动后自动加载这个分辨率，把下面这段加入例如 `/etc/X11/xorg.conf.d/40-monitor.conf`（文件不存在就创建）：

```
Section "Monitor"
	Identifier "HDMI-1"
	Modeline "1440x900_60.00" 106.50 1440 1528 1672 1904 900 903 909 934 -hsync +vsync
	Option "PreferredMode" "1440x900"
EndSection
```

重启后，图形会话应该自动以选定的分辨率显示。


## 调整 CPU 频率

<!--TODO: new boards? -->

!!! tip "旧版本"

    有些板子允许通过编辑 `/etc/default/cpufrequtils` 文件、修改 **min_speed** 和/或 **max_speed** 变量来调整 CPU 速度。更改这些值后需要重启 `cpufrequtils.service` 才能激活新设置：

    ```sh
    systemctl restart cpufrequtils.service
    ```


## 面向专家的 swap

默认情况下，Armbian 采用 ZRAM（不向“磁盘”写数据，而是在内存中压缩内存页）。如果你经常遇到内存耗尽（OOM）错误，且设备有拿得出手的存储（例如稳固安装的 NVMe 或 SATA SSD），你可能想改用 ZSWAP。

检查你的内核是否启用了 zswap。如果启用了，下面这条命令

```sh
dmesg | grep zswap
```

应该会有输出。如果是这样，用传统方式创建 swapfile 或 swap 分区：编辑 `/etc/default/armbian-zram-config`，使其内容为 `SWAP=false`。重启，搞定。

Zswap 的表现比 ZRAM 加“磁盘 swap”并行组合好得多。


## 切换或降级内核

这通常由 [_armbian-config_](../config/kernel.md#alternative-kernels) 处理。

```bash
armbian-config --cmd KER001
```

极少数情况下，可能需要降级内核软件包，例如回退到先前的版本。

!!! danger

    软件包之间的版本依赖关系可能在降级软件包时造成严重冲突。如果你在这里强行操作，很容易把系统破坏到无法修复的地步。不要轻率使用那条命令，多问几次更稳妥。

```sh
apt install linux-image-current-rockchip64=25.5
```


## 构建无线驱动

项目提供的内核应该已包含支持最常用的网络设备/dongle 的驱动、模块与固件。如果你遇到必须自己构建模块并加载的情况，下面的例子展示了通用流程，因为大多数模块的结构与设置都相同。不过，像本例这样构建并加载所谓 “out-of-tree” 内核模块的情况很少需要。就连这里用作例子的模块，当前内核也已经支持了。

首先，构建模块总是需要先安装内核头文件。可以用以下命令安装正确版本：

```sh
armbian-config --cmd HEAD01
```

然后下载驱动源码。大多数驱动大概都能在 Git 仓库里找到，就像我们的例子这样。

```sh
git clone https://github.com/morrownr/8821au-20210708.git
cd 8821au-20210708
```

构建与安装说明通常能在驱动主页或源码中名为 `README.md` 的文件里找到。仔细阅读这些说明。通常，下面几条命令就够了，输出如下所示。

```sh
make
make install
```

??? "构建日志"

    ```text
    make ARCH=arm64 CROSS_COMPILE= -C /lib/modules/6.6.62-current-sunxi64/build M=/root/8821au-20210708  modules
    make[1]: Entering directory '/usr/src/linux-headers-6.6.62-current-sunxi64'
      CC [M]  /root/8821au-20210708/core/rtw_cmd.o
      CC [M]  /root/8821au-20210708/core/rtw_security.o
      CC [M]  /root/8821au-20210708/core/rtw_debug.o
      CC [M]  /root/8821au-20210708/core/rtw_io.o
      CC [M]  /root/8821au-20210708/core/rtw_ioctl_query.o
      CC [M]  /root/8821au-20210708/core/rtw_ioctl_set.o
      CC [M]  /root/8821au-20210708/core/rtw_ieee80211.o
      CC [M]  /root/8821au-20210708/core/rtw_mlme.o
      CC [M]  /root/8821au-20210708/core/rtw_mlme_ext.o
      ...
      [ goes on for a while ]
      ...
      LD [M]  /root/8821au-20210708/8821au.o
      MODPOST /root/8821au-20210708/Module.symvers
      CC [M]  /root/8821au-20210708/8821au.mod.o
      LD [M]  /root/8821au-20210708/8821au.ko
    make[1]: Leaving directory '/usr/src/linux-headers-6.6.62-current-sunxi64'
    ```

如果 make 成功，尝试加载驱动并检查 `dmesg` 输出。

```sh
insmod 8821au.ko
usbcore: registered new interface driver rtl8821au
```

如果一切顺利，插上 USB 无线适配器，然后继续进行[网络配置](networking.md)。


## 切换启动输出

[启动参数](http://redsymbol.net/linux-kernel-boot-parameters/)可以直接在 `/boot/boot.cmd` 中编辑修改（**不推荐**），或通过 `/boot/armbianEnv.txt` 中的变量修改：

```diff
- console=both
+ console=serial
```

要完全禁用控制台（同样**不推荐**，仅作示例），可以设置 `console=none`。

如果修改了 `boot.cmd`，重新编译为 `boot.scr`：

```sh
mkimage -C none -A arm -T script -d /boot/boot.cmd /boot/boot.scr
```

然后重启。

imx6 板子上的串口控制台是 `ttymxc0`（Hummingboard、Cubox-i）或 `ttymxc1`（Udoo）。


## 切换启动信息详细度

<!-- TODO: Isn't this better suited for Troubleshooting; at least cross-link from there here -->

要更改启动信息详细度，修改 `/boot/armbianEnv.txt` 中的 `verbosity=` 行。值越低，详细度越低。默认是 `1`，最大是 `7`。

!!! tip "旧版本"

    使用 5.05 到 5.20 版本的 Armbian 时，你必须 touch 或删除 `/boot/.force-verbose` 来提高启动信息详细度。


## 启用启动日志以供检查

如果你的 SBC 行为怪异，第一步是按[_故障排除_](troubleshooting.md)一节所述检查电源（适配器）与启动介质的完整性。同时运行

```sh
armbianmonitor -c "$HOME"
```

然后查看内核日志。Armbian 还提供了一个工具，抓取一些信息并粘贴到在线 pasteboard 服务。请按上文把启动详细度调到最大（`verbosity=7`），重启，然后运行：

```sh
sudo armbianmonitor -u
```

然后把日志的 URL 复制粘贴到[论坛、邮件等](../index.md#在哪里找到更多帮助)。


## 选择 APT 镜像源

Armbian 有自己的 APT 仓库 `http://apt.armbian.com` 和用于 armbian 专属软件包的镜像源。默认域名轮询所有镜像源。如果你更新时遇到问题或速度很慢，可以选一个特定的镜像源。

首先，确保已安装 `jq` 软件包：

```sh
apt install -y jq
```

要从我们的 `https://apt.armbian.com/mirrors` 端点以 JSON 格式获取可用镜像源列表，运行：

```bash
curl -s http://apt.armbian.com/mirrors | jq
```

你会看到类似这样的结果集（有删节），按地区列出镜像源：

```json
{
  "AS": [
    "http://mirror.twds.com.tw/armbian-apt/",
    "http://mirror.albony.in/armbian/",
    "http://jp.mirrors.naho.moe/armbian/",
    ...
  ],
  "EU": [
    "http://netcup-02.armbian.com/apt/",
    "http://fi.mirror.armbian.de/apt/",
    "http://armbian.nardol.ovh/apt/",
    ...
  ],
  "NA": [
    "http://mirrors.jevincanders.net/armbian/apt/"
  ],
  "OC": [
    "http://au.sbcmirror.org/armbian/apt/"
  ],
  "default": [
    "http://mirrors.jevincanders.net/armbian/apt/",
    "http://netcup-02.armbian.com/apt/",
    "http://fi.mirror.armbian.de/apt/",
    ...
  ]
}
```

选一个镜像源，编辑 `/etc/apt/sources.list.d/armbian.sources`，把 URL `http(s)://apt.armbian.com` 替换为你偏好的镜像源。


## 安装 Docker

安装 minimal 包……

```bash
armbian-config --CON001
```

……或者功能完整的包。

```bash
armbian-config --CON002
```

要测试 Docker 是否正常工作：

<!-- TODO: Will the above have added the current user to the docker group? -->

```bash
docker run hello-world
```

如果输出是这样，说明 Docker 安装没问题：

```bash
Hello from Docker!
This message shows that your installation appears to be working correctly.
```