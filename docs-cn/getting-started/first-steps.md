---
title: 登录后的第一步
seo_title: "安装 Armbian 后的第一步"
description: "用 armbian-config 配置新装的 Armbian 系统：语言、键盘、SSH、升级与网络，然后安装预配置的软件。"
---

> 译自 [docs/getting-started/first-steps.md](../../docs/getting-started/first-steps.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 第一步

你可以在把 Armbian Linux 安装到设备硬盘之前或之后进行定制。很多情况下，你可能想做些基础定制，比如调整键盘布局、时区等，这样必要时可以再次使用同一张 SD 卡。或者你想调整[系统或硬件配置](../config/index.md)，或[安装预配置的应用与高级服务](../software/index.md)。

请注意，所有这些任务的常用工具都是 [_armbian-config_](../config/index.md)。[_高级配置_](../user-guide/advanced-configuration.md)一节收录了一些需要更深入理解操作系统的任务。


## 配置

典型任务比如：

-  设置默认语言与键盘布局
-  禁用或启用 root 登录和/或 SSH
-  处理并配置系统与固件升级
-  配置网络


## 软件

你也可以快速轻松地安装流行软件！它们开箱即用，并针对 Armbian 做过优化。以下是几个亮点：

-  Desktops——安装桌面环境
-  Netconfig——网络工具
-  DevTools——开发工具
-  Benchy——系统基准测试与诊断
-  Containers——容器化与虚拟机
-  Media——媒体服务器与编辑器
-  Management——远程管理工具


<!-- TODO:
      * first customize: armbian-config, install software -> show some examples
      * ...
      * then deploy to one or all systems to get the same installation with armbian-install (reboot and check if everything works)
      * how to test if everything is working well?
 -->

---

**上一篇：**[首次启动与登录](first-boot-and-login.md)

**下一篇：**[安装到内置存储](install-to-internal-storage.md)

返回[入门指南](index.md)总览。