---
title: 构建是怎么运行的
seo_title: "Armbian 构建框架如何运行一次构建"
description: "对 Armbian 构建框架在普通一次运行中所做工作的高层导览：配置聚合、构件与远程缓存模型、rootfs 创建以及镜像组装。"
---

> 译自 [docs/build-framework/how-a-build-runs.md](../../docs/build-framework/how-a-build-runs.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 构建是怎么运行的

这是对 `./compile.sh` 在普通一次镜像构建中所做工作的高层巡览。它是一个
心智模型，不是逐行参考——确切的步骤在[构建仓库](https://github.com/armbian/build)
的 `lib/functions/` 里。

## 操作顺序

1. **入口与参数解析。** `compile.sh` 读取命令（例如 `build`、`kernel-config`）
   和每一个 `KEY=value` 参数，把每个参数变成后续使用的配置变量。

2. **宿主机准备。** 框架**默认在 Docker 容器内**运行（`PREFER_DOCKER=yes`）；
   它构建或拉取构建镜像，然后往里面安装宿主机依赖——包括**交叉工具链，
   它们是普通的发行版软件包**（目标架构的 gcc/binutils），而不是 Armbian
   自己打包的一套集合。你也可以在受支持的宿主机上原生构建。

3. **配置聚合。** 配置是分层的、可继承的：**板卡**选择它的**家族**，然后
   家族、通用和**架构**默认值依次 source 到它上面（每一层都能覆盖前一层），
   再与你的 `userpatches/` 覆盖以及任何已启用的[扩展](extensions/index.md)
   合并。结果就是驱动构建其余部分的完整变量集——内核源码与分支、u-boot
   源码、补丁目录、软件包列表等等。

4. **构件（构建或拉取）。** 每个主要组件——**u-boot、内核、固件、
   `armbian-bsp-cli` 和 rootfs**——都是一个*构件（artifact）*。框架从该构件
   的输入（git 修订、补丁、`.config`、框架代码、变量）计算一个**内容哈希**，
   然后：
    - 在本地缓存和**远程 OCI 仓库**（`ghcr.io/armbian/os`）中查找该哈希；
    - 如果已存在匹配的构建，就**下载**它——无需编译；
    - 否则**构建**该构件（检出源码、先应用框架的补丁再应用你的
      `userpatches/` 补丁、编译成 `.deb` / tarball），并**推送**到缓存，
      供下次构建复用。

5. **根文件系统。** rootfs 本身也是一个构件：缓存里有就拉取，没有就用
   **`mmdebstrap`** 针对目标发布版本（Debian 或 Ubuntu）引导自举，然后做
   定制——Armbian 软件包、板级支持（`armbian-bsp-cli`）以及内核/u-boot 的
   `.deb` 都安装在 chroot 内。

6. **镜像组装。** 在**loop 设备**上创建一个原始镜像文件，分区并格式化，
   再把完成的 rootfs 拷贝进去。然后运行板卡与家族特定的**后处理**——例如
   把 u-boot 写到正确的偏移量、组装二级程序加载器。

7. **收尾。** 在 **`/etc/armbian-release`** 中写入镜像水印，写出校验和与
   指纹文件，然后压缩镜像。

## 输出落在哪里

- **`output/images/`**——完成的（压缩）镜像及其校验和与指纹文件，以及各种
  额外格式。
- **`output/debs/`**——构建出的 `.deb` 软件包（内核、u-boot、`armbian-*`）。
- **`output/logs/`**——每次运行的构建日志。求助时加上 `SHARE_LOG=yes` 可把
  它们上传到 `paste.armbian.com`。

## 备注

- **内核分支**有 `legacy`、`current`、`edge`，以及（对某些板子）`vendor`
  ——用 `BRANCH=` 设置。
- **发布版本**是当前的 Debian/Ubuntu 代号（例如 `trixie`、`noble`），
  用 `RELEASE=` 设置。
- 各个阶段可以单独运行——`kernel-config`、`kernel-patch`、
  `rewrite-kernel-config`、`artifact` 等等——维护者就是这样在不做完整
  镜像构建的情况下迭代的。见[命令参考](commands/index.md)。
- 额外的镜像格式（ISO、qcow2、VHDX、OVF……）由 `image-output-*`
  [扩展](extensions/index.md)产生，用 `ENABLE_EXTENSIONS=` 启用。
- 定制通过**钩子（hooks）**实现：[扩展](extensions/index.md)和你的
  `userpatches/` 挂接到流程中的命名点位（打补丁、rootfs 调校、镜像后处理），
  无需编辑框架本身。