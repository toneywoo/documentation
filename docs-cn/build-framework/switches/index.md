---
seo_title: "Armbian 构建开关参考"
description: "Armbian 构建框架中每个可选 compile.sh 构建开关的参考，按控制对象分组：目标、镜像、内核、文件系统、宿主机等。"
---

> 译自 [docs/build-framework/switches/index.md](../../../docs/build-framework/switches/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 构建开关

开关是传给 `./compile.sh` 的可选参数（或在[构建配置文件](../getting-started.md#cli)
中设置），控制构建产出**什么**以及**如何**产出。它们都是可选的；默认值
在每条目中注明。

```bash
./compile.sh PARAM=value OTHER_PARAM=value [<configfile> ...] [<command>]
```

!!! info "开关与板卡配置之别"
    开关是**按构建**的参数。描述特定**板子**的变量——它的名称、家族、
    引导器、内核目标——住在板子自己的 `.conf` 文件里；见
    [板卡配置](../board-configuration.md)。`BOARD` 是桥梁：
    `BOARD=bananapim5` 告诉构建去加载 `config/boards/bananapim5.conf`。

参考按各开关控制的对象划分：

| 页面 | 涵盖 |
|---|---|
| [目标](target.md) | 构建哪块板子、哪个内核分支与发布版本 |
| [镜像](image-type.md) | 最小/桌面镜像与桌面选择 |
| [内容](image-contents.md) | 镜像内的软件包、固件、网络与首次运行行为 |
| [品牌](branding.md) | 厂商/操作系统身份：名称、URL、logo、MOTD 颜色、维护者 |
| [内核](kernel-uboot.md) | 内核源码、配置、编译器与引导器选项 |
| [文件系统](filesystem.md) | 根文件系统、分区、标签、大小与压缩 |
| [宿主机](host-docker.md) | 构建宿主机与 Docker 构建容器 |
| [镜像源](proxies-mirrors.md) | HTTP 代理、下载镜像源与 git 代理 |
| [Apt](apt-cache.md) | apt-cacher-ng 与本地 `.deb` 软件包缓存 |
| [性能](performance.md) | ccache、tmpfs、并行度与 native-armhf 加速 |
| [打补丁](patching.md) | 补丁往返与构建调试开关 |
| [诊断](diagnostics.md) | 构建日志与调试输出 |

## 已弃用与改名的开关

开关偶尔会改名。发生改名时旧名字继续可用，因此现有的构建配置文件与命令行
不会坏：

- 只设**旧名字**，构建会把它的值转发给新名字并打印弃用警告——方便时迁移
  到新名字。
- **两个**名字都设，则**新名字获胜**；旧的被忽略，同样带警告。

新配置优先使用当前名字。这种向后兼容的别名只覆盖标量开关（单个
`PARAM=value`），不覆盖列表/数组参数。

!!! tip "看到了 'Deprecated switch' 警告？"
    这意味着你传的某个开关已改名。构建目前仍会照它执行，但请把配置或
    命令行更新到警告指向的名字。

!!! note "给维护者：登记一次改名"
    给 [`lib/functions/general/deprecations.sh`](https://github.com/armbian/build/blob/main/lib/functions/general/deprecations.sh)
    中的 `DEPRECATED_SWITCH_ALIASES` 映射加一行即可改名的开关，把旧名字
    映射到新名字（`[OLD_NAME]="NEW_NAME"`）。其他什么都不用改——使用方
    可以以后再迁到新名字。

### 已退役的开关

这些开关不再有任何作用。它们的值不会转发到任何地方；构建会打印一条警告，
指明替代者。

| 开关 | 改用 |
|---|---|
| [`USE_CCACHE`](performance.md#use_ccache) | 命令行上的 `ENABLE_EXTENSIONS=ccache`，或 userpatches 配置文件里的 `enable_extension "ccache"`——见 [ccache](performance.md#ccache) |