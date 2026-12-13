---
seo_title: "运营 Armbian 镜像源：rsync 同步与注册"
description: "如何贡献一个 Armbian 镜像源：搭建 HTTPS 主机，通过 rsync 同步镜像与软件包，并向重定向网络注册服务器。"
---
> 译自 [docs/contribute/run-a-mirror.md](../../docs/contribute/run-a-mirror.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 运营一个镜像源

Armbian 的下载由重定向器（redirector）背后的一群社区镜像源提供服务。如果你能托管一个，方法如下。你可以在状态页上看到[当前的镜像源以及这个系统是如何运作的](../../status/mirrors.md)。

## 1. 搭建 HTTP(S) 主机

镜像源必须能通过 HTTPS 访问（纯 HTTP 也接受）。开始同步之前先把一个主机名指向它。

## 2. 用 `rsync` 同步

从官方模块之一拉取你想提供的内容，并设置 cron 每 **2-4 小时**运行一次：

| 内容 | 命令 | 所需空间 |
|---------|---------|---------------:|
| 当前镜像 | `rsync -av rsync://rsync.armbian.com/dl` | 556G |
| 软件包 | `rsync -av rsync://rsync.armbian.com/apt` | 84G |
| 归档镜像 | `rsync -av rsync://rsync.armbian.com/archive` | 1.9T |
| 很旧的镜像 | `rsync -av rsync://rsync.armbian.com/oldarchive` | 5.4T |

## 3. 告诉我们

服务器跑起来之后，通过[联系表单](https://www.armbian.com/contact/)联系我们，我们好把它加进官方重定向器。

感谢你帮助 Armbian 的下载在全球保持快速可靠。