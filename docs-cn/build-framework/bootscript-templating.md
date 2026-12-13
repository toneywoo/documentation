---
seo_title: "Armbian 启动脚本模板化"
description: "Armbian 构建框架中启动脚本模板化的工作方式：.template 文件、envsubst 渲染，以及板卡配置必须设置的 BOOTSCRIPT_TEMPLATE__ 变量。"
---

> 译自 [docs/build-framework/bootscript-templating.md](../../docs/build-framework/bootscript-templating.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 启动脚本模板化

启动脚本是 U-Boot 用来启动板子的小脚本：它加载内核、设备树和初始 ramdisk，
然后引导内核。许多板子需要的启动脚本几乎相同，只改几个值，比如加载地址、
串口控制台或板子厂商。启动脚本模板化让这些板子共用一份通用启动脚本，
而不是各自保留一份副本。

## 工作原理

启动脚本模板是一个普通的启动脚本文件，名字以 `.template` 结尾，例如
`boot-generic.cmd.template`。它在板子特定值所属的位置放占位符。每个占位符
都是一个以 `BOOTSCRIPT_TEMPLATE__` 开头的变量，例如
`$BOOTSCRIPT_TEMPLATE__LOAD_ADDR`。

构建运行时，用 [`envsubst`](https://www.gnu.org/software/gettext/manual/html_node/envsubst-Invocation.html)
渲染模板——这是一个小工具，把每个占位符替换为构建环境中相应变量的值。
渲染结果作为普通启动脚本写出，例如 `boot.cmd`，写到启动分区和板级支持包
中。如果有任何占位符未被渲染，构建会报错停止，因此缺少值的板卡配置会
大声失败，而不是产出一个坏掉的启动脚本。该检查只能抓住从未被替换的
占位符：一个被设为空值的变量，例如 `BOOTSCRIPT_TEMPLATE__ALIGN_TO=''`，
会被替换为空，于是检查通过，而生成的脚本在地址计算时没有对齐值。
请给这五个板子输入各设一个非空值。

两种情况会改变镜像实际引导的启动脚本。如果 `SRC_EXTLINUX=yes`，构建改为
写入一个 `extlinux.conf`，不会把启动脚本部署到镜像或板级支持包，此时改
`BOOTSCRIPT` 在那两处不起作用。如果 `ROOTFS_TYPE=nfs`，构建仍会渲染模板，
但会用 NFS 启动脚本替换镜像上的 `/boot/boot.cmd`，而板级支持包里仍可
包含渲染后的文件。

板子通过其板卡配置中的 `BOOTSCRIPT` 变量选择模板，写法为
`source:destination`：

```bash
BOOTSCRIPT='boot-generic.cmd.template:boot.cmd'
```

冒号前面的部分是构建仓库中
[`config/bootscripts/`](https://github.com/armbian/build/tree/main/config/bootscripts)
下的模板文件。冒号后面的部分是写入启动分区的文件名。不带 `.template`
后缀的启动脚本原样复制，与以前完全一样；只有 `.template` 文件会被渲染。

## 板卡配置必须设置的变量

每块使用通用启动脚本模板的板子，都必须在其板卡配置中设置这些变量。
缺一个，构建就会报错。

| 变量 | 它设定什么 |
| --- | --- |
| `BOOTSCRIPT_TEMPLATE__ALIGN_TO` | 启动脚本计算加载地址时使用的地址边界，例如 `0x00001000`（4 KiB）。ARM64 板子通常把内核 `Image` 对齐到 2 MiB（`0x00200000`）边界。 |
| `BOOTSCRIPT_TEMPLATE__BOARD_FAMILY` | 板子的 CPU 家族，例如 `sun8i`。它作为家族名写进渲染后的启动脚本。 |
| `BOOTSCRIPT_TEMPLATE__BOARD_VENDOR` | 板子的厂商，例如 `allwinner`。用于解析设备树与覆盖文件名。 |
| `BOOTSCRIPT_TEMPLATE__LOAD_ADDR` | 加载脚本和设备树文件使用的加载地址，例如 `0x45000000`。因架构而异。 |
| `BOOTSCRIPT_TEMPLATE__ROOTFS_TYPE` | 根文件系统的文件系统类型，例如 `ext4` 或 `f2fs`。可以回退到构建的 `ROOTFS_TYPE`，如 `"${ROOTFS_TYPE:-ext4}"`。 |

另有两个变量，但板卡配置必须将它们留空。构建自己会从控制台设置填充它们：

| 变量 | 它设定什么 |
| --- | --- |
| `BOOTSCRIPT_TEMPLATE__DISPLAY_CONSOLE` | 留空。构建从 `DISPLAYCON` 和内核命令行填充。 |
| `BOOTSCRIPT_TEMPLATE__SERIAL_CONSOLE` | 留空。构建从 `SERIALCON` 和内核命令行填充。 |

改用常规变量设置控制台，例如 `SERIALCON="ttyS0:115200,ttyGS0"`。可以列出
多个控制台设备，用逗号分隔。允许的语法见
[Linux 内核串口控制台文档](https://www.kernel.org/doc/html/latest/admin-guide/serial-console.html)。

有一个变量由构建自己设置、绝不由板卡配置设置：
`BOOTSCRIPT_TEMPLATE__CREATE_DATE` 保存启动脚本被渲染的日期和时间，
写进生成文件的头部。

## 板卡配置示例

使用通用启动脚本模板的板卡配置长这样：

```bash
DISPLAYCON=''
SERIALCON="ttyS0:115200,ttyGS0"

BOOTSCRIPT='boot-generic.cmd.template:boot.cmd'
BOOTSCRIPT_TEMPLATE__ALIGN_TO='0x00001000'
BOOTSCRIPT_TEMPLATE__BOARD_FAMILY="${BOARDFAMILY:-sun8i}"
BOOTSCRIPT_TEMPLATE__BOARD_VENDOR='allwinner'
BOOTSCRIPT_TEMPLATE__DISPLAY_CONSOLE='' # leave empty here, use DISPLAYCON instead
BOOTSCRIPT_TEMPLATE__LOAD_ADDR='0x45000000'
BOOTSCRIPT_TEMPLATE__ROOTFS_TYPE="${ROOTFS_TYPE:-ext4}"
BOOTSCRIPT_TEMPLATE__SERIAL_CONSOLE='' # leave empty here, use SERIALCON instead
```

板子们正逐个迁移到通用启动脚本，所以今天大多数板子仍在用自己的普通
启动脚本。

## 当心家族覆盖

板卡配置中的 `BOOTSCRIPT` 可能被 `config/sources/families/` 或
`config/sources/families/includes/` 下的板卡家族文件覆盖。如果家族文件
设置了 `BOOTSCRIPT`，板子的值就丢了。想保留板子选择的家族文件应该用
回退写法而不是直接赋值：

```bash
declare -g BOOTSCRIPT="${BOOTSCRIPT:-boot-sunxi.cmd}:boot.cmd"
```

检查该家族的每块板子，确保启动脚本的选择是预期的那一个。

## 通用启动脚本做什么

通用启动脚本由
[`boot-generic.cmd.template`](https://github.com/armbian/build/blob/main/config/bootscripts/boot-generic.cmd.template)
渲染而来，涵盖了 `sunxi`、`mvebu` 和 `rockchip64` 启动脚本过去各自重复
的启动步骤：

1. 定义 U-Boot 环境变量。
2. 从 `armbianEnv.txt` 加载 U-Boot 环境。
3. 从加载的环境设置构建内核命令行。
4. 处理设备树（DT）。
5. 处理内核镜像。
6. 处理并加载初始 ramdisk。
7. 带着初始 ramdisk 和设备树的位置引导内核。

先加载设备树，再加载内核镜像，初始 ramdisk 最后。当 U-Boot 内建 `setexpr`
命令时，启动脚本会计算内核镜像和初始 ramdisk 的加载地址，使它们在内存中
不会重叠。没有 `setexpr` 时，它回退到 U-Boot 或其默认环境中的预定义加载
地址。对 `setexpr` 的探测只在 `load_addr_calc` 为空（默认值）时运行。
在 `/boot/armbianEnv.txt` 中设置 `load_addr_calc=off` 可在 U-Boot 支持
`setexpr` 的情况下也强制使用固定地址。

生成的 `boot.cmd` 开头有一个头部，说明它是由模板渲染的。不要手动编辑
生成的文件：要修改受支持的启动参数，请编辑 `/boot/armbianEnv.txt`。

## 参考

- 通用启动脚本模板：
  [`config/bootscripts/boot-generic.cmd.template`](https://github.com/armbian/build/blob/main/config/bootscripts/boot-generic.cmd.template)
- 构建仓库中更长的指南：
  [`config/bootscripts/boot-generic.cmd.template.md`](https://github.com/armbian/build/blob/main/config/bootscripts/boot-generic.cmd.template.md)
- 渲染代码：
  [`lib/functions/rootfs/distro-agnostic.sh` 中的 `render_bootscript_template`](https://github.com/armbian/build/blob/main/lib/functions/rootfs/distro-agnostic.sh)
- 合入时的特性 PR：
  [armbian/build pull request #8935](https://github.com/armbian/build/pull/8935)
- [U-Boot shell 命令](https://docs.u-boot.org/en/latest/usage/index.html#shell-commands)
- [U-Boot 环境变量](https://docs.u-boot.org/en/latest/usage/environment.html)
- [Linux 设备树用法](https://www.kernel.org/doc/html/latest/devicetree/usage-model.html)
- [Linux 初始 ramdisk](https://docs.kernel.org/admin-guide/initrd.html)