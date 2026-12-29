---
seo_title: "Armbian 内核、头文件与设备树覆盖"
description: "用 armbian-config 在 Armbian 单板计算机上切换内核、安装内核头文件，并管理设备树覆盖与引导环境。"
comments: true
---

> 译自 [docs/config/kernel.md](../../docs/config/kernel.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 硬件


备用内核、头文件、覆盖、引导环境

## 备用内核


使用备用内核


<!--- section image START from tools/include/images/KER001.png --->
![备用内核](../../docs/images/KER001.png)
<!--- section image STOP from tools/include/images/KER001.png --->


<!--- header START from tools/include/markdown/KER001-header.md --->
在不同的内核版本之间切换可能对设备的功能产生显著影响。更新或更旧的内核可能带来硬件兼容性、驱动与系统稳定性方面的变化。某些功能可能因此失效，另一些则可能改善或重新获得支持。

!!! danger "内核变更存在固有风险！"

    - 不匹配或不兼容的内核可能导致**启动失败**，系统失去响应。
    - 某些外设或硬件组件（例如 Wi-Fi、GPU 加速或电源管理）可能无法再正常工作。
    - 自定义配置或第三方模块可能需要重新编译或调整，才能与新内核配合。

    切换内核前的预防措施
    切换内核前**强烈建议**：

    1. **备份你的系统**，防止数据丢失。
    2. **核实兼容性**：你的硬件与关键驱动是否与目标内核版本兼容。
    3. **备好救援手段**，例如可启动的 SD 卡 / USB 驱动器或串口控制台访问，以便必要时恢复系统。

    启动失败时的恢复步骤
    如果更换内核后设备无法启动，你可能需要：

    - **回退到之前可用的内核**，使用恢复选项。
    - **使用串口控制台或调试模式**来诊断问题。
    - **重装系统**（如果没有可用的恢复选项）。

    **切换内核时务必小心，尤其是在生产设备或恢复手段有限的设备上。**

<!--- header STOP from tools/include/markdown/KER001-header.md --->


~~~ bash title="Alternative kernels"
armbian-config --cmd KER001
~~~


## 内核头文件


安装 Linux 头文件


<!--- section image START from tools/include/images/HEAD01.png --->
![内核头文件](../../docs/images/HEAD01.png)
<!--- section image STOP from tools/include/images/HEAD01.png --->


<!--- header START from tools/include/markdown/HEAD01-header.md --->
内核头文件是构建模块（驱动）或需要直接与 Linux 内核交互的软件所必需的文件。安装头文件能确保你在编译自定义驱动、DKMS 模块（如 ZFS、WireGuard），或更新需要访问内核内部接口的第三方软件时的兼容性。已安装的头文件与你正在运行的内核版本一致，对系统扩展与硬件支持至关重要。

<!--- header STOP from tools/include/markdown/HEAD01-header.md --->


~~~ bash title="Kernel Headers"
armbian-config --cmd HEAD01
~~~


~~~ bash title="Remove Headers"
armbian-config --cmd HEAD02
~~~



## 设备树覆盖


管理设备树覆盖（overlay）


<!--- section image START from tools/include/images/DTO001.png --->
![设备树覆盖](../../docs/images/DTO001.png)
<!--- section image STOP from tools/include/images/DTO001.png --->


<!--- header START from tools/include/markdown/DTO001-header.md --->
设备树覆盖（overlay）让你能在运行时动态修改 Linux 设备树，而无需重新构建内核。它们用于在单板计算机上启用或配置特定的硬件特性（如 GPIO 引脚、I²C、SPI、传感器、显示屏）。覆盖是小的代码片段，可以增加、修改或删除硬件描述中的部分，让系统在不重新编译整个设备树的情况下灵活适配不同外设。

<!--- header STOP from tools/include/markdown/DTO001-header.md --->


~~~ bash title="Device Tree Overlays"
armbian-config --cmd DTO001
~~~


## 设备树编辑器


编辑设备树


<!--- section image START from tools/include/images/DTE001.png --->
![设备树编辑器](../../docs/images/DTE001.png)
<!--- section image STOP from tools/include/images/DTE001.png --->


<!--- header START from tools/include/markdown/DTE001-header.md --->
设备树编辑器允许你直接在系统上反编译、编辑并重新编译设备树 blob（DTB）。设备树向 Linux 内核描述你板子的硬件布局。这个工具提供了一种安全的 DTB 修改方式：把 DTB 反编译为人类可读的 DTS 源码，用文本编辑器打开，验证改动，再重新编译回二进制格式。

!!! danger "错误的设备树改动可能导致系统无法启动！"

    - 修改设备树可能导致**硬件停止工作**，或系统**彻底无法启动**。
    - 应用改动前务必仔细核实。
    - 每次修改前都会自动创建备份，可从模块菜单恢复。
    - **备好救援手段**，例如可启动的 SD 卡或串口控制台访问，以便必要时恢复系统。

<!--- header STOP from tools/include/markdown/DTE001-header.md --->


~~~ bash title="Device Tree Editor"
armbian-config --cmd DTE001
~~~


<!--- footer START from tools/include/markdown/DTE001-footer.md --->
=== "特性"

    - **选择并编辑**设备树目录中的任意 DTB 文件
    - 基于 `/boot/armbianEnv.txt` 中的 `fdtfile` 设置，**直接编辑当前生效的 DTB**
    - 每次修改前**自动备份**，文件名带时间戳
    - **从备份恢复**，回退到之前的设备树
    - 应用改动前对编辑后的 DTS 源码进行**校验**
    - **查看设备树信息**，包括型号、兼容字符串与 DTC 版本

=== "前提条件"

    - 软件包：`device-tree-compiler`（缺失时自动安装）
    - 设备树目录：`/boot/dtb/`

=== "备份位置"

    备份存放在 `/boot/dtb/backup/`，命名格式为：

    ```text
    <original-name>.dtb.<YYYYMMDD_HHMMSS>.bak
    ```

<!--- footer STOP from tools/include/markdown/DTE001-footer.md --->


## Odroid 板子配置


选择 Odroid 板子配置


~~~ bash title="Odroid Boards Config"
armbian-config --cmd ODR001
~~~


## 引导环境


编辑引导环境


<!--- section image START from tools/include/images/BOOT01.png --->
![引导环境](../../docs/images/BOOT01.png)
<!--- section image STOP from tools/include/images/BOOT01.png --->


<!--- header START from tools/include/markdown/BOOT01-header.md --->
编辑引导环境让你能修改存放在 `/boot/armbianEnv.txt` 中的关键引导设置。你可以调整诸如 root 文件系统位置、内核参数、覆盖、启动目标等选项，或启用早期串口控制台等高级特性。这对微调硬件支持、故障排除或优化系统启动行为都很重要。

<!--- header STOP from tools/include/markdown/BOOT01-header.md --->


~~~ bash title="Boot Environment"
armbian-config --cmd BOOT01
~~~