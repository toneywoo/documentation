---
title: 让 Armbian 保持最新
description: "更新 Armbian 系统：armbian-upgrade 更新基础操作系统，armbian-install 更新引导加载器，以及固件包冻结功能如何保护你。"
---

> 译自 [docs/getting-started/updating.md](../../docs/getting-started/updating.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 让系统保持最新

操作系统由两个必须分别更新的部分组成。


## 更新 Armbian 系统

对于基础操作系统，运行：

    armbian-upgrade

`armbian-upgrade` 是 Armbian 对 APT 的包装：它刷新软件包列表、升级所有已安装的软件包，然后清理软件包缓存并删除不再需要的东西（即 `apt-get update && apt-get upgrade`，后接 `apt-get clean` 与 `apt-get autoremove`）。它会自动用 `sudo` 提权，所以普通用户可以直接运行。

**如果你用的是老旧或廉价的 SD 卡，和/或系统负载很高，更新过程可能相当耗时。**

使用桌面的用户会找到图形化工具，无需命令行即可更新系统软件包。

Armbian 提供固件包冻结功能，让你可以在升级所有软件包时**排除**固件。这能避免内核升级可能带来的功能退化带来的不快。要启用或禁用此功能，请在 [armbian-config](../config/index.md) 中找到

    Enable Armbian kernel/firmware upgrades / Disable Armbian kernel upgrades

如果在此过程中升级了内核，下次登录时会提示你重启。

<!-- TODO: maybe move this to advanced? Definitely not for novice users -->

!!! danger "升级 Armbian 系统"

    当 Debian 或 Ubuntu 发布新的主要版本时，我们建议从一个全新镜像开始。虽然可以做所谓的_“dist-upgrade”_，但该过程在很大程度上属于底层 Debian 或 Ubuntu 用户空间的范畴。我们只为 [armbian-config](../config/index.md) 提供了一个实验性的 `Distribution upgrades` 功能。

    用户空间的发行版升级既不受测试也不受支持。因此如果出了问题，Armbian 无法提供任何支持。


## 更新引导加载器

可以更新的第二部分引导加载器。

首先，按上一节所述更新所有软件包。然后运行：

```bash
sudo armbian-install
```

并选择：

    Install/Update the bootloader on SD/eMMC

---

**上一篇：**[安装到内置存储](install-to-internal-storage.md)

**下一篇：**[出了问题怎么办](troubleshooting.md)

返回[入门指南](index.md)总览。