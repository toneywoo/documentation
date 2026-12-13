---
seo_title: "Armbian compile.sh 的构建命令"
description: "Armbian 构建框架 compile.sh 的命令：构建镜像、刷写、管理容器，以及高级的内核、补丁与板子开发工具。"
---

> 译自 [docs/build-framework/commands/index.md](../../../docs/build-framework/commands/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 构建命令

构建框架由单一脚本 `compile.sh` 驱动：

```bash
./compile.sh PARAM=value OTHER_PARAM=value [<configfile> ...] [<command>]
```

- 省略 `<command>` 时默认为 `build`；其他命令列在下面。
- 参数（`PARAM=value`，见[构建开关](../switches/index.md)）、配置文件与命令可以
  以**任意顺序**给出。
- **没有默认配置文件**——如果你把设置保存在 `userpatches/config-<name>.conf`
  里，就要在命令行上显式点名（`./compile.sh BOARD=... <name>`）。配置文件
  不得与命令同名。

命令按受众分组：

| 页面 | 命令 |
|---|---|
| [基础命令](basic.md) | 设置宿主机并构建完整镜像、内核或引导器——包括它们的交互式配置 |
| [高级命令](advanced.md) | 容器管理、刷写、补丁创建与重写、设备树检查，以及发布与检查工具 |